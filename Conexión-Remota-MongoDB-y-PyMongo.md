En este tutorial veremos como realizar la conexión de un grupo específico a una base de datos Mongo, desde terminal y desde python con el modulo `pymongo`.

## Desde Terminal
Para conectarse desde la terminal al servidor dispuesto por la universidad, realizar el siguiente comando en cualquier consola bash con `mongo` instalado

`mongo -u grupoXX -p grupoXX gray.ing.puc.cl/grupoXX`

Es importante notar que pueden existir problemas si la conexión se realiza desde una red de eduroam.

## Desde Python con Pymongo
Para realizar la conexión desde pymongo, ya sea en localhost o en un servidor externo, se debe hacer la conexión de la siguiente forma

```python
from pymongo import MongoClient
uri = "mongodb://grupoXX:grupoXX@gray.ing.puc.cl/grupoXX"
# La uri 'estándar' es "mongodb://user:password@ip/database"
client = MongoClient(uri)
db = client.get_database()
```