<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Проектирование микросервисной архитектуры Philosopher’s Wallet

Ниже представлено предложение по архитектуре сервисов для Philosopher’s Wallet с использованием PostgreSQL для транзакционных данных, ClickHouse для аналитики, ArangoDB для графовых запросов и NATS в роли шины сообщений. Основная цель — обеспечить модульность, масштабируемость и надёжность системы.

## 1. Высокоуровневая архитектура

В основе системы лежит набор специализированных микросервисов, организованных вокруг центральной шины сообщений (NATS) и API-шлюза. Все взаимодействия между сервисами происходят по событиям и запросам через NATS, что обеспечивает низкую связанность и гибкое масштабирование .

![High-level microservice architecture for Philosopher’s Wallet.](https://ppl-ai-code-interpreter-files.s3.amazonaws.com/web/direct-files/70684838ef4b43fa56ec5c7a56c812fe/d3ceb55d-9f6f-43e4-943a-a17c7f7810ae/91fbf069.png)

High-level microservice architecture for Philosopher’s Wallet.

## 2. Компоненты системы

### 2.1 API Gateway

API Gateway предоставляет единый вход для фронтенда и внешних клиентов. Он выполняет маршрутизацию HTTP/REST и gRPC-запросов к микросервисам, занимается аутентификацией (JWT/OAuth), агрегацией ответов и rate-limiting.

### 2.2 Сервис аутентификации и управления сессиями

Отвечает за регистрацию, вход, RBAC и хранит пользователей в PostgreSQL. Генерирует и валидирует JWT-токены, а также управляет правами доступа к DSL-операциям.

### 2.3 Wallet Service (Go/Rust)

Основной транзакционный сервис, реализующий HD-менеджмент ключей, создание и импорт кошельков, подпись и броадкаст транзакций в сети Ethereum и Solana.

- Хранение user_id ↔ address, nonce, fee_policy в PostgreSQL (OLTP) .
- Публикация событий `TransactionCreated` и `TransactionSigned` в NATS.


### 2.4 DSL Execution Service (Rust/WASM)

Обрабатывает пользовательские скрипты на декларативном DSL:

1. При получении `ScriptSubmitted` компилирует код в WASM.
2. По расписанию или по событию запускает sandbox-исполнение.
3. В случае `EXECUTE` публикует события `ScriptExecuted` с деталями транзакций.

### 2.5 Scheduler Service

Подписывается на сроки из DSL (триггеры типа `EVERY`, `ONCE`) и публикует `ScheduleTrigger` в NATS. Гарантирует delivery через JetStream, персистентность и retry-политику.

### 2.6 Template Marketplace Service

Каталог готовых шаблонов (TEMPLATES) с CRUD-API. Хранит metadata (автор, рейтинг, version-history) в PostgreSQL. При публикации нового шаблона испускает событие `TemplatePublished`.

### 2.7 Analytics Service (Go + ClickHouse)

- Синхронизирует события из NATS (`TransactionSigned`, `ScriptExecuted`) в ClickHouse для OLAP-запросов [^1].
- Обеспечивает REST/GraphQL-эндпоинты `/analytics/...` для фронта.


### 2.8 Graph Query Service (Go + ArangoDB)

- Хранит графовые данные о связях между адресами, контрактами, событиями (`tx_graph`, `asset_graph`) в ArangoDB, используя multi-model возможности AQL [^2].
- Обрабатывает запросы `FOR … IN … GRAPH` из DSL и возвращает результаты для фронтенда или DSL Execution.


### 2.9 Price Oracle Service

- Периодически агрегирует курсы токенов из CoinGecko/Pyth и пушит `PriceUpdated` в NATS.
- Хранит историю в PostgreSQL для quick-access и cold-storage в ClickHouse.


### 2.10 Notification Service

- Подписывается на `WhaleAlert`, `ScheduleTrigger`, `ScriptExecuted` и рассылает email/Push/Webhook пользователям.


## 3. Выбор хранилищ данных

### PostgreSQL (OLTP)

Используется для хранения критичных транзакционных данных: пользователи, кошельки, nonces, шаблоны, политики доступа. Обеспечивает ACID-свойства и горизонтальный шардинг по user_id при росте нагрузки .

### ClickHouse (OLAP)

Служит для высокопроизводительной аналитики: агрегированных сводок портфелей, PnL, история скриптов. Колонковое хранилище с поддержкой Petabyte-scale и real-time ingestion через NATS → ETL [^1].

### ArangoDB (Multi-Model)

Нативная multi-model БД, совмещающая документный и графовый доступ. Используется для хранения и сложных traversals графа транзакций, связей активов и социальных графов (DAO), запрашиваемых через AQL [^3].

## 4. Шина сообщений и интеграция

NATS (JetStream) выступает backbone для обмена событиями между микросервисами.

- **Publish–Subscribe**: `TransactionCreated`, `ScriptSubmitted`, `PriceUpdated` и т.д.
- **Request–Reply**: синхронные gRPC-вызовы между сервисами через NATS RPC.
- **JetStream**: персистентные сообщения, гарантированный delivery, replay для восстановления после CD/резкого пика [^4].


## 5. Взаимодействие компонентов

1. Пользователь через фронтенд шлёт `POST /wallet/send` → API Gateway → Wallet Service.
2. Wallet Service сохраняет транзакцию в Postgres, публикует `TransactionCreated` в NATS.
3. Scheduler получает `ScheduleTrigger` → DSL Execution Service выполняет скрипт, публикует `ScriptExecuted`.
4. Analytics Service слушает `TransactionCreated` и `ScriptExecuted`, пишет данные в ClickHouse.
5. Graph Query Service обновляет ArangoDB на событиях (`ScriptExecuted` с graph mutations).
6. Фронтенд запрашивает `/analytics/portfolio` и `FOR…GRAPH` запросы к соответствующим сервисам.

## 6. Технологический стек и детали реализации

- Ядро сервисов: Go 1.21 (gRPC, Gin/Chi) и Rust (WASM runtime, Substrate SDK).
- CI/CD: GitHub Actions → Docker → Helm/Kubernetes.
- Observability: Prometheus + Grafana, OpenTelemetry trace context.
- Безопасность: mTLS для сервисов, JWT + RBAC в API Gateway, SAST/DAST для DSL-кода.

Такой подход обеспечит модульность, горизонтальную масштабируемость и возможность эволюции системы: от MVP к полноценному DAO-управлению шаблонами и enterprise-функциональности.

<div style="text-align: center">⁂</div>

[^1]: https://www.tigerdata.com/learn/understanding-oltp

[^2]: https://www.gocodeo.com/post/what-is-clickhouse-the-fastest-olap-database-for-real-time-analytics

[^3]: https://www.meegle.com/en_us/topics/nosql/arangodb-multi-model

[^4]: https://www.slideshare.net/slideshow/eventdriven-microservices-with-nats-streaming-95207688/95207688

[^5]: https://airbyte.com/data-engineering-resources/oltp

[^6]: https://celerdata.com/glossary/what-is-clickhouse

[^7]: https://statusneo.com/arangodb-a-graph-database/

[^8]: https://www.synadia.com/blog/rethinking-microservices

[^9]: https://www.reddit.com/r/Database/comments/vk95ul/is_there_an_oltp_database_engine_that_versions/

[^10]: https://www.instaclustr.com/education/clickhouse/2-clickhouse-tutorials-quick-start-and-large-scale-data-analysis/

[^11]: https://arangodb.com/multi-model/

[^12]: https://dev.to/musolemasu/data-streaming-for-microservices-using-nats-streaming-part-1-4nf1

[^13]: https://www.tigerdata.com/blog/building-blockchain-apps-on-postgres

[^14]: https://mivocloud.com/blog/ClickHouse-OLAP-Database-System-Optimizing-Analytics-for-Your-Business

[^15]: https://www.tutorialspoint.com/arangodb/arangodb_multimodel_first_database.htm

[^16]: https://www.youtube.com/watch?v=AiUazlrtgyU

[^17]: https://clickhouse.com/engineering-resources/oltp-vs-olap

[^18]: https://clickhouse.com

[^19]: https://www.youtube.com/watch?v=on1l2pEEWnw

[^20]: https://docs.nestjs.com/microservices/nats

[^21]: https://blog.peerdb.io/postgres-to-clickhouse-real-time-replication-using-peerdb

[^22]: https://pkg.go.dev/github.com/arangodb/go-driver

[^23]: https://pkg.go.dev/github.com/nats-io/nats.go/jetstream

[^24]: https://clickhouse.com/docs/engines/table-engines/mergetree-family/replication

[^25]: https://users.rust-lang.org/t/recommended-postgres-bindings/100838

[^26]: https://clickhouse.com/docs/engines/table-engines/integrations/materialized-postgresql

[^27]: https://stackoverflow.com/questions/73223393/how-to-setup-arangodb-replication-via-the-arangodb-go-driver

[^28]: https://github.com/nats-io/nats.go

[^29]: https://rimzy.net/category/analytics/

[^30]: https://github.com/diesel-rs/diesel/blob/master/examples/postgres/custom_arrays/README.md

[^31]: https://docs.ninedata.cloud/en/replication/pg_to_others/postgresql_to_clickhouse

[^32]: https://github.com/arangodb/go-driver

[^33]: https://natsbyexample.com/examples/jetstream/pull-consumer/go

[^34]: https://clickhouse.com/docs/architecture/replication

[^35]: https://stackoverflow.com/questions/70547237/what-is-the-best-way-to-handle-the-id-when-insert-record-using-rust-diesel

[^36]: https://yandex.cloud/en/docs/tutorials/dataplatform/rdbms-to-clickhouse

[^37]: https://github.com/arangodb/go-driver/blob/master/context.go

[^38]: https://dzone.com/articles/implementing-nats-jetstream-as-queues-in-golang-a

[^39]: https://blog.devgenius.io/clickhouse-replication-using-keeper-219ca35821d

[^40]: https://diesel.rs/guides/getting-started

