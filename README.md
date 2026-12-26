# BidWheel Contracts

Centralized API specifications, event schemas, shared data models, and communication standards for BidWheel microservices.

## Technology Stack

- REST
- OpenAPI 3.1
- JSON Schema Draft 2020-12
- RabbitMQ
- Redocly CLI
- AJV
- GitHub Actions

## Repository Structure

```text
contracts/
├── openapi/     # REST API specifications
├── schemas/     # Shared data schemas
├── events/      # RabbitMQ event schemas
├── examples/    # Example payloads
└── .github/     # CI workflows
```

## Getting Started

Requirements:

- Node.js 24
- npm

Install dependencies:

```bash
npm ci
```

## Available Commands

| Command | Description |
|---|---|
| `npm run lint` | Validate OpenAPI specifications |
| `npm run lint:events` | Validate registered event examples |
| `npm run validate` | Run contract validation |
| `npm run bundle` | Bundle OpenAPI specifications |

Bundled specifications are generated in the `dist/` directory.

## REST API Standards

- URL-based versioning (`/api/v1`).
- JSON request and response bodies.
- camelCase property names.
- UUID v7 entity identifiers.
- UTC timestamps in ISO 8601 format.
- Direct success responses.
- RFC 9457 Problem Details for error responses.
- Page-based pagination.
- Default page size of 20 items.
- Maximum page size of 100 items.

## Event Standards

All events must follow the shared event envelope.

RabbitMQ routing key convention:

```text
<domain>.<entity>.<action>.v<version>
```

Example:

```text
identity.user.registered.v1
```

Each new event must include a JSON Schema and an example payload. Extend the event validation command to cover newly added examples.

Event consumers should support idempotent processing using the event identifier.

## Contribution Guidelines

1. Create a feature branch from `develop`.
2. Add or update the relevant contract.
3. Reuse shared schemas where applicable.
4. Provide example requests, responses, or events.
5. Register new contracts in the validation and bundling configuration.
6. Run validation locally.
7. Submit a Pull Request to `develop`.
8. Obtain Tech Lead approval before merging.

Breaking contract changes must be discussed with affected service owners.

## Continuous Integration

GitHub Actions automatically validates contracts on Pull Requests and pushes to `develop` and `main`.
