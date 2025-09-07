<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Документация DSL для Philosopher’s Wallet

Philosopher’s Wallet предлагает **интерактивную декларативную IDE** для управления, анализа и автоматизации on-chain активов сетях Ethereum и Solana. Ниже представлено полное описание синтаксиса языка запросов (DSL), расширенное поддержкой графовых конструкций, а также примеры использования.

## 1. Основные принципы DSL

1. **Декларативность**: описываете *что* выполнить, а не *как*.
2. **SQL-подобие**: знакомая семантика `SELECT…FROM…WHERE…`.
3. **Графовые запросы**: конструкции по аналогии с ArangoDB AQL (`FOR…IN…GRAPH`).
4. **Безопасность**: всё исполняется в WASM-песочнице с лимитами газа/CPU и RBAC.
5. **Кросс-сеть**: операции привязаны к `chain` (например, `eth.mainnet`, `sol.mainnet`).

## 2. Грамматика языка (упрощённая)

```
<statement>       ::= QUERY | ACTION | GRAPH_TRAVERSAL | TEMPLATE | SCHEDULE

QUERY             ::= SELECT <fields> FROM <source> [WHERE <predicate>]
ACTION            ::= EXECUTE <command> [WHEN <trigger>]
GRAPH_TRAVERSAL   ::= FOR <vars> IN <depth> <direction> <start> GRAPH <graph>
                       [PRUNE <predicate>] [OPTIONS <opts>] [RETURN <expr>]
TEMPLATE          ::= TEMPLATE <name>([<params>]) { <statement>* }
SCHEDULE          ::= RUN <statement> [AS <alias>] [START <ts>] [LIMIT <n>]
```


## 3. Табличные запросы

### Пример 1: Топ-5 токенов по USD-ценности

```plw
SELECT symbol, balance * price_usd AS usd_value
FROM portfolio
WHERE chain = 'eth.mainnet'
ORDER BY usd_value DESC
LIMIT 5;
```


### Пример 2: Ежедневная PnL-аналитика

```plw
SELECT date, sum((price_close - price_open) * volume) AS daily_pnl
FROM tx
WHERE chain = 'sol.mainnet'
  AND address = wallet
GROUP BY date
ORDER BY date DESC;
```


## 4. Управляющие действия (Actions)

### Пример 3: Триггер уведомления о крупном переводе

```plw
EXECUTE notify("Whale transfer:", tx_id, value_usd)
WHEN event(chain='eth.mainnet', topic='Transfer', address=wallet)
  AND value_usd > 10000;
```


### Пример 4: Периодический ребаланс портфеля

```plw
EXECUTE swap(from='USDC', to='ETH', amount=excess)
WHEN EVERY 1d
  AND (SELECT pct_of_portfolio('ETH') > 60%);
```


## 5. Графовые запросы

### Синтаксис

```
FOR v[, e[, p]] IN <min>..<max> {OUTBOUND|INBOUND|ANY} <start> GRAPH '<graph>'
  [PRUNE <predicate>] [OPTIONS { uniqueVertices, bfs }]
RETURN <expression>;
```


### Пример 5: Обход прямых связей (1 уровень)

```plw
FOR v IN 1..1 OUTBOUND wallet GRAPH 'knows_graph'
RETURN v;
```


### Пример 6: Обход до 3-х шагов с путём и ребром

```plw
FOR v, e, p IN 1..3 OUTBOUND wallet GRAPH 'tx_graph'
RETURN { vertex: v, edge: e, path: p };
```


### Пример 7: Обход с условием PRUNE

```plw
FOR v IN 1..5 ANY wallet GRAPH 'tx_graph'
PRUNE v.balance_usd < 1000
RETURN v;
```


## 6. Шаблоны и планировщик

### Пример 8: Определение и запуск шаблона

```plw
TEMPLATE stake_eth(amount) {
  EXECUTE stake(protocol='Lido', amount=amount)
  WHEN ONCE;
}

RUN stake_eth(10*ETH) AS my_stake;
```


### Пример 9: Шаблон графового трейсинга

```plw
TEMPLATE trace_whale(depth) {
  FOR v, e, p IN 1..depth OUTBOUND wallet GRAPH 'tx_graph'
    FILTER e.value_usd > 50000
  RETURN p;
}

RUN trace_whale(3) AS whale_paths;
```


## 7. Типы данных и литералы

| Тип | Пример | Описание |
| :-- | :-- | :-- |
| `address` | `0xAbC...123` | Проверяется checksum |
| `token` | `USDC`, `wSOL` | Определяется через таблицу `token` |
| `amount` | `1.5*ETH` | Литерал с единицами |
| `duration` | `5m`, `1h`, `1d` | Для интервалов (EVERY) |
| `graph` | `'tx_graph'` | Имя графа для графовых запросов |

## 8. Безопасность и лимиты

- **Sandbox**: каждый запрос исполняется в WASM-контейнере с CPU/газ-лимитом.
- **Политики**: декларативные лимиты (`policy { max_spend=100*USDC/24h }`).
- **Статический анализ**: оценка затрат газа до исполнения; при превышении квоты — отказ.
- **Подпись шаблонов**: immutable-ID и code-signing для защиту от tampering.


## 9. Интеграция в IDE

- Автокомплит по таблицам, токенам, переменным.
- Inline-preview первых 100 строк `SELECT` без on-chain транзакций.
- Dry-run исполнения `EXECUTE` с расчётом гипотетических комиссий.
- Lint-правила и предупреждения о безопасности.

С этой документацией вы можете сразу начать писать и тестировать **алхимические** скрипты для Philosopher’s Wallet — объединяя табличный, графовый запросы и автоматические действия в едином декларативном языке.

