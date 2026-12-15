# Hi, I'm TrongDat 👋

**Backend engineer working with .NET**: distributed systems, messaging and APIs.

I build and write about the building blocks of backend systems: command/query separation, event streaming with Kafka, high-performance gRPC services, and cached data access. I also ship full-stack products end to end, from the API to the Docker/CI pipeline.

## Tech stack

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?logo=grpc&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)

## Featured projects

| Project | What it shows |
|---|---|
| [**orderflow**](https://github.com/TrongDatUTC/orderflow) | Event-driven microservices: CQRS orders API, gRPC stock check, Kafka events, Docker Compose, unit tests |
| [**aspnetcore-cqrs-dispatcher**](https://github.com/TrongDatUTC/aspnetcore-cqrs-dispatcher) | CQRS with a hand-rolled command dispatcher and DI-resolved handlers, no MediatR |
| [**dotnet-kafka-producer-consumer**](https://github.com/TrongDatUTC/dotnet-kafka-producer-consumer) | Kafka producer and consumer services with health checks, plus a one-command local broker |
| [**dotnet-grpc-server-streaming**](https://github.com/TrongDatUTC/dotnet-grpc-server-streaming) | gRPC server-streaming over a shared protobuf contract |
| [**razor-pages-efcore-ncache**](https://github.com/TrongDatUTC/razor-pages-efcore-ncache) | Razor Pages CRUD with EF Core change tracking and distributed caching |

### In production

**[EZForecast](https://ezforecast.space)** is a web app that scores sunrise, sunset, sea-of-clouds and Milky Way photo conditions across Vietnam. It is an ASP.NET Core minimal API with SQLite, served behind Caddy in Docker on Google Cloud, with push-to-deploy through GitHub Actions.

## Currently exploring

- Reliable messaging: transactional outbox and sagas on top of [orderflow](https://github.com/TrongDatUTC/orderflow)
- Integration testing with Testcontainers and tracing with OpenTelemetry

## Principles

Small, readable code · every repo builds in CI · every project explains *why*, not only *how*.
