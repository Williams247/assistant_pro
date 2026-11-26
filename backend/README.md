# Backend instructions (First time installation & Run project)

## 1. Navigate to the backend dir when you are in the root dir
### |> cd backend (current dir)

## 2. Start env
### |> python3 -m venv venv

## 3. Activate env
### |> source venv/bin/activate

## 4. Install the packages needed using pip
### |> pip install django ollama django-cors-headers psycopg2-binary

## 5. Allow requirement.txt to take note when an installation is complete
### |> pip freeze > requirements.txt

## 6. Start project
### |> django-admin startproject config .

## 7. Create your app
### |> python manage.py startapp app

## Local connection sample for postgreSQL within django (DB Connection)

```sql
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=your_new_database_name
DB_USERNAME=williamsalex
DB_PASSWORD=
```
