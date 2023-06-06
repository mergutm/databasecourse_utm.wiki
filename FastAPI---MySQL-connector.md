# Conexión usando python mysql

```python

from fastapi import FastAPI
from mysql.connector import connect, Error
from pydantic import BaseModel

# Declaración del modelo para category (sakila)
class Category(BaseModel):
    name: str = ""

#conexion a la BD
def start_conn():
    try:
        conn =  connect(
            host="localhost",
            user="usuario",
            password='123UTMpass',
            database='sakila',
            auth_plugin='mysql_native_password'
        ) 
        print("Succes in connection")
        return conn
    except Error as e:
        print("Failure in connection to db server with usuario")
        print(e)

    return None

# variables para controlar el API y la conexión a la BD
app = FastAPI()
conn = start_conn()

@app.get("/")
async def root():
    return {"message": "Hello World"}

```

## Agregando  lectura de la tabla categories

```python
@app.get("/categories/")
async def get_categories():
    print("categories searching all the table")
    cursor = conn.cursor()
    cursor.execute("SELECT category_id, name from category")
    result = cursor.fetchall()

    resp = []
    for r in result:
        resp.append({'category_id': r[0], 'name':r[1]})
    
    return resp 
```





