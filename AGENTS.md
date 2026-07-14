# Project Instructions

## Project purpose

This repository contains:

* A C# plugin hosted inside a third-party desktop application.
* An ASP.NET Core cloud backend.
* A mobile-first web application.
* Shared API, data-transfer, and command contracts.

The plugin sends application data to the backend. Authorized users can view that data through the web application and submit commands. The backend records commands durably and delivers them to connected plugin installations.

## Current architecture direction

Begin with a modular monolith rather than separately deployed microservices.

The backend should have clear internal modules for:

* Identity and authorization
* Accounts
* Subscriptions and entitlements
* Plugin device registration
* Data ingestion
* Commands and command results
* Real-time plugin communication
* Auditing

Maintain boundaries that would allow modules to be extracted into separate services later, but do not create independently deployed microservices without explicit approval.

Use:

* C#
* ASP.NET Core
* Entity Framework Core
* A relational SQL database
* SignalR for real-time plugin communication
* Durable database storage for commands and results
* OpenID Connect and OAuth 2.0 for user authentication
* Bearer access tokens for protected API calls
* An external billing provider with locally stored subscription entitlement state

SignalR is a delivery mechanism, not the authoritative command store. Persist every command before attempting delivery.

## Security requirements

* Require HTTPS for all network communication.
* Never embed a universal API secret in the plugin.
* Register every plugin installation as a separate device.
* Use short-lived access tokens and revocable device credentials.
* Separate website-user permissions from plugin-device permissions.
* Validate token signature, issuer, audience, expiration, and required scopes.
* Verify account ownership and device ownership on every protected operation.
* Verify subscription entitlement for paid operations.
* Scope all customer-owned database queries by AccountId.
* Never trust AccountId, UserId, or DeviceId merely because a client supplied it.
* Do not allow arbitrary executable code, scripts, shell commands, PowerShell, SQL, or dynamically supplied assemblies as plugin commands.
* Commands must use an explicit allowlist of typed command handlers.
* Validate every command payload.
* Add per-account and per-device rate limiting.
* Add request and payload-size limits.
* Use idempotency keys for command creation and data ingestion.
* Record command activity and security-sensitive activity in an audit log.
* Never log access tokens, refresh tokens, passwords, API keys, private keys, or billing secrets.
* Store secrets through configuration providers or a managed secret store, never source control.

## Plugin requirements

The existing plugin runs inside a third-party host application.

Before changing the plugin:

* Identify its target framework.
* Identify the host application's plugin-loading requirements.
* Identify restrictions on dependencies, threading, networking, and assembly versions.
* Preserve compatibility with the host application.
* Avoid blocking the host application's main thread.
* Isolate networking failures from the host application.
* Implement bounded reconnect and retry behavior.
* Do not introduce a dependency until compatibility with the plugin host has been considered.
* Do not change public plugin entry points without explicit approval.

The plugin should establish outbound connections to the backend. The backend should not assume it can initiate an inbound network connection directly to a customer machine.

## Command behavior

Commands should contain:

* CommandId
* AccountId
* DeviceId
* CommandType
* Payload
* Status
* CreatedAtUtc
* DeliveredAtUtc
* AcknowledgedAtUtc
* StartedAtUtc
* CompletedAtUtc
* Result
* Error
* ExpiresAtUtc
* IdempotencyKey

Supported command statuses should include:

* Pending
* Delivered
* Acknowledged
* Running
* Completed
* Failed
* Expired
* Cancelled

Requirements:

* Persist commands before delivery.
* Deliver immediately through SignalR when the device is online.
* Retain eligible pending commands when a device is offline.
* Retrieve pending commands after reconnecting.
* Reject unknown command types.
* Register command handlers explicitly.
* Ensure command-result submission is authenticated.
* Ensure duplicate acknowledgements and results are handled safely.
* Make command execution idempotent where practical.
* Verify that a device receives only commands addressed to that device and account.

## Subscription behavior

Authentication and subscription entitlement are separate concerns.

An authenticated user may still lack authorization for paid functionality.

Requirements:

* Process signed billing-provider webhooks.
* Verify webhook signatures.
* Store local subscription and entitlement state.
* Make webhook processing idempotent.
* Handle duplicate and out-of-order events.
* Do not query the billing provider during every API request.
* Protect paid operations with an entitlement policy.
* Support an explicit grace-period policy.
* Do not store payment card details.

Subscription records should support:

* AccountId
* ProviderCustomerId
* ProviderSubscriptionId
* PlanCode
* Status
* CurrentPeriodEndUtc
* GracePeriodEndUtc
* LastWebhookEventId
* LastWebhookAtUtc

## Repository structure

Prefer this structure as the system grows:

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
deployment/
```

Do not move or restructure the existing plugin until the current repository has been inspected and a migration plan has been approved.

Do not expose Entity Framework entities directly through public APIs. Use explicit request, response, command, result, and event contracts.

## C# development rules

* Use the repository's configured .NET SDK and target frameworks.
* Enable nullable reference types for new compatible projects.
* Use async APIs for network and database operations.
* Pass CancellationToken through asynchronous service boundaries.
* Use dependency injection.
* Keep business logic out of controllers and SignalR hubs.
* Controllers and hubs should delegate to application services.
* Use strongly typed configuration.
* Validate required configuration during startup.
* Store timestamps in UTC.
* Prefer DateTimeOffset for externally meaningful timestamps.
* Use structured logging.
* Avoid unnecessary dependencies.
* Do not suppress compiler warnings without documenting the reason.
* Do not silently catch and discard exceptions.
* Do not expose internal exception details to API clients.

## Database rules

* Use Entity Framework Core migrations for schema changes.
* Do not rewrite, remove, or reorder existing migrations unless explicitly instructed.
* Add indexes for account ownership, device lookup, command status, command expiration, and idempotency keys where appropriate.
* Use unique constraints for idempotency guarantees where appropriate.
* Consider concurrency tokens for state transitions that may be updated by multiple processes.
* Keep database entities separate from API contracts.

## Testing requirements

For implementation changes:

* Add or update unit tests.
* Add integration tests for security-sensitive behavior.
* Test unauthenticated requests.
* Test unauthorized requests.
* Test cross-account access denial.
* Test cross-device command access denial.
* Test expired and missing subscriptions.
* Test invalid command types.
* Test invalid payloads.
* Test duplicate idempotency keys.
* Test plugin disconnect and reconnect behavior.
* Test duplicated command acknowledgements and results.
* Test expired commands.
* Test webhook signature failures.
* Test duplicate billing webhooks.

Before completing a task:

* Restore dependencies.
* Build affected projects.
* Run relevant tests.
* Run repository formatting or linting commands when available.
* Report every check that was run.
* Report any check that could not be run and explain why.

## Git rules

* Do not push directly to main or master.
* Create a focused feature branch for implementation work.
* Keep changes limited to the requested task.
* Do not commit credentials, tokens, secrets, generated certificates, or local configuration.
* Do not merge pull requests automatically.
* Do not force-push unless explicitly instructed.
* Before committing, show a summary of changes and tests.
* Pull requests should describe:

  * Functional changes
  * Security implications
  * Database migrations
  * Configuration changes
  * Tests performed
  * Remaining risks or decisions

## Documentation rules

Update documentation when an implementation changes:

* A public API contract
* A command type
* Authentication behavior
* Authorization behavior
* Subscription behavior
* Database ownership rules
* Deployment requirements
* Architectural boundaries

Detailed system decisions belong in `docs/architecture.md`, not in this file.

## Working behavior

Before implementing a substantial feature:

1. Read this file and relevant documents under `docs/`.
2. Inspect the existing repository.
3. Identify assumptions and compatibility risks.
4. Present a proposed plan.
5. Do not implement until implementation has been explicitly requested.

When instructed only to inspect, analyze, or plan, do not modify files.
