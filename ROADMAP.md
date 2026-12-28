# Niron — дорожная карта

Единая карта развития и зависимостей экосистемы Niron. Технические контракты находятся в отдельных репозиториях. Все статусы требуют проверки по main и CI. Не заявлять экспериментальные реализации как завершённые возможности.

Актуальная структура: девять публичных продуктов Niron. Служебные репозитории не считаются продуктами. Исторические отчёты ниже сохранены как история, а не текущий статус.

## Ответственность

- **[Genesis](https://github.com/luwn-dev/Niron-Genesis)**: минимальный seed, NAS, NiCE, NiCE-Fusion, модульная компоновка и релокации.
- **[SDO](https://github.com/luwn-dev/Niron-SDO)**: единый интегрированный 1D–8D → 0D прототип; причинное владение, bounded memory, SEC, проверяемый IR, Crystal.
- **[Bootstrap](https://github.com/luwn-dev/Niron-Bootstrap)**: воспроизводимая автономная цепочка, закреплённые версии, проверка самокомпиляции.
- **[NiCE](https://github.com/luwn-dev/Niron-NiCE)**: независимое ограниченное кодирование и измеряемые профили; потенциальный транспорт/trace для SDO, не обязательная зависимость.
- **[Niron-Lang](https://github.com/luwn-dev/Niron-Lang)**: активный язык общего назначения на Rust/Cranelift, линия 0.2.4; SDO — самостоятельный язык.
- **[Puppy](https://github.com/luwn-dev/Niron-Puppy)**: независимая цепочка C → GCC.
- **[CC](https://github.com/luwn-dev/Niron-CC)**: самостоятельный компактный C-компилятор.
- **[Spark](https://github.com/luwn-dev/Niron-Spark)**: планируемая bare-metal bootstrap-среда.
- **[Pounce](https://github.com/luwn-dev/Niron-Pounce)**: самостоятельный прокси GitHub MCP.

## I. Genesis

- [ ] G01. Версионировать бинарные контракты, ошибки, endian, инварианты.
- [ ] G02. Устранить оставшиеся текстовые границы NAS2/NAS3 в масштабируемом профиле, сохраняя Unified и выходы. **Частично выполнено:** U1 — отдельный потоковый интерфейс типизированных инструкций, без текстовых промежуточных стадий.
- [ ] G03. Producer модулей: имена, глобальные индексы, интеграция Crystal. **Частично выполнено:** P0–P2, нативный B0/E0 и офлайн-драйвер в main; canonical NAS0/HEX и CI зелёные. E0 поддерживает ограниченное D1-подмножество; общий emitter Core IR, cross-section relocations и PE ещё не реализованы.
- [ ] G04. Устранить глобальные лимиты NAS 64 КиБ/256 символов через локальные блоки и потоковые проходы. U1 не имеет фиксированного лимита 64 КиБ, но текстовые режимы U0 сохраняют ограничения.
- [ ] G05. Секции, символы, ELF/COFF object tooling, импорты/экспорты, статические библиотеки.
- [ ] G06. Необходимые ISA/ABI x86-64 и AArch64, расширение по потребностям семантического ядра.
- [ ] G07. NiCE-Adaptive: размер, стоимость декодирования, память и проходы. Сохранить Dense16, NiCE-8/13/E/P/M8/B5/64/B5/62, Fusion, Adaptive и отдельные сравнения.
- [ ] G08. Source maps, далее DWARF/CodeView.
- [ ] G09. Linux/Windows x64/ARM64; различать host/target и эмуляцию/native. G0 и U1: native Linux x64/ARM64, Windows x64; U0: native Linux/Windows x64. P/L, Crystal и Bootstrap требуют дальнейшего переноса.
- [ ] G10. Аудит, CI, воспроизводимость, стресс-тесты и сопоставимые сравнения.

Приоритет сейчас: G03 (P0 → индексированное разрешение имён → Crystal emitter), затем G02/G04. G01 выполняется одновременно с согласованием контрактов. Minimal остаётся маленьким независимо от масштабируемого профиля. Не откладывать SDO ради полного покрытия ISA или рекордов размера.

## II. SDO

- [ ] S01. Контракты IR и общий тестовый frontend.
- [ ] S02. Импорт закреплённой ревизии Genesis, интеграция L1/L0 и Crystal. **Частично выполнено:** P0–P2/L1/L0 и B0/E0 работают с D1 и потоковым ELF; общий Core lowering и PE остаются.
- [ ] S03. 1D Matter, 2D Metric, 3D Topos: типизированные домены, packed storage, spatial IR.
- [ ] S04. 4D Causality: частичный порядок без глобальных тиков; split/merge, CFG, bounded windows/carry, completion.
- [ ] S05. Совместное планирование причинности и конечной памяти; учёт физического перекрытия packed bytes.
- [ ] S06. SEC R1/R2; R3 только гипотезы без rewrite. R0 сохранить.
- [ ] S07. 5D Variation: предикация, AD, обратимость, бюджет.
- [ ] S08. 6D Law: сквозные доказательства и типосостояния; неизвестное отклоняется.
- [ ] S09. 7D Resonance: ограниченный транспорт, устройства, completion, очереди, CRDT.
- [ ] S10. 8D Goal: проверяемый выбор варианта под бюджет; недоверенный синтезатор.
- [ ] S11. 0D Crystal: проверенный lowering, erasure, машинные форматы и ABI.
- [ ] S12. Полный frontend, lexer/parser, диагностика.
- [ ] S13. Сквозная программа через 1D–8D → 0D, а не девять несвязанных демо.
- [ ] S14. Негативные, дифференциальные, память/стек, ABI, native execution, reproducibility.
- [ ] S15. Подготовка к самохостингу.

Неприкосновенные требования: No-Heap, No-Raw-Pointers в безопасном IR, типизированные индексы, Linear Consumption, Path-Sensitive Typestate, bounded streams, доказуемые границы, стирание proof metadata, отсутствие обязательных глобальных тиков. Сохранять runtime-состояние, требуемое семантикой. Источник истины: Niron-SDO/ARCHITECTURE.md и AGENTS.md.

## IIa. Целевой bounded-профиль Niron

**Memory is a type. Timeouts are causal. Leaks don't compile.**

[Рабочая спецификация](https://github.com/luwn-dev/Niron-SDO/blob/main/docs/NIRON_DEVELOPMENT_BASELINE.ru.md) · [Критерии приёмки](https://github.com/luwn-dev/Niron-SDO/blob/main/docs/DEVELOPMENT_ROADMAP.md).

- Ограниченная конкурентность, вывод конечных бюджетов, проверяемые свидетельства и независимая верификация.
- Причинный replay, линейные протоколы, горячая передача ресурсов, помощь разработчикам и ИИ, документация. Внутренние имена сохранены в словаре дорожной карты SDO.
- Сначала паритет нативных стадий, интеграция source seed/typed IR и воспроизводимый самохостинг; затем демонстрация доказуемых гарантий и полный инструментарий.
- S0 и экспериментальные fused-профили интегрированы в SDO main; справочник грамматики (PURR v0.1) — данные и тесты. Остальные перечисленные подсистемы — не готовые гарантии. Никаких обещаний физического WCET/OOM всей системы/отсутствия deadlock без отдельного доказательства.

## III. Bootstrap

B0 seed → B1 NAS → B2 native linker → B3 minimal compiler → B4 SDO compiler → B5 self-hosting → B6 reproducible distribution. Проверки промежуточных версий начинаются уже в Genesis/SDO, а не после завершения всех проектов.

- [ ] Воспроизводимые сборки из чистого архива без сети; pinned commits, SHA-256, атомарная публикация.
- [ ] Доверенная граница: ОС, seed, shell/системные утилиты явно указаны; Python/C/Rust/LLVM допустимы только как независимые тестовые оракулы для основной собственной цепочки после seed.
- [ ] M2-Planet — дополнительный совместимый путь и сравнение, не обязательная зависимость собственной цепочки.
- [ ] Самокомпиляция, сравнение результатов независимых сборок, native Linux/Windows.

## IV. Niron-Lang (активная разработка)

- [ ] Развивать Rust/Cranelift, сохранять читаемость и пригодность для общего назначения.
- [ ] Развивать типы, модули, стандартную библиотеку, ABI, пакеты и инструменты.
- [ ] Проверить интеграцию NiCE для структурированных данных и тестов/анализа SDO; строгие ограничения только опционально.
- [ ] Проверить Genesis для низкоуровневых инструментов и CC для C ABI; не заменять Cranelift без отдельного решения.
- [ ] При каждом релизе обновлять существующий двуязычный сайт, сохраняя дизайн и раздел всех продуктов Niron.

## V. Puppy и CC

- [ ] Минимальный Puppy Core → компактный CC с корректным ABI → GCC (4.7.4 — кандидат) → современные компиляторы.
- [ ] Устранить зависимости от инструментов хоста и сети после явно определённой доверенной границы.
- [ ] Проверять платформы, ABI, самокомпиляцию и воспроизводимость в CI; не обещать прямой переход между версиями GCC без проверки.

## VI. Spark и Pounce

- [ ] Spark: разработать минимальную bare-metal среду, затем подключить закреплённой ревизией к Bootstrap.
- [ ] Pounce: развивать совместимость и тесты GitHub MCP отдельно от компиляторов.

## Правила релизов

RU/EN документация, CI, отрицательные тесты, воспроизводимость, независимые оракулы, CHANGELOG, разделение theoretical/implemented. Исторические реализации, исходники и отчёты сохранять в archive/ вместе с контрольными суммами и происхождением; исключать из бинарных релизов. Не удалять старые стадии до доказанного паритета. Не менять production-зависимости без аудита. Каждую интеграцию привязывать к проверенному upstream commit.

## Прогресс G03 (30 ноября 2026)

- Genesis P0: [PR #3](https://github.com/luwn-dev/Niron-Genesis/pull/3), main `6d5b0388b6781dcca756fa8042b961cf3f7f172b`, [CI](https://github.com/luwn-dev/Niron-Genesis/actions/runs/46407787017) success.
- Genesis P1: [PR #4](https://github.com/luwn-dev/Niron-Genesis/pull/4), main `f747e8566c977e62fc9e06fb3637f788c7335bca`, [CI](https://github.com/luwn-dev/Niron-Genesis/actions/runs/46408770068) success. Проверенный переданный sorted-ID index, не native index builder.
- SDO: [PR #1](https://github.com/luwn-dev/Niron-SDO/pull/1), main `1678ab9c52038bf47dab7ab82b6d23ce34d31228`, [CI](https://github.com/luwn-dev/Niron-SDO/actions/runs/46409415012) success, включая настоящий x64 и ARM64 запуск. Pinned P0/L1/L0 + D1 + streaming ELF fixture; Python только fixture builder/oracle. Полный production emitter/binder ещё не реализован.
- Genesis P2: [PR #5](https://github.com/luwn-dev/Niron-Genesis/pull/5), main `4ad77572d8886bf023119edeefc92a513e475223`, [CI](https://github.com/luwn-dev/Niron-Genesis/actions/runs/46411929279) success. Нативный disk heapsort, фиксированная рабочая память, 10 000 символов/релокаций.
- SDO B0/E0: [PR #2](https://github.com/luwn-dev/Niron-SDO/pull/2), main `6304e7dbe319ae5abf6dd632a1b82aad2e31ca46`, [CI](https://github.com/luwn-dev/Niron-SDO/actions/runs/46417930064) success. Нативный D1 → E0 → P2/P1/L1/L0 → B0 → G1d.6b, два Linux target, транзакционная публикация, секции RO/RW/BSS, Python только как тестовый оракул.
- Bootstrap P0–P2: [PR #2](https://github.com/luwn-dev/Niron-Bootstrap/pull/2), main `d7ea3c790be372900ab33caeb8cf035ddcc61339`, [CI](https://github.com/luwn-dev/Niron-Bootstrap/actions/runs/46418601079) success. Полный снимок Genesis (166 файлов, одинаковый Git tree), двойная офлайн-сборка из архива, одинаковый машинный результат старого и нового пути, отрицательные тесты публикации.
- Следом: масштабируемый бинарный NAS2/NAS3 (G02/G04), общий модульный emitter проверенного Core IR, импорт Crystal в Bootstrap; развивать семантическое ядро без ожидания полного покрытия ISA.

## Binary releases — v0.1.0-alpha.1

Genesis, SDO and Bootstrap are distributed under Apache-2.0. Release packages are allowlisted, reproduced twice, and verified against SHA-256 manifests and signed Sigstore build provenance before publication.

- [Genesis](https://github.com/luwn-dev/Niron-Genesis/releases/tag/v0.1.0-alpha.1) — [CI](https://github.com/luwn-dev/Niron-Genesis/actions/runs/46424580320), [provenance](https://github.com/luwn-dev/Niron-Genesis/attestations/74070387).
- [SDO](https://github.com/luwn-dev/Niron-SDO/releases/tag/v0.1.0-alpha.1) — [CI](https://github.com/luwn-dev/Niron-SDO/actions/runs/46424543524), [provenance](https://github.com/luwn-dev/Niron-SDO/attestations/74070254).
- [Bootstrap](https://github.com/luwn-dev/Niron-Bootstrap/releases/tag/v0.1.0-alpha.1) — [CI](https://github.com/luwn-dev/Niron-Bootstrap/actions/runs/46424233065), [provenance](https://github.com/luwn-dev/Niron-Bootstrap/attestations/74069105).

These are experimental native tool releases, not a complete self-hosting language compiler. Next milestone: typed NAS fusion and scaling.

## Typed NAS and host portability

- [Genesis PR #8](https://github.com/luwn-dev/Niron-Genesis/pull/8), main `f39de0d5f89e4eeaeefea86e067bf6a7aa603a51`: Windows U0, восстановленные исторические источники и Fast 344 B, независимые архивные проверки.
- [Genesis PR #9](https://github.com/luwn-dev/Niron-Genesis/pull/9), main `aeaaa6dcc5ffd77347483c2fd1c9ee16b1f27117`, [CI](https://github.com/luwn-dev/Niron-Genesis/actions/runs/46428931378) success: U1, 861/892/5120 B, native Linux x64/ARM64 и Windows x64; проверены одинаковые кодировки и поток 1 MiB. Канонический HEX и независимый .S аудит; символический NAS0 U1 и общий текстовый frontend пока отсутствуют.
- [SDO PR #5](https://github.com/luwn-dev/Niron-SDO/pull/5): исторические отчёты восстановлены в archive/docs.
- Далее: перенос P/L на Windows x64 и Linux ARM64, связывание U1 с проверенным Core IR, нативный PE binder и Bootstrap на нескольких хостах. Windows ARM64 — отдельная цель.
