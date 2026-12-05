# CRUD для Yatube

API позволяет авторизованным пользователям читать публикации, группы и
комментарии. Пользователи создают публикации и комментарии от своего имени
и могут изменять и удалять собственные записи.

## Запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python yatube_api/manage.py migrate
python yatube_api/manage.py createsuperuser
python yatube_api/manage.py runserver
```

Отправьте `username` и `password` в JSON на `POST /api/v1/api-token-auth/`.
В следующих запросах передавайте полученный токен в заголовке
`Authorization: Token <токен>`.

| Ресурс | Адрес | Методы |
| --- | --- | --- |
| Публикации | `/api/v1/posts/` | GET, POST |
| Публикация | `/api/v1/posts/{id}/` | GET, PUT, PATCH, DELETE |
| Группы и группа | `/api/v1/groups/`, `/api/v1/groups/{id}/` | GET |
| Комментарии публикации | `/api/v1/posts/{post_id}/comments/` | GET, POST |
| Комментарий | `/api/v1/posts/{post_id}/comments/{id}/` | GET, PUT, PATCH, DELETE |

Чтобы создать публикацию, отправьте `{"text": "Первая запись"}` на
`POST /api/v1/posts/`. Поле `group` принимает идентификатор существующей
группы. Для создания комментария передайте `text`, публикация определяется
по адресу запроса.

Автотесты запускаются командой `python -m pytest` из корня репозитория.
