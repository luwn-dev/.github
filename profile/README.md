<div align="center">

# luwn.dev

**Niron — native languages, compact tools, reproducible foundations**

**Official Niron-Lang website / Официальный сайт:** [English](https://luwn-dev.github.io/Niron-Lang/) · [Русский](https://luwn-dev.github.io/Niron-Lang/ru/)

[Ecosystem roadmap / Дорожная карта](https://github.com/luwn-dev/.github/blob/main/ROADMAP.md)

</div>

## The Niron ecosystem

Nine independent projects with a shared goal: readable software, explicit contracts and auditable native toolchains.

| Project | Purpose |
|---|---|
| [Niron-Lang](https://github.com/luwn-dev/Niron-Lang) | General-purpose native language; Rust/Cranelift, readable syntax. |
| [Niron-SDO](https://github.com/luwn-dev/Niron-SDO) | Independent research language for causal ownership and bounded resources. |
| [Niron-NiCE](https://github.com/luwn-dev/Niron-NiCE) | Compact structured-data encoding and measured codecs. |
| [Niron-Genesis](https://github.com/luwn-dev/Niron-Genesis) | Minimal native seeds, assembler and binary tooling. |
| [Niron-CC](https://github.com/luwn-dev/Niron-CC) | Compact C compiler under development. |
| [Niron-Puppy](https://github.com/luwn-dev/Niron-Puppy) | Independent C toolchain bootstrap research toward GCC. |
| [Niron-Bootstrap](https://github.com/luwn-dev/Niron-Bootstrap) | Offline reproducibility from native seeds. |
| [Niron-Spark](https://github.com/luwn-dev/Niron-Spark) | Planned bare-metal bootstrap environment. |
| [Niron-Pounce](https://github.com/luwn-dev/Niron-Pounce) | Self-hosted GitHub MCP proxy. |

## Two languages, complementary goals

**Niron-Lang** is the active general-purpose language. Its current compiler uses Rust and Cranelift; the 0.2.4 development line introduces enums, exhaustive matching and command shortcuts. **Niron-SDO** remains an independent research language for stricter resource and causality guarantees. Its restrictions are not mandatory in Niron-Lang.

We prioritize reuse of suitable ecosystem components: NiCE codecs, SDO analysis and tests, Genesis native tooling, CC interoperability, and eventually Puppy/Bootstrap/Spark build foundations. These are integration goals, not claims of existing dependencies. Pounce remains an external developer tool.

## Экосистема Niron

| Проект | Назначение |
|---|---|
| [Niron-Lang](https://github.com/luwn-dev/Niron-Lang) | Нативный язык общего назначения на Rust/Cranelift. |
| [Niron-SDO](https://github.com/luwn-dev/Niron-SDO) | Самостоятельный исследовательский язык с причинным владением и ограниченными ресурсами. |
| [Niron-NiCE](https://github.com/luwn-dev/Niron-NiCE) | Компактное кодирование структурированных данных. |
| [Niron-Genesis](https://github.com/luwn-dev/Niron-Genesis) | Минимальные seed, ассемблер и бинарные инструменты. |
| [Niron-CC](https://github.com/luwn-dev/Niron-CC) | Компактный C-компилятор в разработке. |
| [Niron-Puppy](https://github.com/luwn-dev/Niron-Puppy) | Исследование независимой цепочки сборки C до GCC. |
| [Niron-Bootstrap](https://github.com/luwn-dev/Niron-Bootstrap) | Автономная воспроизводимая сборка из нативных seed. |
| [Niron-Spark](https://github.com/luwn-dev/Niron-Spark) | Будущая bare-metal среда bootstrap. |
| [Niron-Pounce](https://github.com/luwn-dev/Niron-Pounce) | Самостоятельный прокси GitHub MCP. |

Niron-Lang активно развивается как язык общего назначения; SDO — отдельный язык с более строгой семантикой. Переиспользование компонентов выполняется после проверки совместимости, лицензий и тестов. Экспериментальные возможности не выдаются за готовые гарантии.

[Общая дорожная карта](https://github.com/luwn-dev/.github/blob/main/ROADMAP.md) · [Сайт языка](https://luwn-dev.github.io/Niron-Lang/ru/)
