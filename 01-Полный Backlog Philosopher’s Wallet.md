11111111111<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Полный Backlog Philosopher’s Wallet

(упорядочен по очереди выполнения, ни одна задача > 2 раб.дней)

## Этап 0 –Подготовка (Неделя 0)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 0.1 | Создать GitHub-орг, настроить репозитории, ветвление ( trunk-based + feature ) | 0.5 д | DevOps |
| 0.2 | Завести CI-шаблоны GitHub Actions (Go/Rust/Node lint + тесты) | 1 д | DevOps |
| 0.3 | Конфиг Docker base-images (Go, Rust, Node, Postgres, ClickHouse, ArangoDB, NATS) | 1 д | DevOps |
| 0.4 | Настроить Jira/Shortcut: проекты, борды, workflow | 0.5 д | Scrum Master |

## Этап 1 – Core Wallet \& Auth (Недели 1-4)

| №    | Задача                                            | Длительность | Роли       |
| :--- | :------------------------------------------------ | :----------- | :--------- |
| 1.1  | Спроектировать HD-иерархию BIP-32/44              | 1 д          | Go Dev     |
| 1.2  | Реализовать генератор сид-фразы (24 слов SLIP-39) | 1 д          | Go Dev     |
| 1.3  | Импорт/экспорт сид-фразы CLI                      | 1 д          | Go Dev     |
| 1.4  | gRPC-сервис Sign/Verify (ECDSA)                   | 2 д          | Go Dev     |
| 1.5  | gRPC-сервис Sign/Verify (Ed25519)                 | 2 д          | Rust Dev   |
| 1.6  | JWT-Auth microservice + Postgres схема `users`    | 1 д          | Go Dev     |
| 1.7  | API Gateway: маршрутизация + rate-limit (Envoy)   | 2 д          | DevOps     |
| 1.8  | FE: экран импорта/создания кошелька (Next.js)     | 1 д          | FE Dev     |
| 1.9  | FE: авторизация, хранение JWT в memory            | 1 д          | FE Dev     |
| 1.10 | Unit-тесты HD-core 80% покрытие                   | 2 д          | QA, Go Dev |

## Этап 2 – Multi-Chain Connectors (Недели 3-6, параллельно с Этапом 1)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 2.1 | Развернуть geth + Polygon Edge в Docker | 1 д | DevOps |
| 2.2 | Реализовать EVM RPC-обёртку `getBalance/SendRawTx` | 1 д | Go Dev |
| 2.3 | Развернуть Solana validator-testnet | 1 д | DevOps |
| 2.4 | Интегрировать Solana gRPC ( solana-go-sdk ) | 1 д | Go Dev |
| 2.5 | Унифицированная модель транзакции (protobuf) | 1 д | Go Dev |
| 2.6 | Хендлинг re-org/fork (EVM) | 1 д | Go Dev |
| 2.7 | Публикация `TxCreated/TxSigned` событий в NATS | 1 д | Go Dev |
| 2.8 | Инструментальные профилировки latency | 1 д | DevOps |
| 2.9 | Юнит-тесты коннекторов c mock-RPC | 2 д | QA |

## Этап 3 – DSL Engine v0 (Недели 5-8)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 3.1 | Написать LL(1) парсер SELECT/EXECUTE | 2 д | Rust Dev |
| 3.2 | Компилятор в WASM bytecode | 2 д | Rust Dev |
| 3.3 | Sandbox-runtime (WASM → host calls) | 2 д | Rust Dev |
| 3.4 | Реализовать базовые источники `portfolio`, `tx` | 1 д | Go Dev |
| 3.5 | Добавить триггер `EVERY <interval>` | 1 д | Rust Dev |
| 3.6 | Статический анализ лимита газа | 1 д | Rust Dev |
| 3.7 | NATS topic `ScriptSubmitted` / `ScriptExecuted` | 1 д | Go Dev |
| 3.8 | FE IDE: Monaco-editor + автокомплит таблиц | 2 д | FE Dev |
| 3.9 | FE IDE: inline preview первых 100 строк | 1 д | FE Dev |
| 3.10 | Тесты парсера / runtime | 2 д | QA |

## Этап 4 – Analytics \& Storage (Недели 6-10)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 4.1 | Деплой ClickHouse cluster (docker-compose) | 1 д | DevOps |
| 4.2 | Hydra-ETL: ingest Ethereum блоки → ClickHouse | 2 д | Go Dev |
| 4.3 | Hydra-ETL: ingest Solana блоки | 2 д | Go Dev |
| 4.4 | Materialized view `portfolio_balances` | 1 д | Data Eng |
| 4.5 | Graph ETL → ArangoDB (`tx_graph`) | 2 д | Go Dev |
| 4.6 | Graph Query Service: AQL proxy API | 2 д | Go Dev |
| 4.7 | REST `/analytics/portfolio` (gRPC-GW) | 1 д | Go Dev |
| 4.8 | FE: дашборд активов, график PnL | 2 д | FE Dev |
| 4.9 | FE: графовый визуализатор путей (vis-network) | 2 д | FE Dev |

## Этап 5 – Billing \& Hybrid Compute (Недели 9-11)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 5.1 | Микросервис Billing (Stripe) – создание планов | 1 д | Go Dev |
| 5.2 | Квоты invocations/GB·s в Postgres | 1 д | Go Dev |
| 5.3 | Middleware проверки квоты в DSL-runtime | 1 д | Rust Dev |
| 5.4 | Overage логика + webhooks Stripe → квот | 1 д | Go Dev |
| 5.5 | FE: экран подписки и статистики compute | 1 д | FE Dev |
| 5.6 | Alert 80% квоты (email + пуш) | 1 д | Go Dev |
| 5.7 | Нагрузочное тестирование биллинга | 1 д | QA |
| 5.8 | Документация Dev Portal (README, OpenAPI) | 1 д | Tech Writer |

## Этап 6 – Marketplace MVP (Недели 11-13)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 6.1 | DB-schema `templates` (Postgres) | 0.5 д | Go Dev |
| 6.2 | CRUD-API публикации / версии шаблонов | 1 д | Go Dev |
| 6.3 | FE: каталог, поиск, рейтинг | 2 д | FE Dev |
| 6.4 | Панель модератора: approve/reject | 1 д | FE Dev |
| 6.5 | Code-signing шаблона (SHA-256 + author sig) | 1 д | Go Dev |
| 6.6 | Событие `TemplatePublished` → Analytics | 0.5 д | Go Dev |
| 6.7 | Метрики скачиваний, CTR | 1 д | Data Eng |
| 6.8 | Инструкции авто-деплоя нового шаблона | 1 д | DevOps |

## Этап 7 – QA, Security \& Beta Release (Недели 13-14)

| № | Задача | Длительность | Роли |
| :-- | :-- | :-- | :-- |
| 7.1 | Fuzz-тесты ключевого ядра (go-fuzz) | 1 д | Security Eng |
| 7.2 | DAST фронтенда (OWASP ZAP CI) | 1 д | QA |
| 7.3 | Пентест API Gateway \& Billing | 2 д | Security Eng |
| 7.4 | Нагрузочное 50k RPS ClickHouse | 1 д | QA |
| 7.5 | Подготовка SBOM, подпись Docker images | 0.5 д | DevOps |
| 7.6 | Helm-chart staging → canary 50% | 1 д | DevOps |
| 7.7 | Мониторинг SLO 24 ч, сбор фидбэка | 1 д | SRE |

## Этап 8 – Пост-Beta улучшения (Недели 15-20, выборочно)

| Кластер задач | Примеры задач ≤ 2 д |
| :-- | :-- |
| Mobile SDK | Портировать gRPC‐клиент на Kotlin (1 д), Swift (1 д) |
| DAO Prototype | Контракт registry (2 д), UI голосования (2 д) |
| Staking-Module | Интеграция Lido API (2 д), FE stake экран (1 д) |
| AI-Gas-Advisor | ML модель предсказания газа (1 д), IDE хинт (1 д) |

**Примечание:** задачи могут выполняться параллельно разными инженерами; каждые 2 недели – обзор спринтов и перераспределение приоритета. Такой backlog обеспечивает прозрачное продвижение от MVP к Beta-релизу менее чем за 6 месяцев, при этом каждая единица работы укладывается в ≤ 2 рабочих дней.

