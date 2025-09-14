# Дипломный проект. Задание 3 — Веб-приложение

Набор автотестов для тестирования веб-приложения **Stellar Burgers**.  
Используются `pytest`, `selenium`, `requests` и отчётность через `allure`.

## Структура проекта

```

.
├── locators/                 # локаторы для каждой страницы
│   ├── account\_locators.py
│   ├── login\_locators.py
│   ├── main\_locators.py
│   ├── order\_feed\_locators.py
│   └── password\_recovery\_locators.py
├── pages/                    # Page Object'ы для всех страниц
│   ├── base\_page.py
│   ├── account\_page.py
│   ├── login\_page.py
│   ├── main\_page.py
│   ├── order\_feed\_page.py
│   └── password\_recovery\_page.py
├── tests/                    # автотесты по функциональным блокам
│   ├── test\_account.py
│   ├── test\_main\_functionality.py
│   ├── test\_order\_feed.py
│   └── test\_password\_recovery.py
├── conftest.py               # фикстуры pytest (браузеры, пользователи)
├── data.py                   # тестовые данные и константы
├── helpers.py                # генерация пользователей и вспомогательные функции
├── pytest.ini                # базовые опции pytest + allure
├── requirements.txt          # зависимости проекта
└── README.md

```

## Требования

* Python 3.10+
* Установленный Google Chrome и Mozilla Firefox
* [Allure Commandline](https://docs.qameta.io/allure/#_installing_a_commandline)

## Установка

```bash
pip install -r requirements.txt
````

## Как устроен `pytest.ini`

Файл `pytest.ini` задаёт дефолтные опции:

* `addopts = --alluredir=allure-results` — при каждом запуске `pytest` формируется отчёт Allure.

## Запуск тестов

Запуск всех тестов:

```bash
pytest
```

Запуск с формированием Allure-отчёта:

```bash
pytest --alluredir=allure-results
```

Просмотр отчёта:

```bash
allure serve allure-results
```

## Кроссбраузерность

Тесты запускаются как в **Chrome**, так и в **Firefox**.
Это реализовано через параметризацию фикстуры `driver` в `conftest.py`.

Пример запуска только в одном браузере:

```bash
pytest -k chrome
pytest -k firefox
```

## Тестовые данные

* Пользователь создаётся через API перед запуском теста.
* После теста пользователь автоматически удаляется.
* Для генерации уникальных email используется модуль `helpers.py`.