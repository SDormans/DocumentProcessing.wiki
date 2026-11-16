# DocumentProcessing

Invoice processing with human review. Upload a PDF; a background worker extracts its text, asks an LLM for the invoice fields under a strict JSON schema, and validates them. A reviewer then corrects the values and approves or rejects the invoice.

Built with ASP.NET Core (.NET 10), EF Core with PostgreSQL, a React and TypeScript front end, and OpenTelemetry. It runs locally with Docker Compose and is set up to deploy to Azure Container Apps.

> The project started as a demo for the Accel Hackathon Paris ([`hackathon-v0`](https://github.com/SDormans/DocumentProcessing/releases/tag/hackathon-v0)). Since then it has been developed into a working, tested pipeline. See the [changelog](https://github.com/SDormans/DocumentProcessing/blob/master/CHANGELOG.md).

## Status

| Area | State |
|---|---|
| Sign-in, roles, per-owner access | Works (ASP.NET Core Identity in PostgreSQL) |
| Upload → queue → worker → review | Works end to end with the Fake AI provider |
| Real LLM extraction | Implemented (OpenAI-compatible); no published accuracy yet |
| Scanned PDFs (OCR) | Not wired up |
| Azure deployment | Workflow ready; not yet deployed |

Known issues and planned work: [[Roadmap]].

## Start here

| I want to… | Read |
|---|---|
| Run it locally | [[Getting Started]] |
| Understand how it fits together | [[Architecture]] and [[Processing Pipeline]] |
| Configure it | [[Configuration]] |
| Call the API | [[API Reference]] |
| Deploy or operate it | [[Deployment and Operations]] and [[Observability]] |
| Change the code | [[Development and Testing]] |
| Measure extraction quality | [[Evaluation]] |
| Know why it's built this way | [[Architecture Decisions]] |
| Fix a problem | [[Troubleshooting]] |
