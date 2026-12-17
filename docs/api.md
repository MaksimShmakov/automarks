# Automarks API

Документация актуальна для текущей версии Django-приложения.
Все URL относительны к базовому пути приложения.

## Аутентификация и форматы
- Формат запросов и ответов: JSON, если не указано иное.
- `GET /api/bot/<bot_name>/` открыт и не требует аутентификации.
- `POST /update_field/` доступен только авторизованным пользователям с ролью `admin`, `manager` или `marketer`.
- Даты принимаются в формате `YYYY-MM-DD`. Для месячных значений допускается `YYYY-MM`, тогда день автоматически считается как `01`.

Коды ответов:
- `200` — успешный ответ
- `400` — ошибка валидации или формата
- `401/403` — нет доступа
- `404` — объект не найден

## 1. Получение структуры бота

`GET /api/bot/<bot_name>/`

Если запрос идет только с параметром `number`, в ответе по найденной метке дополнительно вернется `ab_key`.
Если активного A/B теста для ветки нет, `ab_key` будет равен `1`.

Дополнительно можно передать:
- `branch_code` — вернуть только одну ветку по коду, например `ell01`
- `ab_key` — стабильный ключ пользователя/сессии для детерминированного выбора A/B-варианта внутри этой ветки

Возвращает данные о боте, его ветках и связанных UTM-тегах.

### Параметр пути
- `bot_name` — API-идентификатор бота из `marks.models.Bot.name`
- Для Telegram и MAX это username бота без `@`
- Для VK это числовой `group`

### Одинаковые имена в Telegram и MAX

Ботов с одним именем можно создать по одному на каждую платформу. Для новых веток MAX форма предлагает `max01`, `max02` и т. д. Существующие коды и ссылки сохраняются.

API находит платформу по сохранённому номеру метки или коду ветки. Менять запросы по номеру не нужно.

- `GET /api/bot/el_for_parents_bot/?number=max010001` вернёт метку MAX из ветки `max01`.
- `GET /api/bot/el_for_parents_bot/?number=ell010001` вернёт метку Telegram, если она создана в ветке `ell01` Telegram.
- `GET /api/bot/el_for_parents_bot/?branch_code=max01` вернёт ветку MAX.

Если имя совпадает и в запросе нет номера или кода ветки, по умолчанию выбирается Telegram. Чтобы явно выбрать платформу для любого запроса, укажите `platform=max`, `platform=tg` или `platform=vk`. Например, `GET /api/bot/el_for_parents_bot/?platform=max` возвращает все ветки MAX. Неизвестная платформа даёт HTTP 400.

### Успешный ответ
```json
{
  "bot": "python_course_bot",
  "branches": [
    {
      "name": "Главная ветка",
      "code": "ell01",
      "ab_test": {
        "active": true,
        "experiment_id": 12,
        "variant": "A",
        "variant_value": 1,
        "split": "50/50",
        "assignment_mode": "hash"
      },
      "tags": [
        {
          "number": "ell010001",
          "ab_key": 1,
          "utm_source": "ads",
          "utm_medium": "cpc",
          "utm_campaign": "ell01_campaign_1",
          "utm_term": "python",
          "utm_content": "banner",
          "url": "https://t.me/python_course_bot?start=ell010001"
        }
      ]
    }
  ]
}
```

### Формат ссылок в тегах
- MAX: `https://max.ru/<bot_name>?start=<tag_number>`
- Telegram: `https://t.me/<bot_name>?start=<tag_number>`
- VK: `https://vk.com/write-<group>?ref=<tag_number>&ref_source=<branch_number>`

### Ошибки
- `404 {"error": "Bot not found"}` или локализованный аналог — бот с указанным идентификатором отсутствует

## 2. Точечное обновление сущностей

`POST /update_field/`

Обновляет одно поле записи без полной формы.

### Тело запроса
```json
{
  "model": "plan",
  "id": 42,
  "field": "budget",
  "value": "150000.00"
}
```

### Параметры
- `model` — тип модели: `plan`, `report`, `tag`
- `id` — целочисленный идентификатор записи
- `field` — имя поля из разрешённого списка
- `value` — новое значение

### Успешный ответ
```json
{"success": true}
```
