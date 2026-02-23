Welcome to the mse1h2026-water wiki!
## О проекте
### Постановка задачи
Основная проблема:
получение типа водоема и его экологического статуса по координатам (широта и долгота)

### Требования
1. веб-страница для ввода данных
2. обязательно использовать NDWI для сегментации
3. результат один из 4 типов водоемов (озеро, река, болото, пруд) и 2 экологических статуса (ИЗВ, эвтрофикация)
4. классифицировать водоем по открытым данным и/или обученной модели

Технологии: Python, scikit-learn / TensorFlow, Google Earth Engine API, FastAPI.
### Сценарии использования
Основной сценарий использования:
1. Пользователь вводит координаты и нажимает на кнопку проверки
2. Система отображает тип и экологический статус

Макет
![Макет](https://github.com/moevm/mse1h2026-water/blob/reports/docs/ui.png)

### Инструкция по запуску
[северной части](https://github.com/moevm/mse1h2026-water/wiki/Endpoint-для-запроса)
[веб-страницы](https://github.com/moevm/mse1h2026-water/wiki/UI-demo-wiki)
[пример работы с OSM](https://github.com/moevm/mse1h2026-water/wiki/Open-Data-Integration)
[пример работы с GEE API](https://github.com/moevm/mse1h2026-water/wiki/Использование-GEE-API)
[модель](https://github.com/moevm/mse1h2026-water/wiki/Классификатор-типов-водоемов-с-помощью-CV) 