# API TaskFlow

| Метод  | Адрес                  | Назначение                    |
| ------ | ---------------------- | ----------------------------- |
| GET    | `/tasks`               | Список задач                  |
| GET    | `/tasks/{id}`          | Получить одну задачу          |
| POST   | `/tasks`               | Создать задачу                |
| PUT    | `/tasks/{id}`          | Изменить задачу               |
| DELETE | `/tasks/{id}`          | Удалить задачу                |
| POST   | `/projects`            | Создать проект                |
| GET    | `/projects/{id}/tasks` | Список задач проекта          |
| POST   | `/tasks/{id}/comments` | Добавить комментарий к задаче |
| GET    | `/tasks/{id}/comments` | Список комментариев задачи    |
| POST   | `/auth/register`       | Регистрация                   |
| POST   | `/auth/login`          | Вход                          |
