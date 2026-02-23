Данный раздел описывает пример использования Google Earth Engine (GEE) для получения и обработки спутниковых снимков. 
# Используемые технологии:
Google Earth Engine API (Для получения спутниковых снимков)
# Описание работы:
Для работы с GEE API необходимо зарегистрироваться в [Google Cloud](https://cloud.google.com/). После регистрации необходимо в командной строке выполнить:

`earthengine authenticate`

Программа принимает координаты, необходимое время и радиус искомого снимка и выдает JSON-файл, в котором хранятся данные об этом изображении, включая временную url-ссылку на изображение.

Из папки проекта mse1h2026-water написать в терминале следующие команды:

    pip install -r requirements.txt
    python API.py

на выходе будет получена ссылка на изображение и готовый JSON-файл.

## Пример для координат Санкт-Петербурга
На основании координат: 

`lon, lat = 30.3141, 59.9386`

и временем поиска по умолчанию равным от `2023-06-01` до `2023-08-31` (радиус снимка 10 километров) на выход получаем JSON-файл:

    {
        "image_id": "COPERNICUS/S2_SR_HARMONIZED/20230612T091559_20230612T091849_T35VPG",
        "satellite": "Sentinel-2",
        "collection": "COPERNICUS/S2_SR_HARMONIZED",
        "acquisition_date": "GS2B_20230612T091559_032723_N05.09",
        "cloud_percentage": 6.060253,
        "coordinates_center": {
            "longitude": 30.3141,
            "latitude": 59.9386
        },
        "buffer_km": 10,
        "date_range": {
            "start": "2023-06-01",
            "end": "2023-08-31"
        },
        "thumbnail_url": "https://earthengine.googleapis.com/v1/projects/mseml-488016/thumbnails/5942b220896d79f915f884daea4aac5e-393a69b0dcab4b0db964b2c52b0f406e:getPixels",
        "bands_used": [
            "B4",
            "B3",
            "B2"
        ],
        "created_at": "2026-02-21T18:28:03.807610"
    }

Если перейти по ссылке получим следующие изображение:

<img width="1020" height="1024" alt="5942b220896d79f915f884daea4aac5e-393a69b0dcab4b0db964b2c52b0f406e_getPixels" src="https://github.com/user-attachments/assets/b4b65195-ccba-4bf0-bc3b-fff75e37adb9" />
