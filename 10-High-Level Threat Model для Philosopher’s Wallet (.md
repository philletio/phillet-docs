<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# High-Level Threat Model для Philosopher’s Wallet (Ethereum + Solana)

Для систематизации угроз применяется методология STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure Denial of Service, Elevation of Privilege). Ниже приведён агрегированный список ключевых угроз и возможные смягчающие меры.

## 1. Spoofing (Подделка личности)

– **Угроза**: неавторизованный доступ к ключам/учётным данным пользователя (seed-фраза, приватный ключ).

- Клиентская фишинг-страница, компрометация браузерного расширения.
- Подмена RPC-эндпоинта → захват транзакций.
– **Митигирующие меры**:
- Аппаратная подпись (Ledger/Trezor) для критичных операций.
- Верификация TLS и certificate pinning при подключении к RPC.
- Client-side encrypted keystore (AES-256, PBKDF2, argon2).


## 2. Tampering (Подмены и изменение данных)

– **Угроза**: изменение транзакции “на лету” (man-in-the-middle), подлoжные подписанные payload’ы.

- Intercept и модификация RPC-responses (балансы, nonce).
- Изменение шаблонов DSL в marketplace.
– **Митигирующие меры**:
- gRPC mutual TLS для internal-сервисов.
- Контроль версий и подпись шаблонов (code signing).
- Ограничение прав скриптов (RBAC, лимиты газа).


## 3. Repudiation (Отрицание факта действия)

– **Угроза**: пользователь отрицает, что он инициировал большую (batch) операцию.

- Неоднозначные логи выполнения DSL-скрипта.
- Отсутствие аудита вложенных операций.
– **Митигирующие меры**:
- Immutable audit-trail (append-only log) с подписью транзакций.
- Push-уведомления при каждом автоматическом запуске скрипта.


## 4. Information Disclosure (Раскрытие данных)

– **Угроза**: утечка приватных ключей, seed-фраз, пользовательских скриптов и шаблонов.

- База шаблонов без шифрования (клонирование).
- Логи с PII (email, IP) без маскировки.
– **Митигирующие меры**:
- Шифрование at-rest (AES-256) и in-transit (TLS1.3).
- Псевдонимизация метаданных, хранение off-chain без PII.
- RBAC + разделение ролей на dev/prod.


## 5. Denial of Service (Отказ в обслуживании)

– **Угроза**: перегрузка RPC-слоя, DSL-среды, ClickHouse-кластера или WebSocket-каналов.

- Массовый запуск тяжёлых скриптов DOS-назначенной атакой.
- Флуд транзакциями через микротранзакции.
– **Митигирующие меры**:
- Rate-limiting на уровне API-gateway (Istio).
- Sandbox-лимиты на CPU/память/газ для каждого скрипта.
- Circuit breaker и auto-scaling для ClickHouse и backend-сервисов.


## 6. Elevation of Privilege (Повышение привилегий)

– **Угроза**: злоумышленник получает права модератора шаблонов или админа.

- Сompromise CI/CD-credentials → внедрение вредоносных шаблонов.
- Эксплойт уязвимости в панели администрирования.
– **Митигирующие меры**:
- MFA для админ-аккаунтов, least-privilege принципы.
- Регулярный SAST/DAST и пентест админ-сервисов.
- Audit-логирование всех действий администраторов.

**Источники метрик и best practices:**
– STRIDE модель угроз (Microsoft Threat Modeling)
– OWASP API Security Top 10
– NIST SP 800-53 Security Controls

