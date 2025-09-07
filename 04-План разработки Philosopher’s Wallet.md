<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# План разработки Philosopher’s Wallet

Philosopher’s Wallet — это некастодиальный мультисетевой Web-кошелёк с расширенной аналитикой портфеля Ниже представлена техническая дорожная карта на первые 50 рабочих дней и детальная декомпозиция работ, где ни одна задача не превышает двух дней. Такой granularity упрощает параллельную разработку, ускоряет ревью и повышает предсказуемость спринтов[^1][^2].

## Высокоуровневая дорожная карта

План разделён на семь фаз: от Discovery до Beta-релиза. Последовательность и длительности фаз выведены из типовой практики разработки криптокошельков[^3][^4].

![Дорожная карта: ключевые фазы разработки Philosopher’s Wallet за 50 рабочих дней](https://ppl-ai-code-interpreter-files.s3.amazonaws.com/web/direct-files/d7f29a698791e0723deef6fb994048f9/6beed042-49a9-44db-bc4b-ea2bb868a394/6ac1a49a.png)

Дорожная карта: ключевые фазы разработки Philosopher’s Wallet за 50 рабочих дней

## Этапы и декомпозиция задач

В таблицах указаны: приоритет (P1–P3), длительность задачи (часы / дни) и минимально необходимый состав исполнителей.

### 1. Discovery \& Planning (5 дней)

| №   | Задача                                                         | P   | Длительность | Роли                 |
| :-- | :------------------------------------------------------------- | :-- | :----------- | :------------------- |
| 1   | Сформировать product-vision и целевые KPI                      | P1  | 4 ч          | PO, Tech Lead        |
| 2   | Утвердить поддерживаемые сети (ETH, Polygon, BNB, Solana, TON) | P1  | 1 д          | PO, Blockchain Arch. |
| 3   | Собрать нефункциональные требования (TPS, SLA, GDPR)           | P1  | 1 д          | BA, SRE              |
| 4   | Составить high-level threat model                              | P1  | 1 д          | Security Eng.        |
| 5   | Разметить эпики и user-stories в backlog (Jira)                | P2  | 1 д          | Scrum Master         |

### 2. Architecture \& Crypto Core (10 дней)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Спроектировать HD-иерархию (BIP-32/44) | P1 | 1 д | Go Dev |
| 2 | Реализовать модуль генерации сид-фразы 24 слов (SLIP-39) | P1 | 1 д | Go Dev |
| 3 | Инкапсулировать ECDSA \& Ed25519 подпись в gRPC-сервисе | P1 | 2 д | Go Dev, Rust Dev |
| 4 | Настроить HSM-stub для аппаратной подписи Ledger | P2 | 1 д | Rust Dev |
| 5 | Подготовить proto-контракты API v1 (Generate, Sign, Verify) | P1 | 1 д | Go Dev |
| 6 | Конфигурировать CI pipeline (lint, unit tests) | P1 | 0.5 д | DevOps |
| 7 | Написать 80% покрытие unit-тестами core-crypto | P2 | 2 д | Go Dev |
| 8 | Провести статический анализ (gosec, cargo-audit) | P1 | 0.5 д | Security Eng. |

### 3. Multi-Chain Connectors (10 дней)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Поднять light-ноды: geth, polygon-edge | P1 | 1 д | DevOps |
| 2 | Интегрировать JSON-RPC слой (eth_getBalance, sendRawTx) | P1 | 1 д | Go Dev |
| 3 | Подключить Solana gRPC gateway (solana-go-sdk) | P1 | 1 д | Go Dev |
| 4 | Реализовать TON lite-server adapter | P2 | 2 д | Rust Dev |
| 5 | Унифицировать модель транзакции через protobuf | P1 | 1 д | Go Dev |
| 6 | Добавить обработку re-org \& fork events | P2 | 1 д | Go Dev |
| 7 | Писать логи в OpenTelemetry \& Prometheus | P1 | 1 д | DevOps |
| 8 | Юнит-тесты коннекторов с mock-RPC | P2 | 2 д | QA, Go Dev |

### 4. Frontend MVP (8 дней)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Настроить Next.js + TypeScript workspace | P1 | 0.5 д | FE Dev |
| 2 | Реализовать импорт сид-фразы / создание кошелька | P1 | 1 д | FE Dev |
| 3 | Отрисовать список активов с реальным балансом | P1 | 1 д | FE Dev |
| 4 | Добавить QR-сканер (Web API) для адресов | P2 | 1 д | FE Dev |
| 5 | Сделать модальное окно отправки транзакции | P1 | 1 д | FE Dev |
| 6 | Подключить WebSocket-подписку на новые блоки | P1 | 1 д | FE Dev |
| 7 | Встроить i18n (EN/RU) | P3 | 0.5 д | FE Dev |
| 8 | Настроить Storybook/Chromatic CI | P2 | 1 д | FE Dev |

### 5. Analytics \& Swap Engine (8 дней)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Развёрнуть ClickHouse cluster (docker-compose) | P1 | 0.5 д | DevOps |
| 2 | Импортировать транзакции через Hydra-ETL pipeline | P1 | 1 д | Go Dev |
| 3 | Сформировать materialized views для PnL и yield | P2 | 1 д | Data Eng. |
| 4 | Написать gRPC endpoint /portfolio/summary | P1 | 1 д | Go Dev |
| 5 | Интегрировать 1inch swap API, добавить 0.5% markup | P1 | 1 д | Go Dev |
| 6 | Реализовать smart-order-routing (best-quote) | P2 | 2 д | Go Dev |
| 7 | Тест-каверидж 70% для swap-engine | P1 | 1.5 д | QA |

### 6. QA \& Security Audit (6 дней)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Запустить fuzz-тесты приватного ключа (go-fuzz) | P1 | 1 д | Security Eng. |
| 2 | Провести динамический анализ (OWASP ZAP) фронта | P1 | 0.5 д | QA |
| 3 | Выполнить ручное smoke-тестирование multichain-flows | P1 | 1 д | QA |
| 4 | Сценарии холодного восстановления по seed | P1 | 1 д | QA |
| 5 | Stresstest ClickHouse 20 К RPS | P2 | 1 д | QA, DevOps |
| 6 | Финальный code-review + SAST (gosec, Bandit) | P1 | 1.5 д | Security Eng., Leads |

### 7. Beta Release \& Deployment (3 дня)

| № | Задача | P | Длительность | Роли |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Собрать Docker images и подписать SBOM | P1 | 0.5 д | DevOps |
| 2 | Настроить Helm-chart в k8s-staging | P1 | 1 д | DevOps |
| 3 | Катить Canary 50% трафика, мониторить SLO (24 ч) | P1 | 1.5 д | SRE, DevOps |

## Agile-подход к управлению

Разбиение работы на задачи ≤ 2 дней соответствует рекомендациям Scrum Guide по минимизации неопределённости и повышению прозрачности бэклога[^5][^6]. Небольшие deliverables стабилизируют throughput-метрику, упрощают WIP-лимиты Kanban-доски и позволяют быстро реагировать на изменения сети (форки, хард-фокусы)[^7][^2]. Планируемые фазы коррелируют с типовой логикой wallet-разработки: выбор цепей, реализация key-management, интеграция RPC, UI/UX, слой аналитики, тестирование и релиз[^3][^4][^8].

## Заключение

Чёткая многоуровневая структура — от фаз к двухдневным задачам — обеспечивает предсказуемость графика, ускоряет код-ревью и снижает риски безопасности. Следуя этой карте, команда из 6-8 инженеров может выпустить публичную бету Philosopher’s Wallet за 10 недель, после чего перейти к итеративному расширению функционала (staking, NFT-галерея, мобильные клиенты) без технического долга и с полной трассировкой требований.

<div style="text-align: center">⁂</div>

[^1]: https://userstorymap.io/task-decomposition-in-agile/

[^2]: https://www.agilesherpas.com/blog/agile-work-breakdown

[^3]: https://sibdev.pro/crypto-wallets

[^4]: https://pixelettetech.com/blog/beginners-guide-to-cryptocurrency-wallet-development

[^5]: https://www.scrum.org/resources/blog/product-backlog-levels-decomposition

[^6]: https://www.altexsoft.com/blog/product-backlog/

[^7]: https://dev.to/pro-project-mngr/task-decomposition-make-projects-manageable-and-successful-for-business-analysts-scrum-masters-20ol

[^8]: https://morsoftware.com/blog/crypto-wallet-development

[^9]: https://www.purrweb.com/ru/blog/kak-sozdat-kriptokoshelek/

[^10]: https://b2broker.com/ru/news/learning-the-basics-of-cryptocurrency-wallet-development/

[^11]: https://scand.com/ru/company/blog/how-to-create-a-cryptocurrency-wallet/

[^12]: https://polygant.net/ru/fintech-apps/razrabotka-kriptokoshelkov/

[^13]: https://merehead.com/ru/blog/cryptocurrency-wallet-development/

[^14]: https://incrypted.com/crypto-wallet-kak-sozdat/

[^15]: https://bitriver.com/blog/kriptokoshelki-vidy/

[^16]: https://chillicode.agency/blog/razrabotka-kriptokoshelkov

[^17]: https://sunscrypt.ru/blog/goryachie-koshelki/kak-sozdat-bitkoin-koshelyok-etapy-registracii/

[^18]: https://www.youtube.com/watch?v=aiSpcL_Vuh4

[^19]: https://www.youtube.com/watch?v=3rxfuVoj_hc

[^20]: https://www.youtube.com/watch?v=R4mmcs3pJ9E

[^21]: https://www.youtube.com/watch?v=AZdnL7tSgHE

[^22]: https://www.youtube.com/watch?v=3Bhe3l7i1Ds

[^23]: https://www.youtube.com/watch?v=5bp4q3zEOWA

[^24]: https://www.youtube.com/watch?v=GJQQ7fstjmE

[^25]: https://www.youtube.com/watch?v=Asqr-nPYp-Q

[^26]: https://www.debutinfotech.com/blog/blockchain-wallet-development-complete-guide

[^27]: https://tokenminds.co/blog/knowledge-base/cryptocurrency-wallet-development-step-by-step-guide

[^28]: https://www.leewayhertz.com/crypto-wallet-development-solution/

[^29]: https://amela.tech/the-ultimate-guide-to-crypto-wallet-development-for-enterprises/

[^30]: https://sdk.finance/crypto-wallet-development/

[^31]: https://innowise.com/blog/blockchain-wallet-app-development/

[^32]: https://coredevsltd.com/articles/cryptocurrency-wallet-development/

[^33]: https://www.meegle.com/blogs/product-backlog-examples

[^34]: https://www.telerik.com/blogs/a-few-tips-how-to-decompose-user-stories-and-assign-tasks

[^35]: https://mypmdiary.com/decomposing-product-features-into-stories/

