# Customer-hosted inbox (moving off Cosmos DB)

Design guidance for a customer who wants inbox data stored on their own server instead of in Cosmos DB. **None of the options below is implemented**; the template stores the inbox in Cosmos DB ([architecture](architecture.md), [why Cosmos DB](design-choices.md#azure-backend)).

## 1. What Cosmos DB holds today

| Container | Purpose | Written by | Read by |
|---|---|---|---|
| `inboxItems` | The recipient's inbox: title, body, image, links, read state. Partition `/recipientKey`, per-item TTL = expiry days. | Dispatcher (upsert) | Inbox API (list, read, click, delete) |
| `dispatches` | Internal idempotency and step state per `IdempotencyId` (stored, pushed, reported). TTL 30 days. | Channel API, Dispatcher | Channel API, Dispatcher |

Only `inboxItems` is customer-facing data. `dispatches` is how the channel avoids double pushes and double delivery reports; it should stay in the backend whatever option is chosen. Schemas: [data-model §5.1](data-model.md#51-cosmos-db-for-nosql-database-pushinbox-serverless-for-development).

## 2. Options

| | A. Keep Cosmos DB, replicate | B. Replace the inbox store | C. Bypass the Azure backend |
|---|---|---|---|
| Change | Copy `inboxItems` to the customer's store with the Cosmos DB change feed | Dispatcher writes inbox items to the customer's API instead of Cosmos DB | Point `alex_ChannelApiBaseUrl` at the customer's server; it receives `POST /messages` directly |
| Source of truth | Cosmos DB | Customer | Customer |
| Retries, dead-lettering, idempotency, push, delivery reports | Unchanged | Unchanged | Customer rebuilds all of it |
| Customer server on the send path | No | Yes | Yes |
| Effort and risk | Lowest | Medium | Highest |

- **A** fits when the customer wants a copy of the data (analytics, archive, single customer view) but not ownership of the send path ([Change feed](https://learn.microsoft.com/azure/cosmos-db/change-feed), [Change feed with Azure Functions](https://learn.microsoft.com/azure/cosmos-db/nosql/change-feed-functions)). Deletes and TTL expiry don't appear in the change feed in its default mode, so the customer must expire copies by `expiresOn` themselves.
- **B** fits when inbox data must live only on the customer's side, for example for data residency or because their app already has an inbox.
- **C** fits only when the customer already runs a messaging platform that does push, retries and de-duplication. The contract is in [§5](#5-option-c-contract).

## 3. Option B: data flow

```mermaid
flowchart LR
  subgraph D365["Dataverse / CIJ"]
    J[Journey or<br/>test send] --> OP[Outbound API<br/>plug-in]
    DR[Delivery report<br/>API]
    LT[CIJ link<br/>tracking]
  end
  subgraph AZ["Azure (unchanged except the Dispatcher)"]
    CA[Channel API] --> SB[(Service Bus<br/>queue)] --> DF[Dispatcher]
    DS[(Cosmos DB<br/>dispatches only)]
    NH[Notification<br/>Hubs]
    ML[Message log<br/>queue]
  end
  subgraph CUST["Customer"]
    CI[Customer<br/>inbox API]
    CS[(Customer<br/>inbox store)]
  end
  APP[Customer app]
  OP -->|HTTPS + function key| CA
  DF --- DS
  DF -->|1. upsert inbox item| CI --> CS
  DF -->|2. push| NH --> APP
  DF -->|3. Delivered / NotDelivered| DR
  DF --> ML
  APP -->|list, read, delete| CI
  APP -->|tap opens tracked link| LT
  CI -.->|Read / Clicked events| ML
```

Steps 1 to 3 keep their current order. The inbox write comes before the push, so the push never announces an item the inbox doesn't have. If the write fails, the Dispatcher throws, Service Bus redelivers (up to 5 deliveries, 1-day message TTL), and then dead-letters the message. Device registration (`POST /devices`) stays on the Azure Inbox API because it talks to Notification Hubs.

### What changes in the code (Option B)

| Area | Change |
|---|---|
| `Dispatcher.cs` | Replace `store.Inbox.UpsertItemAsync` with an authenticated HTTPS call to the customer's API. Treat 5xx, 429 and timeouts as transient (throw so Service Bus retries); treat 4xx as a permanent failure. |
| `Store` (in `Dispatcher.cs`) and `Program.cs` | Make the inbox store pluggable (`cosmos` or `http`) through an app setting; keep `dispatches` on Cosmos DB. |
| `InboxApi.cs` | List, read, click and delete move to the customer's API, or the Azure Inbox API proxies them. If they move, the customer's API must emit `Read` and `Clicked` events to the message log, or those rows stop. |
| `infra/` | Outbound network path from the Function's virtual network to the customer endpoint; a secret or identity for calling it in Key Vault. |

## 4. Decision checklist

Answer these before leaving Cosmos DB.

| # | Question | Why it matters |
|---|---|---|
| 1 | **Why move?** Ownership, residency, a copy for analytics, or an existing app inbox? | A copy only needs Option A, which leaves the send path untouched. |
| 2 | **Availability.** What uptime and maintenance windows does the customer's API have? | In B and C it is on the send path. An outage delays every message; one longer than the retry window dead-letters them. |
| 3 | **Throughput.** Can it absorb journey bursts? | The Dispatcher processes up to 16 messages concurrently per instance (`host.json`), across many instances on Flex Consumption. Agree a rate limit, or cap the Dispatcher's scale-out ([production sizing](production-sizing.md)). |
| 4 | **Idempotency.** Does the write upsert by `id`? | Retries resend the same item. `id` is deterministic, and **replace key** depends on overwriting the earlier item with the same `id`. |
| 5 | **Expiry.** Who deletes expired items? | Cosmos DB deletes by TTL today. The customer must delete or hide items after `expiresOn`. |
| 6 | **Read paths.** Who serves list, read, click and delete to the app? | Either the customer's API (their app changes) or the Azure Inbox API proxying to it (extra hop). |
| 7 | **Message log.** Who emits `Read` and `Clicked`? | Those rows come from the Inbox API today ([data-model §8](data-model.md#8-message-log-elastic-table-alex_pushmessagelog)). CIJ click analytics are unaffected; they come from CIJ link tracking ([developer integration §3](developer-integration.md#3-how-to-report-clicks)). |
| 8 | **Authentication.** How does the Dispatcher prove its identity? | Prefer Microsoft Entra ID tokens from the Function's managed identity, or mTLS. Avoid shared keys in app settings ([Managed identities](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)). |
| 9 | **Network.** Public endpoint, VPN or ExpressRoute? | Cosmos DB is reached only through a private endpoint today. A public endpoint widens the exposure ([security](security.md)). |
| 10 | **Personal data.** Is the transfer covered contractually, and in which region is the data stored? | Inbox items contain message content and the recipient key (`contact_<id>`). Data leaves the Azure subscription. |
| 11 | **Schema ownership.** Who versions the item contract? | Fields added in later releases (for example `dir`, `isTestSend`) must be accepted or ignored, never rejected. |
| 12 | **Rollback.** Can the store switch back to Cosmos DB? | Keep the Cosmos DB store selectable (see the app setting above) until the customer path is proven in production. |

## 5. Option C contract

If the customer's server replaces the Azure backend, the outbound plug-in calls it directly. The server must:

- Accept `POST {alex_ChannelApiBaseUrl}/messages` with the payload the plug-in sends today (`OutboundPlugin.cs`), and answer within **15 seconds** or the plug-in returns `NotSent` ([Plug-in external call timeout](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/business-logic/set-timeout-for-external-calls-from-plug-ins)).
- Authenticate the `x-functions-key` header, or have the plug-in changed to another scheme.
- De-duplicate on `IdempotencyId`, as the Channel API does today, and generate one when CIJ sends it empty.
- Store the inbox item, send the push, and handle retries and dead-lettering.
- Call `alex_PushDeliveryReport` in Dataverse for non-test sends. Without it, CIJ shows no Delivered or Not delivered status and journeys can't branch on delivery ([Custom channel custom APIs](https://learn.microsoft.com/dynamics365/customer-insights/journeys/real-time-marketing-custom-channel-custom-api)).
- Write the message log if the customer wants it; nothing else will.
