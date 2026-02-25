# Пользовательские инструкции  
## Запуск приложения

```
docker compose up -d
```

## Запуск mocker для генерации моковых данных каждые 5 секунд

```
docker exec resource-backend python -m mocker.run --url http://localhost:8000 --interval 5
```

## Веб-страница
```
http://localhost:3000
```
## Backend URL
```
http://localhost:8000
```