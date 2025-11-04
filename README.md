# Домашнее задание к лекции «Docker»

## Задание 2


Создан контейнер для REST API сервера проекта из курса по Django (CRUD: Склады и запасы).

Для запуска контейнера используются переменные окружения из локального файла (.env). Файл необъходимо заполнить 
по образцу приложенному в проекте - env_settings.example.

Последовательность команд для сборки, запуска, тестирования контейнера:

1. docker image build . --tag=stocks_app_1.0.7
2. docker images
3. docker run -d -p 8080:8000 --env-file .env stocks_app_1.0.7
4. docker ps
   
Проверка работы приложения:

1. curl http://localhost:8080/api/v1
2. curl http://localhost:8080/api/v1/products/
3. docker logs hungry_almeida

Остановка работы контейнера:
1. docker stop hungry_almeida

* hungry_almeida - имя контейнера, сформированное Docker
