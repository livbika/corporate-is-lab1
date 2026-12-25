# Corporate IS — Лабораторная работа №2

Бэкенд-проект на **Django** и **Django REST Framework** с подключением к базе данных **PostgreSQL** в контейнере **Docker**, панелью администратора и REST API для учёта отделов и сотрудников (`employees`).

## Стек технологий
* Python 3.x / Django
* Django REST Framework (DRF)
* PostgreSQL 16
* Docker / Docker Compose

---

## Инструкция по запуску проекта

### 1. Клонирование репозитория
```bash
git clone git@github.com:<username>/corporate-is-lab1.git
cd corporate-is-lab1
```

### 2. Настройка виртуального окружения и зависимостей
Создайте виртуальное окружение и установите необходимые пакеты:
```bash
python3 -m venv venv
source venv/bin/activate  # Для Windows: venv\Scripts\activate
pip install django djangorestframework psycopg2-binary python-dotenv
```
*(Если у вас в проекте есть файл `requirements.txt`, можно выполнить `pip install -r requirements.txt`)*

### 3. Настройка переменных окружения
Создайте файл `.env` в корневой директории проекта (рядом с `manage.py`) и добавьте в него настройки подключения к БД:
```env
POSTGRES_DB=corporate_is
POSTGRES_USER=corporate_is
POSTGRES_PASSWORD=corporate_is_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

### 4. Запуск базы данных PostgreSQL
Поднимите контейнер с базой данных в фоновом режиме:
```bash
docker compose up -d
```

### 5. Применение миграций и создание администратора
Создайте таблицы в PostgreSQL и заведите учётную запись суперпользователя:
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Запуск сервера разработки и API
```bash
python manage.py runserver
```
После запуска проект и интерактивный интерфейс Browsable API будут доступны по адресам:
* Панель администратора: `http://localhost:8000/admin/`
* API сотрудников: `http://localhost:8000/api/employees/`
* API отделов: `http://localhost:8000/api/departments/`

---

## Примеры запросов к REST API

**Получить список всех сотрудников (GET):**
```bash
curl http://localhost:8000/api/employees/
```

**Получить одного сотрудника по ID (GET):**
```bash
curl http://localhost:8000/api/employees/1/
```

**Создать нового сотрудника (POST):**
```bash
curl -X POST http://localhost:8000/api/employees/ \
  -H "Content-Type: application/json" \
  -d '{"full_name": "Иванова Анна", "position": "Менеджер", "hired_at": "2026-09-15", "department": 1}'
```

**Частично обновить данные сотрудника (PATCH):**
```bash
curl -X PATCH http://localhost:8000/api/employees/1/ \
  -H "Content-Type: application/json" \
  -d '{"position": "Ведущий менеджер"}'
```

**Удалить сотрудника (DELETE):**
```bash
curl -X DELETE http://localhost:8000/api/employees/1/
```

---

## Идея мини-ИС для итогового проекта

**Название:** Система учёта заявок на IT-оборудование и доступы (Service Desk для сотрудников)

**Краткое описание:**
Внутренняя корпоративная система, позволяющая сотрудникам оформлять заявки на выдачу техники, настройку рабочего места или получение доступов к внутренним сервисам, а IT-отделу — отслеживать статусы выполнения и вести учёт инвентаря.

**Основные сущности (планируемые модели):**
* **Сотрудник (Employee)** — ФИО, должность, отдел, дата найма.
* **Отдел (Department)** — название подразделения, руководитель.
* **Заявка (Ticket)** — автор заявки, категория (оборудование/доступ/ПО), описание, статус (новая/в работе/выполнена), дата создания.
* **Оборудование (Asset)** — серийный номер, тип устройства, закреплённый сотрудник.
