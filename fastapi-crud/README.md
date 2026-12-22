# FastAPI CRUD: домашнее задание

## Что сделано
1. CRUD-роуты для items: POST и GET `/items/`, GET, PUT и DELETE `/items/{item_id}`.
2. Главная страница из шаблона Jinja2 с подключённым CSS.
3. Загрузка PNG/JPG до 5 МБ через форму, файлы сохраняются в `static/uploads`.

## Запуск (Python 3.9+)
    pip install -r requirements.txt
    uvicorn main:app --reload

## Как проверить
1. Откройте http://127.0.0.1:8000/docs и создайте item через POST `/items/`.
2. Проверьте GET, PUT, DELETE с `item_id = 0` (id это номер в списке).
3. Откройте http://127.0.0.1:8000/, там видны items и стили.
4. Загрузите PNG или JPG: картинка появится на странице. Другой файл будет отклонён.
