![Пассажирские перевозки](docs/cover.svg)

# Пассажирские перевозки

Веб-прототип для планирования рейсов с пересадками, бронирования мест и просмотра табло отправлений.

[Исходный код](app.py) · [Скачать ZIP](https://github.com/nikita8334750/passenger-logistics/archive/refs/heads/main.zip) · [Каталог проектов](https://github.com/nikita8334750/project-lab)

[![CI](https://github.com/nikita8334750/passenger-logistics/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nikita8334750/passenger-logistics/actions/workflows/ci.yml) · [MIT](LICENSE) · [Релизы](https://github.com/nikita8334750/passenger-logistics/releases)

## Как это работает

```mermaid
flowchart LR
    A["Города"] --> B["поиск маршрута"] --> C["рейсы"] --> D["бронирование"]
```

После запуска откройте [табло](http://localhost:8080) и сравните маршруты. [Состояние сервера](http://localhost:8080/api/health) доступно в формате JSON.

![Панель маршрутов и загрузки рейсов](docs/preview.png)

## Локальная демонстрация

Из корня проекта запустите сервер Python 3.

```bash
python app.py
```

Откройте [localhost:8080](http://localhost:8080), выберите города отправления и прибытия, затем сравните прямые рейсы и варианты с пересадкой.

> По умолчанию сервер доступен только на этом компьютере. Запускайте демонстрацию в изолированной сети с тестовыми данными. Состояние сохраняется в локальном файле `data_store.json`.

## Карта проекта

| Компонент | Где посмотреть |
| --- | --- |
| Маршруты, места и бронирования | [logistics.py](logistics.py) |
| Веб-интерфейс и HTTP API | [app.py](app.py) |
| Состояние сервиса | `GET /api/health` |
| Описание API | `GET /api/docs` |
| Статистика перевозок | `GET /api/analytics` |

## Проверка

```bash
python -m unittest discover -v
```

В [legacy/route-platform](https://github.com/nikita8334750/passenger-logistics/tree/legacy/route-platform) сохранена параллельная история разработки. В этой версии файл `app.py` содержит синтаксическую ошибку, для запуска выберите `main`.
