# Proposal

## Why

Реализация диска `sockdrive3` живёт во внешнем каталоге и не входит в этот репозиторий. Сборке нужна точка, через которую такой каталог подключается, а странице — способ передать worker'у эмулятора свои `MessagePort`.

## What Changes

- CMake: `SOCKDRIVE3_DIR` (кэш-переменная или переменная окружения). Если задан, сборка `wdosbox-x` и `wdosbox-x-jspi` включает `${SOCKDRIVE3_DIR}/emulators/sockdrive3.cmake`. Путь к списку asyncify вынесен в переменную, которую фрагмент может заменить.
- DOSBox-X: под `#if defined(JSDOS_SOCKDRIVE3)` `imgmount N sockdrive3 <url>` вызывает одну функцию из заголовка `<sockdrive3.h>`, который даёт внешний каталог.
- `BackendOptions.ports`: именованные `MessagePort` страницы переносятся в worker эмулятора и доступны коду wasm-модуля как `Module.ports`.
- Без `SOCKDRIVE3_DIR` сборка и поведение не меняются.

## Capabilities

### New
- `sockdrive3-hook`: подключение внешней реализации диска `sockdrive3` к сборке и к `imgmount`.
- `backend-ports`: передача именованных `MessagePort` страницы в worker эмулятора.

### Modified

Нет.

## Out of scope

Сама реализация диска, её протокол и формат; тесты диска (они идут вместе с реализацией на сборке с `SOCKDRIVE3_DIR`); изменения `sockdrive` v2 и `persist()`. Код внешнего каталога линкуется в `wdosbox-x.wasm`, поэтому должен быть совместим с GPL-2.0 — это обязанность того, кто его подключает.
