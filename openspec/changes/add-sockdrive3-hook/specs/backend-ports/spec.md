# Spec Delta

## Purpose

Передача именованных `MessagePort` страницы в worker эмулятора, чтобы код wasm-модуля мог обмениваться сообщениями с другими worker'ами страницы напрямую.

## ADDED Requirements

### Requirement: Порты страницы в worker'е эмулятора
`BackendOptions.ports` SHALL принимать объект «имя → `MessagePort`». При запуске эмулятор SHALL переносить эти порты (transfer) в worker и делать их доступными коду wasm-модуля как `Module.ports` под теми же именами до выполнения `autoexec`. Эмулятор SHALL NOT читать сообщения этих портов и SHALL NOT придавать значение их именам. Без `ports` `Module.ports` SHALL быть пустым объектом. В режиме без worker'а (Node, direct) порты SHALL попадать в `Module.ports` без переноса.

#### Scenario: Порт доходит до worker'а
- **WHEN** страница создала `MessageChannel` и запустила эмулятор с `ports: {name: port1}`
- **THEN** сообщение, отправленное в `port2`, получает обработчик, поставленный кодом модуля на `Module.ports.name`; главный поток его не видит

#### Scenario: Порты не заданы
- **WHEN** эмулятор запущен без `ports`
- **THEN** `Module.ports` — пустой объект, запуск не отличается от прежнего
