# Tasks

## 1. Сборка

- [ ] 1.1 `targets/dosbox-x-sdl2.cmake`: `SOCKDRIVE3_DIR` из кэш-переменной или `$ENV{SOCKDRIVE3_DIR}`; переменная `WDOSBOXX_ASYNCIFY_WHITELIST` со значением `${TARGETS_DIR}/dosbox-x-asyncify.txt`, используемая в `-sASYNCIFY_WHITELIST`; `include("${SOCKDRIVE3_DIR}/emulators/sockdrive3.cmake")` после `add_executable(wdosbox-x-jspi …)` и до `target_link_options`, с `message(FATAL_ERROR …)`, если файла нет. Проверка: `yarn test:node:build` без `SOCKDRIVE3_DIR` проходит; конфигурация с `SOCKDRIVE3_DIR=/tmp/empty` падает с путём к фрагменту; с каталогом-пустышкой (фрагмент добавляет один `.cpp` и заменяет список) обе цели линкуются.

## 2. DOSBox-X

- [ ] 2.1 `native/dosbox-x/src/dos/dos_programs.cpp`: под `#if defined(JSDOS_SOCKDRIVE3)` — `#include <sockdrive3.h>`, ключевое слово `sockdrive3` рядом с `sockdrive`, вызов `sockdrive3_mount(url, error)`, печать `error` при пустом результате, сообщение о синтаксисе без адреса. Проверка: сборка без определения даёт тот же объектный код ветки `imgmount` (диф препроцессора пуст); с каталогом-пустышкой из 1.1, где `sockdrive3_mount` возвращает ошибку, `imgmount 2 sockdrive3 x` печатает её текст.

## 3. Порты

- [ ] 3.1 `src/emulators.ts`: `BackendOptions.ports?: { [name: string]: MessagePort }`; `src/protocol/protocol.ts` и `src/dos/dosbox/ts/worker.ts`: передача `ports` в `wc-run` со списком transfer (тип transfer расширен до `Transferable[]`); `src/dos/dosbox/cpp/worker-protocol.cpp`: `Module.ports = data.props.ports || {}` в обработчике `wc-run` до `_extractBundleToFs`. Проверка: `yarn run eslint src --ext ts,tsx --max-warnings 0` и `yarn run eslint test --ext ts,tsx --max-warnings 0`; `yarn test:node:build` и `yarn test:browser` проходят; на сборке с внешним каталогом обмен сообщениями через порт проверяется тестами этого каталога.
