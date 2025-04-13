# Схема базы данных

Схема базы данных представлена в виде ER-диаграммы:

![ER-диаграмма](https://github.com/fpmi-tp2025/tpmp-gr12-lab4-Agajan2005/blob/main/diagrams/ERDiagram.png)

Таблицы:
- **country**: `id` (PK), `name`, `capital`, `language`, `population_country`, `square_country`, `currency`, `head_country`.
- **region**: `id` (PK), `name`, `capital_region`, `population_region`, `square_region`, `country_id` (FK).

SQL-файл схемы: [ссылка_на_sql_файл](https://github.com/fpmi-tp2025/tpmp-gr12-lab4-Agajan2005/blob/main/countries.sql)