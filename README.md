# TaskFlow

## О проекте

TaskFlow — учебный REST API на Flask для работы с проектами и задачами. Данные хранятся в базе SQLite.

## Возможности

- создание, просмотр, изменение и удаление задач;
- проекты и список задач проекта;
- комментарии к задачам;
- регистрация и вход пользователей (пароли хранятся в виде bcrypt-хеша).

## Установка

```
git clone https://github.com/gwendolynnie/taskflow.git
cd taskflow
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

На Linux и macOS вместо `venv\Scripts\activate` используется `source venv/bin/activate`.

## Запуск

```
python backend/app.py
```

Сервер будет доступен по адресу http://127.0.0.1:5000

## API

Описание маршрутов: [docs/API.md](docs/API.md)

## CI

Автоматические проверки кода: [вкладка Actions](https://github.com/gwendolynnie/taskflow/actions)
