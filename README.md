# API Тюменского городского транспорта

API для получения расписания, информации о маршрутах и реального времени прибытия транспорта Тюмени.

**Базовый URL:** `https://api.tgt72.ru/api/v5`

---

## Примеры использования

### 1. Узнать когда приедет ближайший автобус

Это самый частый кейс - узнать реальное время прибытия автобуса на остановку.

**Шаг 1: Найти ID остановки**
```bash
curl -s 'https://api.tgt72.ru/api/v5/checkpointsforsearch/?query_text=сити'
```

Ответ:
```json
{
  "objects": [
    {"id": 741, "name": "Тюмень Сити Молл", "routes": [115, 116, 147, 165, 222, 1091, 1110, 1183, 1251, 1283, 1331]}
  ]
}
```

**Шаг 2: Получить предсказания прибытия**
```bash
curl -s 'https://api.tgt72.ru/api/v5/prediction/?checkpoint_id=741&route_id=1251'
```

Ответ:
```json
{
  "success": true,
  "objects": [{
    "route_id": 1251,
    "checkpoint_id": 741,
    "order": [
      {"distance": 2523, "car_id": 9249, "checkpoints_to_current": 5, "prediction": {"time": "19:30:00"}},
      {"distance": 8807, "car_id": 10760, "checkpoints_to_current": 13, "prediction": {"time": "19:44:04"}}
    ]
  }]
}
```

**Расшифровка:**
- `distance` - расстояние до остановки в метрах
- `car_id` - ID транспортного средства
- `checkpoints_to_current` - сколько остановок проехать до этой
- `prediction.time` - предсказанное время прибытия

---

### 2. Все маршруты до нужной остановки

Получить все автобусы, которые едут на остановку (без фильтрации по маршруту):
```bash
curl -s 'https://api.tgt72.ru/api/v5/prediction/?checkpoint_id=741'
```

---

### 3. Найти маршрут по номеру

```bash
# Получить все маршруты
curl -s 'https://api.tgt72.ru/api/v5/routesforsearch/?date=today' | jq '.objects[] | select(.name == "45")'
```

Ответ:
```json
{"id": 1331, "name": "45", "description": "ЖК Звездный городок - ул. Николая Глебова", "checkpoints": [...]}
```

---

### 4. Все остановки конкретного маршрута

Узнать порядок остановок на маршруте:
```bash
curl -s 'https://api.tgt72.ru/api/v5/routecheckpoint/?route_id=1251'
```

---

### 5. Посмотреть где ходит автобус (геометрия маршрута)

Получить координаты пути маршрута для отображения на карте:
```bash
curl -s 'https://api.tgt72.ru/api/v5/sequence/?route_id=1251'
```

---

### 6. Расписание на весь день (без реального времени)

Если нужно простое статичное расписание:
```bash
DATE=$(date +%Y-%m-%d)
curl -s "https://api.tgt72.ru/api/v5/times/?date=$DATE&route_id=1251&checkpoint_id=741&show_intervals=1"
```

---

### 7. Дорожные работы в городе

```bash
curl -s 'https://api.tgt72.ru/api/v5/roadworks/'
```

---

## Справочник API

### Эндпоинты

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/routesforsearch/` | Список всех маршрутов |
| GET | `/routesforsearch/?date=today` | Маршруты на сегодня |
| GET | `/checkpointsforsearch/` | Поиск остановок |
| GET | `/checkpoint/` | Все остановки с координатами |
| GET | `/prediction/` | **Реальное время прибытия** |
| GET | `/times/` | Расписание (статичное) |
| GET | `/routecheckpoint/` | Остановки маршрута |
| GET | `/sequence/` | Геометрия маршрута |
| GET | `/trafficlight/` | Светофоры |
| GET | `/trafficlightcoordination/` | Состояние светофоров |
| GET | `/roadworks/` | Дорожные работы |
| GET | `/detector/` | Детекторы транспорта |
| GET | `/car/` | Транспортные средства |

### Популярные ID

**Остановки:**
- `741` - Тюмень Сити Молл (в сторону Тобольского тракта)
- `1017` - Тюмень Сити Молл (в сторону Судоремонтной)
- `224` - ЖК Звездный городок

**Маршруты:**
- `1331` - 45
- `1091` - 46
- `1251` - 54

---

## Пример на PHP

```php
<?php

$apiBase = 'https://api.tgt72.ru/api/v5';

function apiRequest($url) {
    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = curl_exec($ch);
    curl_close($ch);
    return json_decode($response, true);
}

// 1. Найти остановку
$stops = apiRequest("$apiBase/checkpointsforsearch/?query_text=сити");
$stopId = $stops['objects'][0]['id'];

// 2. Получить реальное время прибытия
$predictions = apiRequest("$apiBase/prediction/?checkpoint_id=$stopId");

// 3. Вывести ближайшие автобусы
foreach ($predictions['objects'] as $route) {
    echo "Маршрут: {$route['route_id']}\n";
    foreach ($route['order'] as $bus) {
        $time = $bus['prediction']['time'];
        $distance = $bus['distance'];
        echo "  - Прибудет в $time (через {$distance}м)\n";
    }
}
```

---

## Частые вопросы

**Q: Чем отличается `/times/` от `/prediction/`?**
- `/times/` - статичное расписание на день
- `/prediction/` - реальное время с учётом текущей позиции автобусов

**Q: Как получить все остановки?**
- `/checkpoint/` - полный список с координатами

**Q: Есть лиリアルタイム (real-time) данные?**
- Да, `/prediction/` возвращает актуальную информацию о местоположении транспорта
