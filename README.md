# eShop — Hệ Thống Thương Mại Điện Tử Theo Kiến Trúc Microservices (.NET 10 & .NET Aspire)

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![.NET Aspire](https://img.shields.io/badge/.NET%20Aspire-13.0-7B61FF)](https://aspire.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-EventBus-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Redis](https://img.shields.io/badge/Redis-Basket%20Cache-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Observability-000000?logo=opentelemetry&logoColor=white)](https://opentelemetry.io/)

> **eShop ("AdventureWorks")** là hệ thống thương mại điện tử tham chiếu được xây dựng theo kiến trúc **Microservices hướng sự kiện (Event-Driven Architecture)**, điều phối tập trung bằng **.NET Aspire**, tích hợp **DDD/CQRS**, **gRPC**, **RabbitMQ**, **OAuth2/OIDC**, **YARP API Gateway**, **OpenTelemetry** và **AI Concierge Agent** hỗ trợ tìm kiếm ngữ nghĩa (`pgvector`) & mua sắm tự động.

---

## Mục Lục

- [1. Tổng Quan Kiến Trúc Hệ Thống](#1-tổng-quan-kiến-trúc-hệ-thống)
- [2. Kiến Trúc AI Concierge Agent](#2-kiến-trúc-ai-concierge-agent)
- [3. Danh Sách Các Service & Thành Phần](#3-danh-sách-các-service--thành-phần)
- [4. Luồng Xử Lý Đơn Hàng (Choreography Saga)](#4-luồng-xử-lý-đơn-hàng-choreography-saga)
- [5. Công Nghệ & Design Patterns Nổi Bật](#5-công-nghệ--design-patterns-nổi-bật)
- [6. Hướng Dẫn Cài Đặt & Khởi Chạy](#6-hướng-dẫn-cài-đặt--khởi-chạy)
- [7. Quản Trị, Kiểm Thử & Giám Sát (Observability)](#7-quản-trị-kiểm-thử--giám-sát-observability)
- [8. Cấu Trúc Thư Mục](#8-cấu-trúc-thư-mục)

---

## 1. Tổng Quan Kiến Trúc Hệ Thống

Hệ thống áp dụng mô hình **Database-per-Service**, kết hợp giữa **giao tiếp đồng bộ** (`HTTP REST`, `gRPC`) cho các thao tác cần phản hồi tức thì và **giao tiếp bất đồng bộ** (`RabbitMQ EventBus` + `Transactional Outbox`) cho các luồng nghiệp vụ phân tán.

```mermaid
flowchart TB
    User["Trình duyệt / Người dùng"] --> WebApp["WebApp (Blazor + AI Chatbot)"]
    Mobile["Mobile App (.NET MAUI)"] --> YARP["mobile-bff (YARP API Gateway)"]

    WebApp -. "OIDC / JWT" .-> Identity["Identity.API"]
    YARP --> Identity

    WebApp -- "gRPC (HTTP/2)" --> Basket["Basket.API"]
    WebApp -- "REST v2" --> Catalog["Catalog.API"]
    WebApp -- "REST v1" --> Ordering["Ordering.API"]

    YARP --> Catalog
    YARP --> Ordering

    WebhookClient["WebhookClient"] -- "REST" --> Webhooks["Webhooks.API"]
    Webhooks -- "HTTP POST Callback" --> WebhookClient

    Basket <--> RabbitMQ["RabbitMQ (EventBus)"]
    Catalog <--> RabbitMQ
    Ordering <--> RabbitMQ
    OrderProc["OrderProcessor (Worker)"] -- "Publish" --> RabbitMQ
    PaymentProc["PaymentProcessor (Worker)"] <--> RabbitMQ
    Webhooks <-- "Subscribe" --> RabbitMQ
    WebApp <-- "Subscribe (Realtime UI)" --> RabbitMQ

    Identity --> IdentityDB[("PostgreSQL: identitydb")]
    Catalog --> CatalogDB[("PostgreSQL + pgvector: catalogdb")]
    Basket --> Redis[("Redis Cache")]
    Ordering --> OrderDB[("PostgreSQL: orderingdb")]
    OrderProc --> OrderDB
    Webhooks --> WebhooksDB[("PostgreSQL: webhooksdb")]
```

---

## 2. Kiến Trúc AI Concierge Agent

Dự án tích hợp sẵn một **AI Agent hỗ trợ mua sắm ("AdventureWorks Concierge")** chạy trực tiếp trong `WebApp` bằng `Microsoft.Extensions.AI` (`IChatClient` + `UseFunctionInvocation()`). Agent có thể tự quyết định gọi các công cụ nghiệp vụ (Function Calling) để tra cứu sản phẩm bằng vector ngữ nghĩa và thao tác giỏ hàng thay cho người dùng.

![Sơ đồ vòng lặp hoạt động AI Concierge Agent](img/agent_architecture.svg)

### Cơ chế vận hành theo vòng lặp 5 bước

1. **AI Agent (`IChatClient · LLM`)**: Tiếp nhận câu hỏi từ người dùng và phân tích ý định dựa trên System Prompt (`OpenAI` hoặc `Ollama` chạy local — cấu hình tại `src/WebApp/Extensions/Extensions.cs`).
2. **AI Tools Bundle (`ChatState.cs`)**: Khi cần dữ liệu thực tế hoặc thực hiện hành động, LLM phát sinh `tool call` tới bộ 4 công cụ được đăng ký qua `AIFunctionFactory.Create(...)` trong `src/WebApp/Components/Chatbot/ChatState.cs`.
3. **Microservices (`Catalog · Basket`)**: Tool thực thi lời gọi sang các microservice nội bộ qua `REST` (tìm kiếm ngữ nghĩa `pgvector` trên `Catalog.API`) hoặc `gRPC` (đọc/thêm giỏ hàng trên `Basket.API` kèm JWT token).
4. **UI & Dữ liệu (`Blazor · pgvector`)**: Dữ liệu sản phẩm/giỏ hàng trả về được chuẩn hóa JSON (kèm URL ảnh) và cập nhật trực tiếp lên giao diện `Chatbot.razor` & `BasketState`.
5. **Agent Runtime (`Claims · ChatHistory`)**: Bổ sung ngữ cảnh hội thoại (`Messages`) và thông tin phiên đăng nhập (`ClaimsPrincipal` từ OIDC), sau đó đưa ngược lại cho **AI Agent** để tổng hợp câu trả lời tự nhiên cho khách hàng.

### Danh sách Function Tools của Agent

| Tool | Chức năng | Service / Nguồn dữ liệu |
| :--- | :--- | :--- |
| `GetUserInfo` | Lấy thông tin cá nhân & địa chỉ giao hàng của người dùng đang đăng nhập | OIDC `ClaimsPrincipal` (`Identity.API`) |
| `SearchCatalog` | Tìm kiếm sản phẩm theo mô tả ngữ nghĩa (Semantic Search) | `Catalog.API` + PostgreSQL `pgvector` |
| `AddToCart` | Thêm sản phẩm theo `itemId` vào giỏ hàng (yêu cầu đăng nhập) | `Catalog.API` (REST) + `Basket.API` (gRPC) |
| `GetCartContents` | Đọc danh sách sản phẩm hiện có trong giỏ hàng của người dùng | `Basket.API` (gRPC) + Redis |

---

## 3. Danh Sách Các Service & Thành Phần

Hệ thống gồm **7 Backend Microservices**, **1 API Gateway**, **2 Web Clients** và **3 Container hạ tầng** được điều phối bởi `src/eShop.AppHost/Program.cs`:

| Nhóm | Thành phần | Giao thức / Lưu trữ | Vai trò chính |
| :--- | :--- | :--- | :--- |
| **Backend API** | `Identity.API` | REST / OIDC · `identitydb` | Xác thực người dùng, cấp JWT token (Duende IdentityServer + ASP.NET Identity) |
| **Backend API** | `Catalog.API` | REST v1, v2 · `catalogdb` (`pgvector`) | Quản lý danh mục sản phẩm, ảnh, tìm kiếm vector AI, kiểm tra & trừ tồn kho |
| **Backend API** | `Basket.API` | **gRPC** · **Redis** | Quản lý giỏ hàng tốc độ cao, tự xóa giỏ khi có sự kiện đặt đơn |
| **Backend API** | `Ordering.API` | REST v1 · `orderingdb` | Xử lý đơn hàng theo **DDD + CQRS (MediatR)**, Idempotency, Outbox |
| **Backend API** | `Webhooks.API` | REST · `webhooksdb` | Đăng ký subscription và bắn HTTP POST callback ra hệ thống đối tác |
| **Worker** | `OrderProcessor` | Background Service · `orderingdb` | Quét đơn hết thời gian chờ (*Grace Period*) và phát event sang bước kiểm kho |
| **Worker** | `PaymentProcessor` | Background Service · RabbitMQ | Lắng nghe đơn đủ hàng và xử lý (mô phỏng) thanh toán |
| **API Gateway** | `mobile-bff` | **YARP Reverse Proxy** | Cổng vào duy nhất cho ứng dụng di động, định tuyến & transform URL |
| **Web Client** | `WebApp` | Blazor Server · RabbitMQ | Website bán hàng chính, tích hợp AI Chatbot & cập nhật trạng thái đơn realtime |
| **Web Client** | `WebhookClient` | Blazor / ASP.NET Core | Ứng dụng đối tác demo để kiểm thử luồng nhận Webhook |
| **Mobile** *(tùy chọn)* | `ClientApp` / `HybridApp` | .NET MAUI / Blazor Hybrid | Ứng dụng mua sắm di động đa nền tảng |
| **Hạ tầng** | PostgreSQL, Redis, RabbitMQ | Docker Containers (Aspire quản lý) | Lưu trữ dữ liệu tách biệt và truyền tin bất đồng bộ |

---

## 4. Luồng Xử Lý Đơn Hàng (Choreography Saga)

Quy trình đặt hàng vận hành hoàn toàn theo cơ chế **Choreography Saga** qua RabbitMQ — không có bộ điều phối trung tâm, mỗi service tự phản hồi khi nhận sự kiện liên quan:

```mermaid
stateDiagram-v2
    [*] --> Submitted : POST /api/orders (Ordering.API)
    Submitted --> AwaitingValidation : Hết Grace Period (OrderProcessor)
    Submitted --> Cancelled : Khách hàng tự hủy
    AwaitingValidation --> StockConfirmed : Đủ tồn kho (Catalog.API)
    AwaitingValidation --> Cancelled : Hết hàng (Catalog.API)
    StockConfirmed --> Paid : Thanh toán thành công (PaymentProcessor)
    StockConfirmed --> Cancelled : Thanh toán thất bại (PaymentProcessor)
    Paid --> Shipped : Xác nhận giao hàng (PUT /ship)
    Shipped --> [*]
    Cancelled --> [*]
```

* Khi đơn chuyển sang **`Paid`**: `Catalog.API` tự động trừ tồn kho, `Webhooks.API` gửi thông báo đến `WebhookClient`, và `WebApp` cập nhật trạng thái đơn hàng ngay lập tức trên giao diện.

---

## 5. Công Nghệ & Design Patterns Nổi Bật

* **Orchestration & Cloud-Native**: `.NET Aspire 13` tự động khởi tạo Docker containers (`ankane/pgvector`, `redis`, `rabbitmq`, `YARP`), quản lý `ContainerLifetime.Persistent`, tự bơm Connection String và Service Discovery.
* **Domain-Driven Design (DDD) & CQRS**: Áp dụng đầy đủ trong `Ordering.Domain`, `Ordering.Infrastructure` và `Ordering.API` với `MediatR` (`LoggingBehavior`, `ValidatorBehavior`, `TransactionBehavior`).
* **Transactional Outbox Pattern**: Thư viện `IntegrationEventLogEF` đảm bảo tính toàn vẹn dữ liệu giữa thao tác ghi PostgreSQL và publish event lên RabbitMQ.
* **Idempotency**: Chống tạo trùng đơn hàng thông qua header `x-requestid` và `ClientRequest`.
* **Observability chuẩn OpenTelemetry**: Cấu hình tập trung trong `eShop.ServiceDefaults` thu thập tự động **Metrics** (ASP.NET Core, HttpClient, .NET Runtime, AI), **Distributed Traces** (HTTP, gRPC, RabbitMQ, EF Migration) và **Structured Logs** qua OTLP về Aspire Dashboard.
* **Resilience**: Tích hợp sẵn Retry, Circuit Breaker và Health Checks (`/health`, `/alive`).

---

## 6. Hướng Dẫn Cài Đặt & Khởi Chạy

### Yêu cầu môi trường
1. [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (phù hợp với `global.json`).
2. [Docker Desktop](https://www.docker.com/products/docker-desktop/) hoặc [Podman](https://podman.io/) **đang chạy sẵn**.
3. *(Tùy chọn)* [Aspire CLI](https://aspire.dev/get-started/install-cli/) (`aspire --version`).

### Khởi chạy hệ thống

Từ thư mục gốc của dự án, chạy một trong hai lệnh:

```powershell
# Cách 1: Dùng Aspire CLI (khuyến nghị)
aspire run

# Cách 2: Dùng dotnet CLI trực tiếp
dotnet run --project src/eShop.AppHost/eShop.AppHost.csproj
```

Khi khởi chạy xong, mở đường dẫn **Aspire Dashboard** hiển thị trên terminal (dạng `https://localhost:<port>/login?t=<token>`) rồi click vào endpoint của **`webapp` (Online Store)** để truy cập website.

### Tài khoản demo có sẵn
Seed tự động bởi `src/Identity.API/UsersSeed.cs`:
* **Username:** `alice` hoặc `bob`
* **Password:** `Pass123$`

### Bật tính năng AI Chatbot & Semantic Search *(tùy chọn)*
Trong `src/eShop.AppHost/Program.cs`:
* Đổi `bool useOpenAI = true;` để dùng **OpenAI / Azure OpenAI** (`gpt-4.1-mini` & `text-embedding-3-small`).
* Hoặc đổi `bool useOllama = true;` để chạy AI hoàn toàn cục bộ bằng **Ollama** (`llama3.1` & `all-minilm`) kèm OpenWebUI trong Docker.

---

## 7. Quản Trị, Kiểm Thử & Giám Sát (Observability)

### Truy cập Aspire Dashboard & Scalar OpenAPI
* **Aspire Dashboard**: Xem trạng thái toàn bộ service & container, **Console/Structured Logs**, **Distributed Traces** (xuyên suốt HTTP → gRPC → RabbitMQ) và biểu đồ **Metrics** thời gian thực.
* **Scalar OpenAPI (`/scalar/v1`)**: Bấm trực tiếp vào URL của `catalog-api`, `ordering-api` hoặc `webhooks-api` trên Aspire Dashboard để test API quản trị (thêm/sửa/xóa sản phẩm, xác nhận giao hàng `PUT /api/orders/ship`, quản lý webhooks).

### Chạy bộ kiểm thử tự động

```powershell
# 1. Chạy Unit Tests & Functional Tests (tự bật container Postgres tạm cho test)
dotnet test eShop.Web.slnf

# 2. Chạy E2E Tests bằng Playwright (tự khởi chạy AppHost)
npm ci
npx playwright install chromium
npm run test:e2e
```

---

## 8. Cấu Trúc Thư Mục

```text
eShop/
├── img/                        # Sơ đồ kiến trúc (agent_architecture.svg)
├── src/
│   ├── eShop.AppHost/          # Điều phối .NET Aspire (Docker, Services, YARP BFF)
│   ├── eShop.ServiceDefaults/  # Cấu hình chung: OpenTelemetry, HealthChecks, Resilience
│   ├── Identity.API/           # OAuth2 / OIDC Authentication Server
│   ├── Catalog.API/            # REST API sản phẩm, tồn kho & tìm kiếm pgvector
│   ├── Basket.API/             # gRPC API giỏ hàng trên Redis
│   ├── Ordering.API/           # REST API đơn hàng (CQRS + MediatR)
│   ├── Ordering.Domain/        # DDD Aggregates, Entities, Domain Events
│   ├── Ordering.Infrastructure/# EF Core DbContext, Repositories, Idempotency
│   ├── OrderProcessor/         # Worker kiểm tra Grace Period đơn hàng
│   ├── PaymentProcessor/       # Worker xử lý thanh toán
│   ├── Webhooks.API/           # Quản lý & gửi Webhook ra bên ngoài
│   ├── WebApp/                 # Website Blazor & AI Concierge Chatbot
│   ├── WebAppComponents/       # Shared UI Components
│   ├── WebhookClient/          # Web demo nhận Webhook
│   ├── EventBus/               # Abstraction cho Publish/Subscribe
│   ├── EventBusRabbitMQ/       # Triển khai RabbitMQ EventBus + Telemetry
│   ├── IntegrationEventLogEF/  # Transactional Outbox Pattern
│   └── ClientApp/ & HybridApp/ # Ứng dụng di động .NET MAUI (tùy chọn)
├── tests/                      # Unit Tests & Functional Tests
├── e2e/                        # Kiểm thử End-to-End bằng Playwright
└── ci.yml                      # Azure DevOps CI Pipeline
```
