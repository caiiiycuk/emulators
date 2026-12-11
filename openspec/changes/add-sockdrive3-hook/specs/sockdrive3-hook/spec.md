# Spec Delta

## Purpose

Точка подключения внешней реализации диска `sockdrive3`: опция сборки, которая включает внешний фрагмент CMake, и ветка `imgmount`, которая передаёт ему монтирование.

## ADDED Requirements

### Requirement: Подключение внешнего каталога
Сборка SHALL принимать `SOCKDRIVE3_DIR` как кэш-переменную CMake или переменную окружения. Если он задан, сборка SHALL включать `${SOCKDRIVE3_DIR}/emulators/sockdrive3.cmake` после объявления целей `libdosbox-x-jsdos`, `wdosbox-x`, `wdosbox-x-jspi` и до задания их параметров линковки, а путь к списку asyncify SHALL брать из переменной `WDOSBOXX_ASYNCIFY_WHITELIST`, которую фрагмент может заменить. Если файла фрагмента нет, конфигурация SHALL завершаться ошибкой. Без `SOCKDRIVE3_DIR` состав исходников, определения и параметры линковки SHALL оставаться прежними.

#### Scenario: Без внешнего каталога
- **WHEN** `yarn test:node:build` запущен без `SOCKDRIVE3_DIR`
- **THEN** сборка и тесты проходят как до изменения

#### Scenario: С внешним каталогом
- **WHEN** сборка сконфигурирована с `SOCKDRIVE3_DIR`, фрагмент добавил исходники и заменил `WDOSBOXX_ASYNCIFY_WHITELIST`
- **THEN** `wdosbox-x` линкуется со списком asyncify из заменённого пути, а `wdosbox-x-jspi` — с добавленными исходниками

#### Scenario: Неверный путь
- **WHEN** `SOCKDRIVE3_DIR` указывает на каталог без `emulators/sockdrive3.cmake`
- **THEN** конфигурация завершается ошибкой с этим путём

### Requirement: Ветка imgmount
Если при сборке определён `JSDOS_SOCKDRIVE3`, `imgmount N sockdrive3 <url>` SHALL вызывать `sockdrive3_mount(url, error)` из заголовка `<sockdrive3.h>` и монтировать возвращённый диск так же, как любой другой образ; при пустом результате команда SHALL печатать `error` и не монтировать диск. Без `JSDOS_SOCKDRIVE3` разбор `imgmount` SHALL оставаться прежним. Поведение `imgmount N sockdrive <url>` SHALL NOT меняться в обеих сборках.

#### Scenario: Диск от внешней реализации
- **WHEN** сборка с `JSDOS_SOCKDRIVE3` выполняет `imgmount 2 sockdrive3 <url>`, и `sockdrive3_mount` вернула диск
- **THEN** диск подключён к BIOS и IDE как жёсткий диск 2

#### Scenario: Отказ внешней реализации
- **WHEN** `sockdrive3_mount` вернула пустой результат и текст ошибки
- **THEN** текст ошибки напечатан в консоль DOS, диск не смонтирован, эмулятор работает дальше

#### Scenario: Нет url
- **WHEN** выполняется `imgmount 2 sockdrive3` без адреса
- **THEN** команда печатает правильный синтаксис и ничего не монтирует
