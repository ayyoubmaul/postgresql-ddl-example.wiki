1. Turn on Postgresql database service
2. Open DBeaver and connect to Postgresql database
2. Open `transactions_dw.sql`
3. Run all DDLs

# ============ DBT Installation Part ============ 
1. Create your project directory on your local laptop
2. Create Python virtual environment `python3 -m venv env`
3. Activate virtual environment `source env/bin/activate`
4. Install DBT `pip install dbt-core dbt-postgres`

# ============ WINDOWS ===================
1. Create your project directory
2. Run `pip install virtualenv` in Shell CMD
3. In Shell run `cd my-project`
4. Run `virtualenv --python C:\Path\To\Python\python.exe env`
5. Activate `.\env\Scripts\activate`

# ============ DBT Setup Part ============ 
1. Change your terminal directory to your project directory
2. Initialize DBT project `dbt init`
3. To validate connection change directory to the root project and run `dbt debug`
4. Run your first model `dbt run -s my_first_dbt_model`
5. If database not found don't forget to create it first using `CREATE DATABASE <DB_NAME>;`
6. Setup profiles.yml https://docs.getdbt.com/docs/core/connect-data-platform/snowflake-setup
7. Setup sources https://docs.getdbt.com/docs/build/sources
8. Once the model was ran open dbt UI `dbt docs generate` then run `dbt docs serve`

