# Схема базы данных

Схема базы данных представлена в виде ER-диаграммы:

![ER-диаграмма]([ссылка_на_изображение])

Таблицы:
- **country**: `id` (PK), `name`, `capital`, `language`, `population_country`, `square_country`, `currency`, `head_country`.
- **region**: `id` (PK), `name`, `capital_region`, `population_region`, `square_region`, `country_id` (FK).

SQL-файл схемы: [ссылка_на_sql_файл]()