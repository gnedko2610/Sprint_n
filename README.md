Sprint_n

Автотесты для учебного сервиса «Доска»: https://qa-desk.education-services.ru/

## Структура проекта

Sprint_n/
    constants.py - URL, эндпоинты, статус-коды, сообщения об ошибках
    conftest.py - фикстуры (регистрация, объявление, очистка)
    api/
        user_api.py - Регистрация, авторизация
        listing_api.py - Создание, изменение, удаление
    data/
        test_data.py - тестовые данные (тела объявлений, пароль, имя)
    helpers/
        helpers.py - генерация уникального email
    assets/
        listing.png - тестовая картинка для объявления
    tests/
        test_registration.py - регистрация
        test_authorization.py - авторизация
        test_create_listing.py - создание объявления
        test_edit_listing.py - редактирование объявления
        test_delete_listing.py - удаление объявления
    requirements.txt
    README.md

## Запуск

pytest
