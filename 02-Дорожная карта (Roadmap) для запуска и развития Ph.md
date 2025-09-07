<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Дорожная карта (Roadmap) для запуска и развития Philosopher’s Wallet

Дорожная карта разбита на три этапа (Year 0.5, Year 1, Year2–3) с ключевыми вехами и контролируемыми результатами.

## Этап 1: MVP и выход на рынок (0–6 месяцев)

**Цель:** реализовать ядро кошелька, базовую DSL-IDE и гибридную модель оплаты.

● M1 (0–1 мес)

- Завершение Discovery \& Planning: vision, KPI, NFR, threat model.
- Формирование команды, настройка репозиториев и CI/CD.

● M2 (1–3 мес)

- Backend Core (Go/Rust):
– HD-менеджмент ключей, gRPC-API для Generate/Sign/Verify.
– Интеграция EVM + Solana light-nodes и unified RPC-layer.
- Frontend MVP (Next.js/TS): Import seed, баланс, простые свапы.
- DSL-Engine: парсер, базовый SELECT…FROM, EXECUTE WHEN.

● M3 (3–5 мес)

- Analytics \& Swap Engine: ClickHouse, Hydra-ETL, materialized views, 1inch-swap с markup 0.5%.
- Billing Service (Go + Stripe): гибридная модель, квоты, overage.
- IDE: автокомплит, inline-preview, dry-run.

● M4 (5–6 мес)

- QA \& Security: fuzz-тесты, OWASP ZAP, manual smoke-тесты, code audit.
- Beta Release: Docker, Helm, canary (50% трафика), сбор обратной связи.


## Этап 2: Маркетплейс шаблонов и ранняя децентрализация (6–12 месяцев)

**Цель:** запустить централизованный каталог DSL-шаблонов и подготовить фундамент для DAO.

● M5 (6–8 мес)

- Marketplace MVP (централизованный):
– UI каталога, CRUD-API, модерационная панель, сбор метрик.
– Интеграция template publishing в IDE.

● M6 (8–10 мес)

- Аналитика использования шаблонов: отслеживание скачиваний, рейтинги, метрики DSL-активности.
- Пилотный набор авторов и программный грант-фонд для контента.

● M7 (10–12 мес)

- Прототип DAO-модуля (on-chain registry):
– Smart-contract registry + basic governance (proposal, voting).
– Off-chain индекс (TheGraph) и Web3-bridge в UI.
- Подготовка аудита смарт-контрактов.


## Этап 3: Полноценный DAO, Enterprise и масштабирование (12–36 месяцев)

**Цель:** перейти к децентрализованному управлению, открыть Enterprise-API, расширить экосистему.

● M8 (12–18 мес)

- Запуск DAO-репозитория: on-chain registry, голосование за шаблоны, переход части шаблонов под DAO-модерацию.
- Запуск governance token и крипто-стейкинг-механики.

● M9 (18–24 мес)

- Enterprise API Tier:
– REST/gRPC доступ к историческим данным, SLA 99.9%, SAML SSO, multi-sig.
- Mobile SDKs (iOS/Android) и CLI-инструменты для интеграций.

● M10 (24–36 мес)

- Internationalization \& Compliance: локализация, GDPR-full, лицензии.
- White-label решения для банков/финтех-компаний.
- AI/ML-модули: оптимизация газа, рекомендации по скриптам.
- Community-Governed Grants: развитие экосистемы через грантовые программы.


### Ключевые контролируемые результаты (OKR)

| Этап | Основные метрики |
| :-- | :-- |
| MVP (6 мес) | MAU ≥ 10 000; Retention Day 7 ≥ 30%; ≥ 1 000 DSL-скриптов |
| Marketplace | ≥ 200 шаблонов; > 1 000 установок; конверсия Pro ≥ 3% |
| DAO \& Scale | DAO-участников ≥ 2 000; Enterprise-клиенты ≥ 10; MRR ≥ \$100 000 |

Эта дорожная карта обеспечивает поэтапную реализацию с быстрым MVP, ранней монетизацией и постепенным переходом к децентрализации, сохраняя контроль качества и управляемость рисков.

