# System Architecture

## Status

This document describes the current intended architecture.

It is expected to evolve as the existing plugin is inspected and implementation decisions are made.

Major changes should record:

* The decision
* The reason
* Alternatives considered
* Security implications
* Compatibility implications
* Date of the decision

## Product overview

The system consists of:

1. A C# plugin running inside a third-party desktop application.
2. An ASP.NET Core cloud backend.
3. A mobile-first web application.
4. A relational database.
5. A real-time communication channel between the backend and plugin.
6. An external identity provider.
7. An external billing provider.

The plugin uploads selected application data to the backend.

Authorized users can view that data through the mobile-first website.

Authorized users can also request approved commands. The backend persists those commands and delivers them to the appropriate plugin installation. The plugin executes a typed, allowlisted command handler and returns a typed result.

## Architectural style

The initial backend will be a modular monolith.

It will be deployed as one backend application while maintaining clear module and dependency boundaries.

Initial modules:

* Identity and authorization
* Accounts
* Devices and plugin pairing
* Subscriptions and entitlements
* Data ingestion
* Data queries
* Commands
* Real-time communication
* Auditing

Potential future service boundaries include:

* Data ingestion
* Command delivery
* Billing and entitlements
* Notifications

A module should be extracted into an independently deployed service only when there is a measurable scaling, reliability, security, ownership, or deployment reason.

## System context

```text
C# Plugin
    |
    | HTTPS + bearer authentication
    | SignalR outbound connection
    v
ASP.NET Core Backend
    |
    +-- Identity and authorization
    +-- Account and device ownership
    +-- Subscription entitlement
    +-- Data ingestion and queries
    +-- Durable command records
    +-- SignalR command delivery
    +-- Auditing
    |
    v
Relational SQL Database

Mobile-first Web Application
    |
    | HTTPS + user bearer authentication
    v
ASP.NET Core Backend

Identity Provider
    |
    +-- User authentication and tokens

Billing Provider
    |
    +-- Signed subscription webhooks
```

## Trust boundaries

The following components are separate trust boundaries:

* Browser or mobile client
* Plugin installation
* Third-party host application
* Backend
* Database
* Identity provider
* Billing provider

Inputs from the website and plugin are untrusted.

Client-supplied AccountId, UserId, and DeviceId values do not establish ownership. Ownership must be derived from authenticated identity and verified using server-side records.

The plugin host process must also be treated as potentially observable or modifiable by the machine owner. No secret embedded in the plugin binary should grant access to all installations.

## Website authentication

Users authenticate through an OpenID Connect and OAuth 2.0 compatible identity provider.

The backend validates:

* Token signature
* Issuer
* Audience
* Expiration
* Required scopes or roles

The backend maps the external identity to an internal user and account membership.

Authorization decisions are based on:

* Authenticated user identity
* Account membership
* Role or permission
* Resource ownership
* Subscription entitlement

## Plugin device pairing

The plugin must not contain a universal production API key.

Proposed pairing flow:

1. A signed-in user requests a pairing code from the website.
2. The backend creates a random, single-use, short-lived pairing code.
3. The user enters or supplies the pairing code to the plugin.
4. The plugin exchanges the code with the backend.
5. The backend verifies the code, expiration, account, and unused state.
6. The backend creates a unique device registration.
7. The backend issues device-specific credentials.
8. The pairing code becomes unusable.
9. The user can view and revoke the device through the website.

The final device credential mechanism will be selected after inspecting the plugin host's target framework and cryptographic capabilities.

Possible options include:

* OAuth device authorization flow
* Device-specific refresh credential
* Device-generated public/private key pair
* A combination of renewable tokens and proof-of-possession keys

## Plugin-to-backend communication

The plugin initiates all external connections.

Data uploads use authenticated HTTPS requests.

Immediate command delivery uses an authenticated SignalR connection established by the plugin.

The backend does not assume it can open an inbound connection to the plugin because customer machines may be behind NAT, firewalls, proxies, or corporate network controls.

The plugin must:

* Reconnect after temporary network failures
* Use bounded exponential backoff
* Avoid blocking the host application's primary thread
* Refresh credentials safely
* Retrieve pending commands after reconnecting
* Submit acknowledgements and results idempotently
* Isolate networking exceptions from the host application

## Data ingestion flow

1. Plugin obtains a valid device access token.
2. Plugin submits a typed data message over HTTPS.
3. Backend validates authentication.
4. Backend resolves the registered device and account.
5. Backend checks device status and entitlement.
6. Backend validates payload type, schema, size, and idempotency key.
7. Backend persists the accepted data.
8. Backend records relevant audit information.
9. Website queries authorized data belonging to the account.

The exact data model will be defined after inspecting the information produced by the existing plugin.

## Command flow

1. User authenticates through the website.
2. User selects a registered device.
3. User requests an allowed command.
4. Backend verifies:

   * User identity
   * Account membership
   * Device ownership
   * Permission
   * Subscription entitlement
   * Command type
   * Command payload
   * Idempotency key
5. Backend persists the command with Pending status.
6. Backend attempts immediate SignalR delivery.
7. Plugin acknowledges the command.
8. Plugin invokes the registered typed command handler.
9. Plugin reports Running, Completed, or Failed status.
10. Backend persists the result.
11. Website displays the current status and result.

When the plugin is offline, the command remains pending until:

* The plugin reconnects
* The command expires
* The user cancels it
* A server-side policy cancels it

## Command security

The backend and plugin use an explicit allowlist of command types.

A command contains a type identifier and a validated typed payload.

The system must never accept arbitrary:

* C# code
* Assemblies
* PowerShell
* Shell commands
* SQL
* Scripts
* File paths without explicit validation
* Reflection-based method names supplied by users

Each command handler must define:

* Required permission
* Required entitlement
* Payload schema
* Maximum payload size
* Execution timeout
* Result schema
* Whether it is safe to retry
* Whether it is idempotent
* Audit requirements

## Durable commands

SignalR is used for low-latency delivery but is not the source of truth.

Every command is stored in the database before delivery.

Suggested command fields:

* CommandId
* AccountId
* DeviceId
* CommandType
* Payload
* Status
* CreatedByUserId
* CreatedAtUtc
* DeliveredAtUtc
* AcknowledgedAtUtc
* StartedAtUtc
* CompletedAtUtc
* ExpiresAtUtc
* Result
* Error
* IdempotencyKey
* ConcurrencyToken

Suggested statuses:

* Pending
* Delivered
* Acknowledged
* Running
* Completed
* Failed
* Expired
* Cancelled

## Subscription entitlement

Authentication proves identity. It does not prove that an account has paid access.

The billing provider manages billing events.

The backend maintains a local subscription and entitlement projection based on verified billing webhooks.

Ordinary API requests use the local entitlement state rather than querying the billing provider on every request.

Suggested subscription fields:

* AccountId
* BillingProvider
* ProviderCustomerId
* ProviderSubscriptionId
* PlanCode
* Status
* CurrentPeriodStartUtc
* CurrentPeriodEndUtc
* GracePeriodEndUtc
* CancelAtPeriodEnd
* LastWebhookEventId
* LastWebhookAtUtc

The exact meaning of active, trialing, past-due, cancelled, expired, and grace-period access must be documented before billing enforcement is implemented.

## Initial repository direction

The expected long-term solution structure is:

```text
src/
  Plugin/
  Backend.Api/
  Backend.Application/
  Backend.Domain/
  Backend.Infrastructure/
  Web/
  Shared.Contracts/

tests/
  Plugin.Tests/
  Backend.UnitTests/
  Backend.IntegrationTests/
  Contract.Tests/

docs/
  architecture.md
  security.md
  commands.md
  api.md
  subscriptions.md

deployment/
```

The existing repository must be inspected before projects or files are moved.

## Initial technology assumptions

These are preliminary and may change after repository inspection:

* ASP.NET Core backend
* Entity Framework Core
* Relational SQL database
* SignalR
* Mobile-first web interface
* OpenID Connect identity provider
* External billing provider
* Containerized or managed cloud hosting

The following remain undecided:

* Cloud provider
* SQL database product
* Identity provider
* Billing provider
* Web UI framework
* Hosting model
* Queue or message broker
* Device credential mechanism
* Data retention policy
* Command retention policy
* Subscription grace-period policy
* Observability platform

## Decision log

### Decision 001: Begin as a modular monolith

**Status:** Proposed

**Decision:** Deploy the initial backend as one application with separated internal modules.

**Reason:** The product does not yet have scaling or operational evidence that warrants separately deployed microservices.

**Consequences:**

* Simpler deployment
* Easier local development
* Easier transactions
* Lower initial operational cost
* Module boundaries must still be enforced
* Services may be extracted later

### Decision 002: Persist commands before delivery

**Status:** Proposed

**Decision:** Store every command in the database before SignalR delivery.

**Reason:** SignalR connections are temporary and plugins may be offline.

**Consequences:**

* Commands survive disconnects
* Delivery can be retried
* Results can be audited
* Command transitions require concurrency control

### Decision 003: Use unique plugin-device registrations

**Status:** Proposed

**Decision:** Give each plugin installation its own revocable identity.

**Reason:** A universal plugin secret would allow one compromise to affect every customer.

**Consequences:**

* A pairing workflow is required
* Devices can be revoked independently
* Tokens and credentials can be scoped to one account and device
