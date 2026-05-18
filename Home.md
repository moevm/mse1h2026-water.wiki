Welcome to the mse1h2026-water wiki!
## О проекте
### Навигация по wiki
[[Navigation]]

### Постановка задачи
Основная проблема:  
получение типа водоема и его экологического статуса по координатам (широта и долгота)  
Категория пользователей:  
Экологи и люди интересующиеся экологией, для которых важно получение информации о водоемах
### Требования
1. веб-страница для ввода данных
2. обязательно использовать NDWI для сегментации
3. результат один из 4 типов водоемов (озеро, река, болото, пруд) и 2 экологических статуса (ИЗВ, эвтрофикация)
4. классифицировать водоем по открытым данным и/или обученной модели

### Требования к запросам :
* GET [/water-info](http://127.0.0.1:8000/docs#/default/get_water_info_water_info_get) - получение информации о водоеме
* GET [/](http://127.0.0.1:8000/docs#/default/redirect_to_docs__get)  - документация
* GET [/methods/get_satellite_image](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get) - получение изображения  
Результат можно напрямую передать в следующий метод  
* POST [/methods/cv_integrated_water_classifier](http://127.0.0.1:8000/docs#/default/cv_integrated_water_classifier_methods_cv_integrated_water_classifier_post) - Классификации водоемов через OpenCV
* GET [/methods/water_detector](http://127.0.0.1:8000/docs#/default/water_detector_endpoint_methods_water_detector_get) - получение данных их overpass api
* GET [/methods/get_eutrophication_stats](http://127.0.0.1:8000/docs#/default/get_eutrophication_stats_methods_get_eutrophication_stats_get) - получение данных из gee api


Технологии: Python, scikit-learn / TensorFlow, Google Earth Engine API, FastAPI.

Ограничения: Радиус 6 км, изображения со спутника Sentinel-2, процент облачности 20

### Сценарии использования
Основной сценарий использования:
1. Пользователь вводит координаты и нажимает на кнопку проверки
2. Система отображает тип и экологический статус

Основной сценарий обращения к API:
1. Пользователь обращается по пути [water-info](http://127.0.0.1:8000/docs#/default/get_water_info_water_info_get)
2. Система возвращает информация о водоеме

Альтернативный сценарий обращения к API:
1. Пользователь обращается по пути /
2. Система отображает докуменацию

Альтернативный сценарий обращения к API:
1. Пользователь обращается по пути [/methods/get_satellite_image](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get) 
2. Система возвращает изображение

Альтернативный сценарий обращения к API:
1. Пользователь обращается по пути [/methods/](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get)[cv_integrated_water_classifier](http://127.0.0.1:8000/docs#/default/cv_integrated_water_classifier_methods_cv_integrated_water_classifier_post) и передает данные об изображении
2. Система возвращает информацию о водоеме

Альтернативный сценарий обращения к API:
1. Пользователь обращается по пути [/methods/](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get)[water_detector](http://127.0.0.1:8000/docs#/default/water_detector_endpoint_methods_water_detector_get) 
2. Система возвращает данные о водоеме из overpass api

Альтернативный сценарий обращения к API:
1. Пользователь обращается по пути [/methods/](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get)[get_eutrophication_stats](http://127.0.0.1:8000/docs#/default/get_eutrophication_stats_methods_get_eutrophication_stats_get)
2. Система возвращает данные о водоеме из gee api


Макет
![Макет](https://github.com/moevm/mse1h2026-water/blob/reports/docs/ui.png)

### Инструкция по запуску
* [северной части](https://github.com/moevm/mse1h2026-water/wiki/Endpoint-для-запроса)
* [веб-страницы](https://github.com/moevm/mse1h2026-water/wiki/UI-demo-wiki)
* [пример работы с OSM](https://github.com/moevm/mse1h2026-water/wiki/Open-Data-Integration)
* [пример работы с GEE API](https://github.com/moevm/mse1h2026-water/wiki/Использование-GEE-API)
* [модель](https://github.com/moevm/mse1h2026-water/wiki/Классификатор-типов-водоемов-с-помощью-CV) 

