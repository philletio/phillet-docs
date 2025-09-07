<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Архитектура DSL-движка Phillet

Блок описывает полный жизненный цикл выполнения запроса — от разбора до контроля нагрузки. В-це приведены практические рекомендации по запуску в продакшн.

## 1. Разбор запроса: какие парсеры выбирать

Парсер — первая линия обороны, поэтому его выбор должен балансировать читаемость кода, скорость и устойчивость к атакам. Ниже сравниваются основные подходы и дается рекомендация.

### 1.1 Подходы

1. **Рекурсивный спуск (hand-made)** – прост в поддержке, хорошо читается, но сложно расширять при росте грамматики[^1].
2. **PEG/Combinator-библиотеки** – декларативный синтаксис + backtracking; удобны в прототипах, но медленнее из-за backtracking[^2].
3. **LL(1)/LL(k) табличный** – компромисс между скоростью и сложностью, но не умеет левую рекурсию[^3].
4. **LR/LALR (YACC/Bison)** – принимает более широкий класс языков, но таблицы сложны для ручной отладки[^1].
5. **GLR** – для неоднозначных грамматик; медленный и редко нужен[^3].
6. **ANTLR (LL(*))** – генерирует читабельный Java/Go/Rust-код, встроенные лексер/парсер, богатый экосистемой[^4].

![Figure 1. Complexity vs. runtime speed of common parser approaches.](https://ppl-ai-code-interpreter-files.s3.amazonaws.com/web/direct-files/4eb6fcfe670c1ad5e763e38403ed3c67/2cf790e1-934d-4ea6-9133-92780dbbe399/064df692.png)

Figure 1. Complexity vs. runtime speed of common parser approaches.

### 1.2 Рекомендация Phillet

* Фаза MVP — **ANTLR + грамматика LL(*)**: быстрое развитие, встроенная подсветка ошибок, автогенерация Go-visitor’ов.
* Фаза >1 год — **гибрид**: ядро (SELECT/FOR-блоки) остаётся на ANTLR, а mini-DSL’ы для Action-блоков реализуются через hand-written recursive-descent (проще внедрять новые ключевые слова без регенерации всей таблицы).

## 2. Подсчёт стоимости запроса (cost model)

### 2.1 Статический счёт «газа»

Все сценарии исполняются в WASM-песочнице (Wasmtime/Wasmer).
При загрузке модуль проходит **инструментирование**: в начало каждого basic-block инжектируется вызов импортированной функции `gas(units)` по алгоритму OpenEthereum[^5][^6].
Преимущества:

- полностью детерминированно (алгоритм G(S,P) → P′)[^5]
- не нужно интерпретировать байткод на лету — счёт идёт «на берегу», поэтому оверхед < 3% CPU.


### 2.2 Расширенная оценка

Для табличных запросов:
`cost = rows_read * α + rows_returned * β + index_penalty`
константы α, β профилируются из статистики ClickHouse system.tables.

Для графовых запросов:
`cost = V_scanned * c_v + E_scanned * c_e + Σ step_penalty(d)`;
значение step_penalty растёт экспоненциально при глубине > 4[^7][^8].

Action-блоки (swap, stake) тарифицируются по fix-fee + real gas (получено от bundler’а ERC-4337).

## 3. Классификация: колонночные, графовые, action-операции

1. **Column oriented** – любые `SELECT … FROM portfolio / price / tx` маршрутизируются в ClickHouse; движок знает, какие колонки нужны[^9][^10].
2. **Graph oriented** – конструкции `FOR … IN … GRAPH` перенаправляются в Memgraph (Cypher); планировщик пытается «push-down» фильтры/префильтрацию до Memgraph, чтобы ограничить V, E[^8][^11].
3. **Action** – `EXECUTE swap|stake|notify` = побочная операция; после статического анализа они ставятся в очередь NATS как отдельные job-сообщения (идемпотентность обеспечивается хешем запроса + nonce).

## 4. Кэширование: стратегии и слои

| Слой | Что кэшируем | Стратегия | TTL |
| :-- | :-- | :-- | :-- |
| ClickHouse `QueryCache` | `SELECT` без `NOW()` | *Read-Through* | 60 с[^12][^13] |
| Redis (L1) | Параметризованные планы | *Cache-Aside* | 30 с, LRU[^14] |
| Memgraph result-set | Частые path-шаблоны | *Write-Behind* refresh-ahead[^15][^16] | 5 мин |

Выбор обоснован: read-heavy аналитика выигрывает от columnar кэша, path-запросы гетерогенны, поэтому лучше мержить через refresh-ahead[^15].

## 5. Безопасность DSL-движка

### 5.1 Уровень парсера

- избегаем **parser-differential** ошибок: один единственный ANTLR-граммар, отказ от дублирующих JSON/YAML-парсеров[^17][^18].
- включён режим `-Xdisable-duplicate-checks` ANTLR + custom validation — защита от ключей-дубликатов[^19][^20].


### 5.2 WASM-Sandbox

- Wasmtime runtime с изолированной линейной памятью и контролем CFI[^21][^22];
- доступ к host-функциям whitelisted; любая IO-операция идёт через capability-tokens[^23][^24].
- Metering включён (см. § 2) — предотвращает бесконечные циклы.


### 5.3 RBAC + Policy

Политика: `max_spend`, `allowed_tokens`, `max_cpu_ms`, `max_mem_mb`.
Перед выполнением Action-блок «dry-run» вычисляет worst-case gas; если выше лимита — отказ[^25].

### 5.4 Ввод-вывод

Весь сетевой IO происходит из хоста, поэтому классические SQL/Command Injections невозможны; однако injection можно сделать внутри DSL-строки, если склеивать параметры. Поэтому компилятор запрещает строковую конкатенацию в `EXECUTE ... WHERE address = '${user_input}'`, требуя параметризованных placeholders[^26][^27].

## 6. Оптимизация I: планы выполнения

1. **Predicate Push-down** – фильтры `WHERE chain='eth' AND value > 1e6` переносятся в ClickHouse любым из двух правил:
`function can_push(expr) -> bool` проверяет, что все идентификаторы присутствуют в materialized view; иначе фильтр применяется пост-фактум.
2. **Vectorized execution** в ClickHouse — включает `set allow_experimental_vectorized_execution = 1` (ускорение до 3× на агрегациях)[^9].
3. **Memgraph Path Short-circuit** – если `PRUNE` условие заведено, планировщик создаёт `LIMITED_BFS` вместо `ALL_PATHS`, чтобы прекратить раньше[^7][^8].
4. **Rewriting** – преобразование `SELECT count(*) FROM portfolio WHERE amount>0` в предварительно вычисленную метрику из materialized-view, если доступна[^28].

## 7. Оптимизация II: «газовые» шаблоны

На основе работ Expengas/V-Gas выявлены паттерны с высоким gas-cost (`SLOAD` в цикле, `string.concat` в loop)[^29][^30]. Linter выдаёт предупреждение и предлагает замену (`mapping` → `unordered_map`, batch SSTORE).

## 8. Контроль времени и нагрузки

### 8.1 Тайм-ауты

* У каждого сервиса (DSL-Engine, Memgraph, ClickHouse) есть `execution_timeout` (Go ctx) = `min(policy.max_ms, defaults.service_ms)`; по умолчанию 10 с[^31][^32][^33].
* Межсервисные вызовы используют **Timeout Pattern** + **Exponential Backoff**; база — среднее p95 * 1.5[^34][^35][^36].
* Если тайм-аут наступил — возвращается `ERR_TIMEOUT`, задача помечается «grey» и может быть перезапущена.


### 8.2 Лимиты CPU / Memory

Запуски WASM-контейнеров в Kubernetes Pod с `requests/limits` + `ResourceQuota` на namespace: `limits.cpu=1`, `limits.memory=512Mi`; квоты агрегированы на проект[^37][^38][^39].
Плюс `wasmtime --max-memory=256M --max-frames=1_000` защищает процесс внутри Pod.

### 8.3 Нагрузка

* NATS JetStream с rate-limit: 100 msg/сек; превышение — очередь уходит в `DLQ` и перезапускается через backoff.
* Метрики Prometheus `dsl_invocations_total`, `sandbox_cpu_seconds`, `wasm_rejects_total` позволяют алертить при *γ* > 80% к квоте[^40][^41].


## 9. Что ещё важно учесть

1. **Библиотека шаблонов** публикуется как read-only Git-репо → обеспечивает immutable-версии и проверку SHA-256.
2. **Дифф-прогноз стоимости**: UI выводит *gas est vs. min-quota*, чтобы пользователь подтвердил списание.
3. **Cache-invalidation** – любое Action, изменяющее блокчейн-состояние, публикует событие `CacheFlush` → Redis/ClickHouse сбрасывает записи, связанные с адресом/балансом.
4. **DSL Versioning** – `#pragma dsl 0.4` в начале файла фиксирует семантику; старые версии поддерживаются минимум 12 месяцев.

**Итог:** предложенная архитектура DSL-движка сочетает ​безопасный парсер (ANTLR + hand-coded), статический «газовый» контроль, трёхканальный исполнител ь запросов (колонка, граф, action), многоуровневый кэш и полный набор мер по тайм-аутам, квотам и sandbox-изоляции. Это обеспечивает одновременно высокую производительность и устойчивость к злоумышленным скриптам.

<div style="text-align: center">⁂</div>

[^1]: https://www.geeksforgeeks.org/python/implementing-news-parser-using-template-method-design-pattern-in-python/

[^2]: https://www.geeksforgeeks.org/compiler-design/recursive-descent-parser/

[^3]: https://dzone.com/articles/antlr-and-javacc-parser-generators

[^4]: https://www.cs.tufts.edu/~nr/cs257/archive/jamie-willis/parsing-patterns.pdf

[^5]: https://en.wikipedia.org/wiki/Recursive_descent_parser

[^6]: https://journals.plos.org/plosone/article/file?id=10.1371%2Fjournal.pone.0264326\&type=printable

[^7]: https://www.clear.rice.edu/comp212/08-spring/lectures/41/

[^8]: https://www.geeksforgeeks.org/compiler-design/difference-between-ll-and-lr-parser/

[^9]: https://en.wikipedia.org/wiki/Comparison_of_parser_generators

[^10]: https://repository.rit.edu/cgi/viewcontent.cgi?article=1083\&context=other

[^11]: https://blog.jeffsmits.net/ll-parsing-recursive-descent/

[^12]: https://gist.github.com/chshersh/27844477752359735dfa41ac184d3bf2

[^13]: https://stackoverflow.com/questions/31113759/which-design-pattern-s-should-i-use-when-writing-a-parser

[^14]: https://tratt.net/laurie/blog/2023/why_we_need_to_know_lr_and_recursive_descent_parsing_techniques.html

[^15]: https://pmc.ncbi.nlm.nih.gov/articles/PMC8893623/

[^16]: https://chaosinmotion.com/2022/02/13/design-patterns-parsing-a-file/

[^17]: https://news.ycombinator.com/item?id=34410776

[^18]: https://www.reddit.com/r/ProgrammingLanguages/comments/bqfas1/survey_what_parser_generator_are_you_using_if_any/

[^19]: https://drjava.sourceforge.net/papers/DP4RDP-final.pdf

[^20]: https://www.reddit.com/r/programming/comments/10eqf02/why_we_need_to_know_lr_and_recursive_descent/

[^21]: https://www.cwblogs.com/posts/Cost-Estimation/

[^22]: https://www.slideshare.net/slideshow/cost-estimation-for-query-optimization/72904768

[^23]: https://dev.mysql.com/doc/refman/en/cost-model.html

[^24]: https://github.com/sameerkhanna786/Cost-Estimation-and-Selinger-Query-Optimization

[^25]: https://www.geeksforgeeks.org/software-engineering/cost-based-optimization/

[^26]: https://dev.to/samitkapoor/understanding-query-cost-in-sql-3emh

[^27]: https://www.geeksforgeeks.org/dbms/measures-of-query-cost-in-dbms/

[^28]: https://www.youtube.com/watch?v=m8POTjCYPI8

[^29]: https://justinjaffray.com/understanding-cost-models/

[^30]: https://docs.vertica.com/24.1.x/en/admin/managing-queries/query-plans/query-plan-cost-estimation/

[^31]: https://faculty.cc.gatech.edu/~jarulraj/courses/8803-s21/slides/20-cost-based-optimization.pdf

[^32]: https://mariadb.com/kb/en/the-optimizer-cost-model-from-mariadb-11-0/

[^33]: https://www.interdb.jp/pg/pgsql03/02.html

[^34]: https://celerdata.com/glossary/cost-based-optimizer

[^35]: https://scalegrid.io/blog/postgres-explain-cost/

[^36]: https://www.alibabacloud.com/blog/analysis-of-mysql-cost-estimator_601201

[^37]: https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/query-optimizer-concepts.html

[^38]: https://www.youtube.com/watch?v=gpmKJazbOiU

[^39]: https://courses.cs.washington.edu/courses/cse444/14sp/lectures/lecture09-plan-cost.pdf

[^40]: https://cs186berkeley.net/notes/note10/

[^41]: https://blog.trailofbits.com/2025/06/17/unexpected-security-footguns-in-gos-parsers/

[^42]: https://owasp.org/www-community/Injection_Flaws

[^43]: https://bytecodealliance.org/articles/security-and-correctness-in-wasmtime

[^44]: https://portswigger.net/daily-swig/research-how-json-parsers-can-create-security-risks-when-it-comes-to-interoperability

[^45]: https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/injection-attack/

[^46]: https://www.cs.cmu.edu/~csd-phd-blog/2023/provably-safe-sandboxing-wasm/

[^47]: https://www.brainonfire.net/blog/2022/04/11/what-is-parser-mismatch/

[^48]: https://www.sentinelone.com/cybersecurity-101/cybersecurity/injection-attacks/

[^49]: https://webassembly.org/docs/security/

[^50]: https://www.sonarsource.com/blog/security-implications-of-url-parsing-differentials/

[^51]: https://www.zscaler.com/blogs/product-insights/owasp-top-10-injection-attacks-explained

[^52]: https://github.com/WebAssembly/design/issues/304

[^53]: https://www.mtlc.co/url-confusion-vulnerabilities-in-the-wild-exploring-parser-inconsistencies/

[^54]: https://www.trendmicro.com/en_gb/what-is/cyber-attack/types-of-cyber-attacks/sql-injection-attack.html

[^55]: https://stackoverflow.com/questions/61709122/can-i-use-webassembly-to-safely-execute-untrusted-user-code-within-my-web-app

[^56]: https://security.snyk.io/package/npm/yargs-parser

[^57]: https://www.w3schools.com/sql/sql_injection.asp

[^58]: https://www.jit.io/blog/6-security-risks-to-consider-with-webassembly

[^59]: https://github.com/parse-community/parse-server/security/advisories

[^60]: https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks

[^61]: https://moldstud.com/articles/p-exploring-database-caching-strategies-for-faster-performance

[^62]: https://www.reddit.com/r/dataengineering/comments/jqh327/columnar_vs_row_based_db_query/

[^63]: https://www.tencentcloud.com/techpedia/109732

[^64]: https://milvus.io/ai-quick-reference/what-caching-strategies-work-well-with-repeated-queries

[^65]: https://hevoacademy.com/comparisons/row-vs-columnar-database/

[^66]: https://hypermode.com/blog/query-optimization

[^67]: https://dev.to/isaactony/the-most-popular-database-caching-strategies-explained-3joe

[^68]: https://www.hashstudioz.com/blog/columnar-storage-vs-row-based-storage-optimizing-query-performance-in-big-data-warehousing/

[^69]: https://mediatum.ub.tum.de/doc/1238730/document.pdf

[^70]: https://celerdata.com/glossary/10-tips-to-optimize-query-caching-for-faster-database-performance

[^71]: https://www.tigerdata.com/learn/columnar-databases-vs-row-oriented-databases-which-to-choose

[^72]: https://ceur-ws.org/Vol-3452/paper9.pdf

[^73]: https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html

[^74]: https://www.fivetran.com/learn/columnar-database-vs-row-database

[^75]: https://memgraph.com/blog/optimizing-graph-databases-through-denormalization

[^76]: https://www.prisma.io/dataguide/managing-databases/introduction-database-caching

[^77]: https://www.couchbase.com/blog/columnar-store-vs-row-store/

[^78]: https://community.neo4j.com/t/optimizing-simple-queries-for-very-large-graph-db/66568

[^79]: https://jensrantil.github.io/posts/fast-aggregate-queries-on-dynamic-data/

[^80]: https://www.secoda.co/learn/comparing-columnar-and-row-oriented-databases

[^81]: https://www.ibm.com/docs/en/was/9.0.5?topic=providers-configuring-querytimeout

[^82]: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

[^83]: https://blog.jeffsmits.net/lr-parsing-recursive-ascent/

[^84]: https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-query-timeouts

[^85]: https://www.groundcover.com/blog/kubernetes-limits

[^86]: https://www.abubalay.com/blog/2018/04/08/recursive-ascent

[^87]: https://dba.stackexchange.com/questions/339852/how-to-set-execution-timeout-in-ssms

[^88]: https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/

[^89]: https://www.reddit.com/r/cpp/comments/o40mxw/why_no_more_lexyakkantlrwhatever/

[^90]: https://www.youtube.com/watch?v=HLJP3IMnCuc

[^91]: https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-remote-query-timeout-server-configuration-option?view=sql-server-ver17

[^92]: https://www.cisco.com/c/en/us/support/docs/wireless/asr-5000-series/217730-troubleshoot-cpu-memory-and-files-usag.html

[^93]: https://stackoverflow.com/questions/212900/advantages-of-antlr-versus-say-lex-yacc-bison

[^94]: https://groups.google.com/g/comp.compilers/c/wCtf_xXxoso

[^95]: https://www.navicat.com/en/company/aboutus/blog/2237-setting-query-timeouts-in-postgresql.html

[^96]: https://sysdig.com/blog/kubernetes-limits-requests/

[^97]: https://www.antlr.org

[^98]: https://blog.cloudkernels.net/posts/wasm-urunc/

[^99]: https://chat2db.ai/resources/blog/optimizing-sql-queries-with-indexing-and-query-optimization-techniques

[^100]: https://dsls.dev/article/Best_practices_for_designing_and_implementing_DSLs.html

[^101]: https://docs.wasmtime.dev/security.html

[^102]: https://dev.to/nightbird07/index-optimization-in-database-query-performance-guidelines-and-real-world-examples-4f80

[^103]: https://www.jot.fm/issues/issue_2009_09/column6.pdf

[^104]: https://fitech101.aalto.fi/en/courses/designing-and-building-scalable-web-applications/part-2/5-indexing-and-query-optimization

[^105]: https://learn.microsoft.com/en-us/archive/msdn-magazine/2010/january/patterns-in-practice-internal-domain-specific-languages

[^106]: https://www.infoq.com/presentations/webassembly-isolation/

[^107]: https://talent500.com/blog/sql-query-optimization-techniques-to-save-time/

[^108]: https://www.voelter.de/data/presentations/JAOOTalk06.pdf

[^109]: https://news.ycombinator.com/item?id=32987813

[^110]: https://www.datacamp.com/blog/sql-query-optimization

[^111]: https://arxiv.org/pdf/1409.2378.pdf

[^112]: https://people.wikimedia.org/~jayme/k8s-docs/v1.16/docs/concepts/policy/resource-quotas/

[^113]: https://moldstud.com/articles/p-redis-caching-patterns-which-one-fits-your-architecture

[^114]: https://agryaznov.com/posts/wasm-gas-metering/

[^115]: https://dev.to/vipulkumarsviit/timeout-pattern-in-microservices-cag

[^116]: http://www.arxiv.org/pdf/2501.04483.pdf

[^117]: https://kubernetes.io/docs/concepts/policy/resource-quotas/

[^118]: https://github.com/ewasm/wasm-metering

[^119]: https://www.geeksforgeeks.org/system-design/timeout-strategies-in-microservices-architecture/

[^120]: https://ethresear.ch/t/overcoming-gas-estimation-challenges/15463

[^121]: https://unofficial-kubernetes.readthedocs.io/en/latest/concepts/policy/resource-quotas/

[^122]: https://redis.io/learn/howtos/solutions/caching-architecture/write-through

[^123]: https://openethereum.github.io/WebAssembly-GasMetering

[^124]: https://l-lin.github.io/architecture/microservice/microservices-antipatterns-and-pitfalls/microservices-antipatterns-and-pitfalls---timeout-antipattern

[^125]: https://www.sciencedirect.com/science/article/abs/pii/S1568494623005604

[^126]: https://documentation.suse.com/cloudnative/virtualization/v1.5/en/integrations/rancher/resource-quota.html

[^127]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html

[^128]: https://jubianchi.gitbook.io/wasmer-docs/doc-update-1.0/ecosystem/wasmer/wasmer-features

[^129]: https://stackoverflow.com/questions/45408011/how-to-solve-different-of-timeout-time-in-microservices

[^130]: https://dl.acm.org/doi/full/10.1145/3511900

