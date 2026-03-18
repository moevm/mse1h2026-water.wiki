# Backend: Логика

Написано к [Issue #19](https://github.com/moevm/mse1h2026-water/issues/19) и [PR #35](https://github.com/moevm/mse1h2026-water/pull/35)

## Используемые технологии

Указаны в [Endpoint-заглушке для запроса](https://github.com/moevm/mse1h2026-water/wiki/Endpoint-%D0%B4%D0%BB%D1%8F-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%B0#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%B5-%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D0%B8)

## Нововведения

в get_satellite_image закомментирована гамма (для осветления изображений), которая может пагубно искажать картину

в cv_integrated_water_classifier добавлены:
* отдельное сохранение итоговых файлов, чтобы передавать их по сслылке
* асинхронность для определения границ водоемов, которое является бутылочным горлышком по скорости
* contours в результат, чтобы на фронте можно было обрабатывать выбор водоемов

## Реализованные методы
Запросы и результаты см. в документации после [запуска](https://github.com/moevm/mse1h2026-water/wiki/Backend%3A-%D0%9B%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/_edit#%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D0%B8%D0%B8-%D0%BF%D0%BE-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D1%83). Далее указаны кратко сами методы, ссылки для их локального использования (после запуска) и необходимое описание к ним. Названия путей похожи на используемые функции, реализующих логику.


routers.methods.initialize_ee: Используется для одиночной авторизации и инициализации в Google Earth Engine API (ee)


GET
[/water-info](http://127.0.0.1:8000/docs#/default/get_water_info_water_info_get)
Get Water Info  
Здесь в annotated_url префиксом добавляется базовый URL-адрес приложения


GET
[/](http://127.0.0.1:8000/docs#/default/redirect_to_docs__get)
Redirect To Docs


GET
[/methods/get_satellite_image](http://127.0.0.1:8000/docs#/default/get_satellite_image_methods_get_satellite_image_get)
Get Satellite Image  
Результат можно напрямую передать в следующий метод

POST
[/methods/cv_integrated_water_classifier](http://127.0.0.1:8000/docs#/default/cv_integrated_water_classifier_methods_cv_integrated_water_classifier_post)
Классификации водоемов через OpenCV  
Добавление префикса в annotated_url аналогичное методу по пути /water-info

На вход подается следующее тело:
```
SatelliteImageMetadata:
  image_idstring
  satellitestring
  collectionstring
  acquisition_datestring
  cloud_percentagenumber
  coordinates_centerExpand allobject
  buffer_kmnumber
  date_rangeExpand allobject
  thumbnail_urlstring
  bands_usedExpand allarray<any>
  created_atstring
```
GET
[/methods/water_detector](http://127.0.0.1:8000/docs#/default/water_detector_endpoint_methods_water_detector_get)
Water Detector Endpoint


GET
[/methods/get_eutrophication_stats](http://127.0.0.1:8000/docs#/default/get_eutrophication_stats_methods_get_eutrophication_stats_get)
Get Eutrophication Stats

## Инструкциии по запуску

Задайте в env (переменные окружения) имя проекта EE (Google Earth Engine) для EE_PROJECT_NAME, если у Вас нет доступа к mseml-488016

`python back\app.py`

или

Перейти в папку back и выполнить:  
`python app.py`  
или  
`uvicorn app:app`

### Пример результата

```
python back\app.py  
INFO:     Will watch for changes in these directories: ['...\\mse1h2026-water']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [17360] using StatReload
INFO:     Started server process [16428]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

<img alt="image" src="https://github.com/user-attachments/assets/73e1d3ad-b77b-482b-9fe5-0ffb70afc67d" />