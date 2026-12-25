# SagaPattern review guidance

For code reviews, report concrete, actionable defects with their impact and
location. Do not invent issues or treat a lack of findings as proof of safety.
Pay particular attention to:

- Saga state transitions, correlation IDs, ordering, retries, duplicate
  messages, idempotency, and payment-failure inventory compensation.
- Database ownership and consistency between persisted state and outgoing
  messages, including MassTransit outbox behavior.
- API input validation, HTTP semantics, error handling, and compatibility of
  shared message contracts.
- Security-sensitive changes, exposed credentials or personal data, and
  dependency or configuration changes. Local demo credentials are not for
  production; flag any real secrets.
- Tests for changed behavior, especially failure and compensation paths, and
  documentation that needs to change with behavior.

The solution targets .NET 10. The tests use xUnit and MassTransit's in-memory
test harness; they do not prove RabbitMQ or PostgreSQL integration works.
Preserve the existing project structure and conventions.
