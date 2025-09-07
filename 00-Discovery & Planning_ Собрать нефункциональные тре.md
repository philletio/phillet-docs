<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Discovery \& Planning: Собрать нефункциональные требования

Ниже представлен документ «Нефункциональные требования» (NFR) для Philosopher’s Wallet. Он включает требования кительности (TPS), уровню сервиса (SLA) и соответствию GDPR. Эти параметры будут утверждены на этапе Discovery \& Planning.

## 1. Производительность (TPS)

**Цель:** обеспечить поддержку пиковых нагрузок пользователей с декларативными запросами и массовыми операциями.

- **Целевой реальный TPS (суммарно по всем сетям):** ≥ 200 транзакций/секунду
Обоснование: Solana может достигать 50 000 TPS теоретически, EVM – ~15 TPS в базовом слое; мультисетевой шлюз должен выдерживать объединённый пиковый поток от 10 000 активных пользователей (≈ 20 TPS/пользователь при batch-операциях)¹.
- **Max теоретический TPS (с учётом эскалации):** ≥ 1 000 TPS
- **Входной latency на транзакцию:** < 50 мс (от приёма операции до передачи в RPC)
- **Выходной latency (подтверждение операции):**
    - Для EVM: вплоть до первого подтверждения блока (≈ 12–15 с)
    - Для Solana: ≈ 400 мс


## 2. Доступность и SLA

**Цель:** гарантировать бесперебойный доступ к кошельку и среде разработки запросов.

- **Uptime сервисов (gRPC, REST, WebSocket):** ≥ 99.9% в месяц (не более 43 минут простоя)².
- **Среднее время отклика API:** < 200 мс (95-й процентиль)
- **Среднее время восстановления после сбоя (MTTR):** ≤ 30 минут
- **Соглашение об уровне обслуживания (SLA):**
    - Ежемесячные SLA отчёты по доступности
    - Кредиты пользователям при нарушении (например, 5% возврата MRR за каждый 0.1% падения доступности ниже 99.9%)


## 3. Конфиденциальность и GDPR

**Цель:** соответствовать требованиям GDPR при обработке персональных данных при использовании кошелька и маркетплейса шаблонов.

- **Личные данные «off-chain»:** хранить лишь pseudonymized идентификаторы (адреса не считаются персональными данными, но любые привязки к личности – off-chain).
- **Контроллер данных:** юридическое лицо-разработчик кошелька выступает Data Controller; обработка личных данных для KYC/AML передаётся партнёрам (MoonPay/Ramp).
- **Право на удаление (Art. 17 GDPR):** все off-chain записи (метаданные о шаблонах, истории операций) должны удаляться по запросу; в блокчейн ничего личного не пишется³.
- **Data Protection by Design (Art. 25):**
    - шифрование всех off-chain хранилищ (AES-256),
    - разграничение ролей (RBAC) для доступа к данным,
    - аудит логов доступа и изменений.
- **Международные передачи:** при необходимости передачи данных за пределы ЕС – использовать стандартные договорные положения (SCC).

**Источники:**

1. Реальные и теоретические метрики TPS популярных сетей[^1].
2. SLA-ориентированные показатели доступности сервисов[^2].
3. Рекомендации EDPB по GDPR и blockchain[^3].

<div style="text-align: center">⁂</div>

[^1]: https://hashlock.com/blog/understanding-tps-which-blockchains-are-the-fastest

[^2]: https://support.smartbear.com/alertsite/docs/monitors/sla/about-service-level-agreements.html

[^3]: https://www.privacyworld.blog/2025/05/from-blocks-to-rights-privacy-and-blockchain-in-the-eyes-of-the-eu-data-protection-authorities/

[^4]: https://techgdpr.com/industries/gdpr-compliance-for-blockchain-crypto-companies/

[^5]: https://www.cointracker.io/learn/transactions-per-second

[^6]: https://help.gladly.com/docs/sla-benchmarks

[^7]: https://tangem.com/en/blog/post/measuring-blockchain-speeds-what-is-tps/

[^8]: https://www.vivantio.com/blog/what-is-a-service-based-sla/

[^9]: https://aphaia.co.uk/edpb-guidelines-on-blockchain-and-gdpr-compliance-key-considerations-for-data-controllers/

[^10]: https://chainspect.app/blog/transactions-per-second-tps

[^11]: https://www.givainc.com/blog/what-are-key-sla-metrics-help-measure-performance/

[^12]: http://www.jatit.org/volumes/Vol99No23/25Vol99No23.pdf

[^13]: https://www.suissebank.com/en/transactions-per-second-crypto-a-look-at-blockchain-speed-for-business-use.html

[^14]: https://www.ibm.com/think/topics/sla-metrics

[^15]: https://www.edpb.europa.eu/system/files/2025-04/edpb_guidelines_202502_blockchain_en.pdf

[^16]: https://shardeum.org/blog/transactions-per-second-tps-blockchain/

[^17]: https://www.expre.co.uk/why-is-an-website-service-level-agreement-sla-so-important/

[^18]: https://www.omfif.org/2025/06/european-data-protection-board-puts-blockchain-at-a-gdpr-crossroads/

[^19]: https://support.blockchain.com/hc/en-us/articles/360018751932-What-countries-are-supported-for-verification-and-which-documents-does-Blockchain-com-accept-by-country

[^20]: https://www.atlassian.com/itsm/service-request-management/slas

