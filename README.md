# earthquake_monitor

Пайплайн для ежедневного сбора данных о землетрясениях (USGS API), сохранения в S3 (MinIO), загрузки в PostgreSQL и построения витрин для Metabase.

## Стек
* Apache Airflow 2.10.5
* MinIO (локальное S3-хранилище) + DuckDB
* PostgreSQL 13
* Metabase
* Docker / Docker Compose

## Локальные сервисы и порты
* **Airflow:** `http://localhost:8080` (логин/пароль: `airflow` / `airflow`)
* **MinIO (веб-интерфейс):** `http://localhost:9001` (логин/пароль: `minioadmin` / `minioadmin`)
* **Metabase:** `http://localhost:3000` 
* **PostgreSQL (DWH):** `localhost:5432` (логин/пароль: `postgres` / `postgres`)

## Как запустить

### 1. Поднять контейнеры
```bash
mkdir -p ./logs ./plugins ./config
docker compose up airflow-init
docker compose up -d
```

### 2. Настроить S3 (MinIO)
1. Зайти в веб-интерфейс MinIO и создать бакет `prod`.
2. В разделе **Access Keys** создать пару ключей (`Access Key` и `Secret Key`).

### 3. Создать таблицы в PostgreSQL
Подключиться к БД (например, через DBeaver) и выполнить SQL-скрипты из папки `sql/` (создание схем `stg`, `ods`, `dm` и таблиц для фактов и витрин).

### 4. Настроить Airflow
В веб-интерфейсе Airflow добавить переменные (**Admin -> Variables**):
* `access_key` — ключ из MinIO
* `secret_key` — секретный ключ из MinIO
* `pg_password` — `postgres`

Создать подключение к базе (**Admin -> Connections**):
* **Connection Id:** `postgres_dwh`
* **Connection Type:** `Postgres`
* **Host:** `postgres_dwh`
* **Database:** `postgres`
* **Login:** `postgres`
* **Password:** `postgres`
* **Port:** `5432`

## Что делают DAG-и
* `raw_from_api_to_s3` — забирает данные из API за вчерашний день и кладет в бакет `prod` в формате Parquet.
* `raw_from_s3_to_pg` — ждет завершения первого DAG-а (через сенсор) и переливает данные в `ods.fct_earthquake`.
* `fct_count_day_earthquake` — считает количество землетрясений за день и пишет в витрину `dm.fct_count_day_earthquake`.
* `fct_avg_day_earthquake` — считает среднюю магнитуду за день и пишет в витрину `dm.fct_avg_day_earthquake`.

![dashboard.png](../../../Pictures/Screenshots/dashboard.png)