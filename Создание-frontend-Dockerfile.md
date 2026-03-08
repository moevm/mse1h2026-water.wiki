### Кратко:
Issue #14  

Добавлен Dockerfile для Frontend-части проекта.   
В данной части используется python и его зависимости,   
а именно python 3.12-slim и requirements.txt  

### Используемые технологии:

- Docker — контейнеризация frontend-приложения.   

### Установка и Запуск Dockerfile 
- build:  
```
docker build -f front/Dockerfile -t water-frontend .
```
- run:  
```
docker run -p 8501:8501 water-frontend
```
### Перспективы
В дальнейшем данный Dockerfile будет использован для создания docker-compose файла и сборки/деплоя приложения.
