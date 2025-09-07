<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Выбор тарифов и платёжного шлюза для Philosopher’s Wallet

Для обеспечения приёма оплаты криптовалютой за исполнение скриптов DSL в Philosopher’s Wallet рассмотр параметры тарифов и сравним основные крипто-платёжные провайдеры.

## 1. Платёжные шлюзы: сравнение ключевых характеристик

| Шлюз | Комиссия | Поддержка токенов | Фиатная выплата | Примечания |
| :-- | :-- | :-- | :-- | :-- |
| Coinbase Commerce[^1] | 1% | BTC, ETH, USDC, USDT, LTC, DOGE, … | Crypto (USDC, USDT) | Простая интеграция, flat-fee, нет вывода в фиат напрямую |
| BitPay[^2] | 1–2% + \$0.25 | BTC, BCH, ETH, DOGE, LTC, XRP, USDC, BUSD, DAI, … | Фиат (банковский счёт) | Авто-конвертация в фиат, chargeback-free |
| CoinPayments[^3] | 0.5% | >100 монет | Crypto | Низкая комиссия, нет дополнительных сборов, network-fee отдельно |
| CoinGate[^4][^5][^6] | 1% | BTC, ETH, BNB, USDC, SOL, … | Crypto или фиат (EUR, USD) | Transparent pricing, гибкие payout, без setup-fee |
| Stripe Stablecoin[^7] | 1.5% | USDC (Ethereum, Solana, Polygon, Base) | Фиат (USD, EUR, GBP) | Можно комбинировать с обычными картами, KYC через Stripe |

## 2. Рекомендации по выбору шлюза

1. **CoinPayments (0.5%)**
– **Плюсы**: самая низкая комиссия, поддержка широкой линейки токенов, простая модель.
– **Минусы**: нет автоматической конвертации в фиат, придётся самостоятельно управлять выводом.
– **Подходит**, если вы хотите минимизировать операционные расходы и оставлять расчёты в крипте.
2. **Coinbase Commerce (1%)**
– **Плюсы**: простота интеграции, нет минимального объёма, широкая аудитория Coinbase.
– **Минусы**: комиссия выше, только flat-fee; нет фиата-пула.
– **Подходит**, если важна скорость внедрения и доверие к бренду.
3. **BitPay (1–2% + \$0.25)**
– **Плюсы**: автоматическая конвертация в фиат, chargeback-free, enterprise-функции.
– **Минусы**: относительно высокая комиссия, фиксированный сбор.
– **Подходит**, если нужна выплата в фиат и минимизировать волатильность.
4. **CoinGate (1%)**
– **Плюсы**: возможность выплаты как в крипту, так и в фиат, без setup-fee.
– **Минусы**: средняя комиссия.
– **Подходит** для гибридных моделей выплат.
5. **Stripe Stablecoin (1.5%)**
– **Плюсы**: интеграция с существующей Stripe-инфраструктурой, поддержка подписок.
– **Минусы**: лишь USDC, комиссия выше.
– **Подходит**, если вы уже используете Stripe для фиата и хотите расшириться на crypto.

## 3. Предлагаемая тарифная модель и интеграция

Мы выбрали **гибридную модель** оплаты за compute: flat-fee подписка + pay-per-run сверх квоты. Чтобы минимизировать фрикции, советуем:

- **Основной шлюз**: CoinPayments (0.5%).
– Низкая комиссия снижает операционные расходы на выполнение скриптов.
– Поддержка широкого набора токенов позволит пользователям платить тем, что удобно.
- **Fallback-шлюз**: Coinbase Commerce (1%).
– Автоматический резервный вариант, если в CoinPayments нет нужного токена или возникли проблемы.
– Быстро добавить в UI как «оплатить крипто-токеном» вариант №2.


### Поток оплаты

1. При достижении квоты подсчитать потреблённый compute и показать стоимость в токенах.
2. Проверить наличие баланса у пользователя.
3. Сформировать платёжную ссылку/инвойс через CoinPayments API.
4. При неуспешной попытке автоматом переключаться на Coinbase Commerce.
5. После подтверждения платежа продолжить выполнение (или возобновить в dry-run).

## 4. Следующие шаги

1. Зарегистрироваться в CoinPayments и получить API-ключи.
2. Реализовать в Billing Service адаптеры для CoinPayments и Coinbase Commerce.
3. Настроить Webhook-обработчики для подтверждения платежей и обновления квот.
4. Провести end-to-end тестирование: генерация расчёта стоимости → оплата → подтверждение → запуск скрипта.
5. Обновить документацию и UI: выбор шлюза, расчёт стоимости, история платежей.

Таким образом, сочетание CoinPayments и Coinbase Commerce обеспечит низкие комиссии, надёжность и гибкость приёма крипто-платежей в Philosopher’s Wallet.

<div style="text-align: center">⁂</div>

[^1]: https://help.coinbase.com/en/commerce/getting-started/fees

[^2]: https://www.bitpay.com/pricing

[^3]: https://www.coinpayments.net/help-fees

[^4]: https://www.g2.com/products/coingate/pricing

[^5]: https://www.trustradius.com/products/coingate-crypto-payment-processor/pricing

[^6]: https://coingate.com/pricing

[^7]: https://docs.stripe.com/crypto/stablecoin-payments

[^8]: https://support.bitpay.com/hc/en-us/articles/203324073-What-fees-will-I-pay-to-use-BitPay-for-payment-processing

[^9]: https://www.bydfi.com/en/questions/what-are-the-fees-associated-with-using-coinpayments-com-for-digital-currency-transactions

[^10]: https://www.appypieautomate.ai/blog/reviews/coinbase-commerce-review

[^11]: https://flipster.io/en/blog/crypto-exchanges-ranked-by-lowest-fees-comparison-guide

[^12]: https://docs.stripe.com/payments/crypto

[^13]: https://www.investopedia.com/terms/c/coinbase-commerce.asp

[^14]: https://paymentfordevs.com/providers/bitpay

[^15]: https://stripe.com/use-cases/crypto

[^16]: https://help.coinbase.com/en/coinbase/trading-and-funding/pricing-and-fees/fees

[^17]: https://www.reddit.com/r/Bitcoin/comments/13d1cma/bitpay_fee_super_duper_high_please_help/

[^18]: https://www.linkedin.com/posts/coinpayments-inc_future-cryptocurrency-business-activity-7204754009172164608-17bV

[^19]: https://coingate.com

[^20]: https://www.pymnts.com/cryptocurrency/2024/stripe-is-bringing-back-crypto-payments-citing-real-utility/

