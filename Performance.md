# Performance / Производительность

[English](#english) · [Русский](#русский)

## English

Performance claims are accepted only with a reproducible profile, raw results,
machine context, and an explicit validity check.

The repository currently defines three independent HTTP profiles:

- GET without a request body;
- fixed-length request body, 16 bytes;
- chunked request body carrying the same 16 bytes.

The canonical procedures live with the code:

- [Performance workflow](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/README.md)
- [Request definitions](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/requests.md)
- [Result schema](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/schema.md)
- [JFR profiling](https://github.com/kshakirov/MZLS-engine/blob/master/doc/profiling/README.md)

Latency from a JFR profiling run is diagnostic data and is not a performance
baseline. Chunked results are valid only after verifying that the proxy
preserves chunked framing.

### Preliminary MZLS and Jetty GET comparison — 2026-12-24

The Jetty 12.0.42 standalone baseline was measured on PIMS with JDK 21 and
Vegeta 12.13.0: 5-second warm-up, one 10-second GET run at 20,000 req/s, 10
workers, 10,000 connections, server CPUs `4,10`, and Vegeta CPUs `5,11`. Jetty
was reached directly on port 18081. One run had keep-alive enabled in Jetty and
Vegeta; the other had it disabled in both.

| Metric | Jetty keep-alive on | Jetty keep-alive off | MZLS stored run |
|---|---:|---:|---:|
| Vegeta throughput | 19,997.97 req/s | 18,344.17 req/s | 19,996.57 req/s |
| Success | 100% | 100% | 99.987% |
| HTTP 502 responses | 0 | 0 | 26 |
| Mean latency | 84.9 µs | 934.4 µs | 70.9 µs |
| p50 | 53.2 µs | 285.1 µs | 53.4 µs |
| p90 | 133.0 µs | 873.7 µs | 115.3 µs |
| p99 | 677.5 µs | 1,518.5 µs | 418.6 µs |

The MZLS reference is the latest successful stored run from 2026-11-05. It
targeted `127.0.0.1:18080` through Nginx; Jetty was measured directly. The dates
and request paths differ, and the MZLS run contains 26 HTTP 502 responses. The
Vegeta keep-alive field records client configuration and does not prove reuse
across the full MZLS path. These are one-shot observations, not a controlled
head-to-head result or an accepted baseline. The detailed record is in
`doc/performance/comparisons/2026-12-24-jetty-get.md`.

## Русский

Утверждение о производительности принимается только вместе с воспроизводимым
профилем, сырыми результатами, описанием машины и явной проверкой валидности.

В репозитории определены три независимых HTTP-профиля:

- GET без тела запроса;
- fixed-length с телом 16 байт;
- chunked с теми же 16 байтами данных.

Канонические процедуры хранятся рядом с кодом:

- [Запуск замеров](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/README.md)
- [Определения запросов](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/requests.md)
- [Схема результатов](https://github.com/kshakirov/MZLS-engine/blob/master/doc/performance/schema.md)
- [JFR-профилирование](https://github.com/kshakirov/MZLS-engine/blob/master/doc/profiling/README.md)

Latency из JFR-прогона служит диагностикой и не является performance baseline.
Результаты chunked валидны только после проверки, что прокси сохраняет chunked
framing.

### Предварительное сравнение GET MZLS и Jetty — 2026-12-24

Отдельный Jetty 12.0.42 замерен на PIMS с JDK 21 и Vegeta 12.13.0: прогрев 5
секунд, один GET-прогон 10 секунд при 20 000 req/s, 10 workers, 10 000
connections, сервер на CPU `4,10`, Vegeta на `5,11`. Jetty был доступен
напрямую на порту 18081. В одном прогоне keep-alive был включён и на Jetty, и
в Vegeta; в другом отключён с обеих сторон.

| Метрика | Jetty keep-alive вкл. | Jetty keep-alive выкл. | Сохранённый прогон MZLS |
|---|---:|---:|---:|
| Пропускная Vegeta | 19 997,97 req/s | 18 344,17 req/s | 19 996,57 req/s |
| Успешность | 100% | 100% | 99,987% |
| Ответы HTTP 502 | 0 | 0 | 26 |
| Средняя задержка | 84,9 мкс | 934,4 мкс | 70,9 мкс |
| p50 | 53,2 мкс | 285,1 мкс | 53,4 мкс |
| p90 | 133,0 мкс | 873,7 мкс | 115,3 мкс |
| p99 | 677,5 мкс | 1 518,5 мкс | 418,6 мкс |

Для MZLS взят последний успешный сохранённый прогон от 2026-11-05. Он
проходил через Nginx на `127.0.0.1:18080`; Jetty замерялся напрямую. Даты и
сетевые тракты отличаются, а в MZLS-прогоне есть 26 ответов HTTP 502. Поле
keep-alive в Vegeta фиксирует настройку клиента, но не доказывает повторное
использование соединений на всём тракте MZLS. Это однократные наблюдения, не
контролируемое прямое сравнение и не принятый baseline. Подробная запись:
`doc/performance/comparisons/2026-12-24-jetty-get.md`.
