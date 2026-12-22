# СкладОК — поиск по складу

Поиск товара на складе за пару секунд. Стеллаж и ячейка, живые остатки, брони и полная история перемещений. Демо-версия MVP: кладовщик-администратор, кладовщик и комплектовщик.

Учебный MVP по реальному заказу с FL.ru (заказчик анонимизирован, данные демонстрационные).

## Демо-доступы

| Роль | E-mail | Пароль |
|---|---|---|
| Кладовщик-администратор | admin@skladok.demo | demo1234 |
| Кладовщик | keeper@skladok.demo | demo1234 |
| Комплектовщик | picker@skladok.demo | demo1234 |

## Запуск

```
python server.py            # http://127.0.0.1:8000
PORT=8080 python server.py  # другой порт
```

Зависимости: только стандартная библиотека Python 3.9+ и SQLite. База создаётся автоматически в `data/app.db` и заполняется демо-данными из `config.json`.

## Структура

- `server.py` — HTTP-сервер (stdlib `ThreadingHTTPServer`), REST API, SQLite, проверка ролей и прав на сервере.
- `config.json` — бренд, роли и права, статусы, разделы и стартовые данные.
- `static/` — SPA без сборки: `index.html`, `styles.css`, `app.js`, `logo.svg`.
- `Procfile`, `railway.json`, `requirements.txt` — конфигурация деплоя на Railway.

## Роли

- **Кладовщик-администратор** — права: полный доступ
- **Кладовщик** — права: view.all, stock.move, comment, export
- **Комплектовщик** — права: view.all, stock.move, comment

## Скриншоты

![Первый запуск](screenshots/first_run.png)

![Финальная версия](screenshots/final.png)

## Тесты

```
python tests/api_smoke.py   # автономная проверка API: сервер, вход, права, экспорт
```

## Что проверено

- Вход под каждой ролью, разные наборы разделов и прав.
- Сценарные проверки по ТЗ и ограничения прав на API (см. тетрадь FGIp07).
- Адаптивная вёрстка (1440 px и 390 px).

## Где посмотреть

- Демо (Railway, хаб из пяти MVP): https://fgi07-hub-production.up.railway.app/sklad/
- Зеркало для локальной проверки (Back4App Containers, временная ссылка): https://fgi07trackershub-3mi4wy3b.back4.app/sklad/
- Исходный код: https://github.com/mekhsteam/fgi07-skladok
- Хаб целиком: https://github.com/mekhsteam/fgi07-trackers-hub

Примечание: домены `*.up.railway.app` в локальной сети автора блокируются провайдером (SNI),
поэтому публичная работоспособность Railway подтверждена внешними узлами check-host.net,
а временное зеркало Back4App открывается локально.
