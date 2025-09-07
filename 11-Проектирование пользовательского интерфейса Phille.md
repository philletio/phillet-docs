<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Проектирование пользовательского интерфейса Phillet — The Philosopher’s Wallet

Ниже приведён детальный скелет UX-решения: какие экраны формы, компоненты и сценарии потребуется реализовать, — а также карта переходов для всей веб-версии MVP.

## 1. Архитектура экранов

| № | Экран | Цель | Ключевые элементы управления |
| :-- | :-- | :-- | :-- |
| 1 | **Welcome / Landing** | Первое знакомство, CTA «Создать / Импортировать кошелёк» | -  Кнопки `Create Wallet` и `Import Seed` -  Слайдер преимуществ -  Лёгкий тёмный / светлый переключатель |
| 2 | **Wallet Setup** | Пошаговый мастер генерации/импорта сид-фразы | -  Прогресс-бар 3 шагов -  Tooltip-подсказки о безопасности -  Radio `12 / 24 words` |
| 3 | **Dashboard** (главная) | Единый обзор портфеля и быстрых действий | -  Карточка суммарного баланса -  Таб «Assets |
| 4 | **Asset Detail** | Детализация конкретного токена | -  График цены D3 (24 ч / 7 д) -  Кнопки `Send` и `Swap` -  Таблица транзакций -  Поле расчёта PnL |
| 5 | **Send Form** | Отправка средств | -  Input-адрес (QR-сканер) -  Ползунок суммы + Max -  Селектор токена -  Выпадашка «Оплатить gas токеном X» |
| 6 | **Receive Form** | Получение средств | -  QR-код адреса -  Кнопки `Copy` и `Share` -  Выпадашка сети (EVM / Solana) |
| 7 | **Swap Form** | DEX-обмен | -  Поля `From` / `To` с автопоиском токена -  Индикатор «Лучший курс (1inch/Jupiter)» -  Поле допустимого slippage -  Прогноз fee + markup |
| 8 | **DSL IDE** | Редактор запросов-скриптов | -  Monaco-editor с автокомплитом -  Панель «Play / Dry-run» -  Консоль результатов -  Боковая библиотека шаблонов |
| 9 | **Automation Manager** | Список активных триггеров | -  Таблица «Название |
| 10 | **Template Marketplace** | Каталог готовых рецептов | -  Фильтры (Категория, Сеть, Автор) -  Карточка с рейтингом ⭐ -  Кнопка `Install` -  Модал с кодом и разрешениями |
| 11 | **Analytics** | Расширенные отчёты | -  Дашборд ClickHouse (PnL, доходность DeFi) -  Фильтр по диапазону дат -  Экспорт CSV |
| 12 | **Notifications Center** | Алёрты и логи | -  Таб «Alerts |
| 13 | **Billing \& Quota** | Статистика использованных invocations | -  Прогресс-бар квоты -  История платежей (CoinPayments) -  Кнопка `Upgrade` |
| 14 | **Settings** | Профиль и безопасность | -  Табы `General | Security | Networks` -  Переключатель биометрии -  Кнопка `Export Seed` (двойное подтверждение) |

## 2. Карта переходов (User-Flow)

```
Welcome
   │
   ▼
Wallet Setup ──► Dashboard
                     ├──► Asset Detail
                     │       └──► (Send Form / Swap Form)
                     ├──► Send Form
                     ├──► Receive Form
                     ├──► Swap Form
                     ├──► DSL IDE ──► Automation Manager ──┐
                     ├──► Template Marketplace ────────────┤
                     ├──► Analytics ───────────────────────┤
                     ├──► Notifications ───────────────────┤
                     ├──► Billing & Quota ─────────────────┤
                     └──► Settings ────────────────────────┘
(Return стрелкой «Назад» всегда ведёт в Dashboard)
```


## 3. UX-принципы и паттерны

1. **Progressive Disclosure**
Сначала только базовые операции. Раскладка DeFi-отчётов и IDE раскрывается после первой транзакции.
2. **Inline-Education**
Tooltip-микрокопи для сложных понятий (Gas, Slippage, Paymaster). Первый запуск IDE открывает интерактивный тур.
3. **Визуальные сигналы безопасности**
    - Зелёная рамка адреса, прошедшего checksum
    - Жёлтый баннер при низком native-балансе
    - Красный диалог при попытке отправить всё (anti-fat-finger)
4. **Унифицированный FAB («+») внизу справа**
Максимально быстрый доступ к Send / Receive / Swap из любого внутреннего экрана.
5. **Семисегментная навигация**
Верхнее горизонтальное меню держит ключевые разделы (IDE, Marketplace, Analytics). На мобиле превращается в таб-бар.
6. **Эффект «loading skeleton»** для сетевых задержек (EVM 12 s) — уменьшает субъективное ожидание.

## 4. Ключевые компоненты UI-кита

| Компонент | Функция | Особенности |
| :-- | :-- | :-- |
| **TokenChip** | Быстрое отображение символа + иконки | Поддерживает сети цвет-кодом |
| **GasBadge** | Показывает способ оплаты fee | Tooltip с breakdown ETH / USDC |
| **QuotaProgress** | Использование compute-квоты | Цветовая шкала 0-80-100% |
| **RiskTag** | Уровень риска протокола DeFi | Зеленый/Жёлтый/Красный |
| **ScriptCard** | Предпросмотр шаблона | Diff-подсветка изменений версий |
| **GraphPathViewer** | Визуализация AQL-пути | Использует vis-network, zoom |

## 5. Онбординг-FLOW (micro-UX)

1. **Welcome** → CTA → *3-шаговый wizard*
– шаг 1: генерация сид-фразы (copy \& confirm)
– шаг 2: выбор сетей (Ethereum+Solana по умолчанию)
– шаг 3: подсказка «Пополните USDC для оплаты скриптов»
2. **Empty-state Dashboard**
Иллюстрация + кнопку «Получить депозит» (Receive Form) и «Познакомиться с шаблонами» (Marketplace).

## 6. Адаптация под мобильные устройства

- Bottom-sheet модалы для Send/Swap.
- Переключатель сетей в виде свайпа-карусели.
- IDE на мобиле = read-only + запуск сохранённых скриптов, без полноценного редактора.


## 7. Почему такое распределение экранов?

| Требование | Реализация |
| :-- | :-- |
| Быстрая ежедневная задача (проверить баланс) | Мини-карточка summary на Dashboard |
| Глубокий анализ | Переход в Analytics, более тяжёлый ClickHouse-UI |
| Мощная автоматизация | IDE + Automation Manager отдельными разделами, чтобы не пугать новичков |
| Социальное расширение (шаблоны) | Marketplace с рейтингами и фильтрами |
| Монетизация и контроль затрат | Billing-экран с прогресс-баром и мгновенным `Upgrade` |

## 8. Следующие шаги design-спринта

1. Создать low-fi прототип (Figma / Penpot) по вышеуказанной навигации.
2. Провести 5 юзабилити-тестов (think-aloud) на сценарии «Send + Swap + IDE dry-run».
3. Зафиксировать pain-points, скорректировать микротексты.
4. Перейти к high-fi UI-kit (включая color-tokens для light/dark).

Такой UX-каркас обеспечивает быстрое MVP-time-to-market и создаёт основу для последующего масштабирования (paymaster-UX, DAO-модуль) без переработки фундаментальной навигации.

<div style="text-align: center">⁂</div>

[^1]: https://pageflows.com/resources/crypto-ui-ux-design/

[^2]: https://blog.logrocket.com/building-defi-dashboard-developers-guide/

[^3]: https://www.figma.com/community/file/1270704469941195654/cryptocanvas-a-blockchain-ui-design-odyssey

[^4]: https://www.spacekayak.xyz/blogs/5-ux-design-principles-for-the-best-crypto-wallet-experience

[^5]: https://thirdweb.com/learn/guides/account-abstraction-the-developers-guide

[^6]: https://www.numberanalytics.com/blog/crypto-ux-best-practices

[^7]: https://dribbble.com/tags/defi-dashboard

[^8]: https://avark.agency/learn/article/blockchain-ux-design-guide/

[^9]: https://www.transfi.com/blog/reducing-abandonment-rates-in-crypto-onboarding-with-transfi-a-ux-success-story

[^10]: https://dev.to/mbogan/web3-onboarding-is-terrible-how-to-make-it-better-with-account-abstraction-and-flow-184d

[^11]: https://merge.rocks/industries/crypto-wallets

[^12]: https://dribbble.com/tags/defi-dashboard-design

[^13]: https://www.reddit.com/r/ethdev/comments/nex7ok/ux_ui_and_blockchain_development_tips_advice/

[^14]: https://heartbeat.ua/blog/web3-ux-ui-design-building-a-user-friendly-crypto-wallet

[^15]: https://hackernoon.com/the-path-to-a-seamless-web3-account-abstraction-from-flow-part-1

[^16]: https://procreator.design/blog/designing-for-blockchain-best-ux-practices/

[^17]: https://www.behance.net/search/projects/defi ui design

[^18]: https://clay.global/crypto

[^19]: https://dribbble.com/search/crypto-onboarding

[^20]: https://www.alchemy.com/overviews/what-is-account-abstraction

