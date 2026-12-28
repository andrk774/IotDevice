# Проверка изменений по APK-наблюдениям

printDiagnostics(Stream&) печатает состояние, возраст состояния, online, число ожидающих операций и ошибок конфигурации без секретных значений. Basic вызывает диагностику по явному символу ?. Для приёма обычного UART-журнала с Android используется общий дополнительный экран RouterBox companion на оригинальной usb-serial-for-android; Android-зависимости в ESP SDK не добавлялись.

## Проверено локально

- WSL make all: protocol, production SDK/PubSubClient, ESP32 and ESP8266 example compile/link, storage tests passed
- Diagnostic output excludes Wi-Fi/MQTT password fields in host test

## Границы проверки

- USB adapter/baud/board compatibility and physical device logs require hardware
- RouterBox companion changes are local; monitor is receive-only and does not send ?

Декомпилированный проприетарный код, графика и звук не копировались. Изменения пока находятся в локальной feature-ветке; публикация и установка не выполнялись.
