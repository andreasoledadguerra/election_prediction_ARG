# Election Prediction ARG

🇦🇷 Español

Proyecto de investigación y extracción de datos electorales de Argentina,orientado a construir una base para la `predicción de resultados electorales. Los datos se obtienen de la API de resultados del Ministerio del Interior (datos.gob.ar / resultados.mininterior.gob.ar) y se almacenan en MongoDB.

---

## Instalación y requisitos

### Requisitos previos

- **Python** 3.11 o superior
- **Docker** y **Docker Compose** v2

### Dependencias principales

| Paquete | Uso | 
| --- | --- |
| `httpx`| Cliente HTTP asíncrono para las consultas concurrentes |
| `pymongo`| Persistencia de las respuestas en MongoDB |
| `python-dotenv` | Carga de variables de entorno desde `.env`|

### Pasos

1. **Clonar el repositorio y pasar a `develop`:**

    ```bash
    git clone https://github.com/andreasoledadguerra/election_prediction_ARG.git
    cd election_prediction_ARG
    git checkout develop
    ```

2. **Crear y activar un entorno virtual:**

    ```bash
    python -m venv .venv
    source .venv/bin/activate  # Linux / macOS
    .venv\Scripts\activate     # Windows
    ```

3. **Instalar dependencias:**

    ```bash
    pip install -r requirements.txt
    ```

4. **Configurar las variables de entorno:**

    ```bash
    cp .env.example .env
    ```

5. **Levantar los servicios:**

    ```bash
    docker compose up -d
    docker compose ps    #verificar que postgres y mongo estés en modo 'running'
    ```

6. **Ejecutar la extracción:**

    ```bash
    python main.py
    ```

### Estructura del proyecto

```

election_prediction_ARG/
|̣̣
|── docker-compose.yml
|── .env.example
|── requirements.txt
|── main.py
|── tests
|       └── repositories
|       └── __init__.py
|
|── src/repositories
|            └── datacp_ar
|            └── datos_gob_Ar
|            └── mongo
|            └── resultados_mininterior_gob_ar
|
|── testing_main.py
|── README.md
|── README.eng.md

```

## 1. Research y exploración de la API

**Objetivo:** explorar `datos.gob.ar`y la API de resultados del Mininterior, detallar qué datos se pueden obtener y acceder a la totalidad de los datos para un año electoral concreto.

**Tareas:**

- Explorar [datos.gob.ar](https://datos.gob.ar) y documentar qué ofrece la API.
- Descargar el archivo `.yalm`(OpenAPI) de la documentación en <https://resultados.mininterior.gob.ar/desarrollo> y visualizarlo en [Swagger Editor](https://editor.swagger.io).
-Documentar qué se puede obtener de la API : endpoints, parámetros obligatorios y opcionales, campos devueltos y estructura de las respuestas.
- Acceder a **todos los datos de un año electoral concreto**.
- Analizar qué se puede hacer con esos datos:
  - Obtenerlos **a mano** (curls / Postman / Swagger).
  - Identificar qué datos son útiles para la predicción y cómo usarlos.
  - Listar los campos que trae cada respuesta.


**Entregable:** documento con el análisis de endpoints, parámetros y campos.


## 2. Infraestructura con Docker Compose

Se provee un `docker-compose.yml`con los servicios necesarios

**Requisitos:**

- **PostgreSQL** 
- **MongoDB** para almacenar las respuestas crudas de la API

Levantar los servicios:

```bash
docker compose up -d
```

---

## 3. Autenticación y obtención del token

**Ver:** 

https://github.com/andreasoledadguerra/election_prediction_ARG/blob/feature/research/src/repositories/resultados_mininterior_gob_ar/README.md#autenticaci%C3%B3n


## 4. Función paramétrica para consultar la API

Crear una *función paramétrica** que consulte el endpoint principal de ñaAPI, con todos los parámetros relevantes configurables.

---

## 5. Clase APIDatosGobArRepository`

Crear la clase `APIDatosGobArRepository`, objeto que realiza las llamadas a la API, **reemplazando la función paramétrica** del milestone anterior.

---

## 6. Extracción masiva y concurrente

Segundo método que **reutiliza el primero** para extraer todos los datos de la API.

**Ejecución:** el script se corre desde `main.py` y extrae todos los datos de la API bajo parámetros determinados.

```bash
python main.py
```

**Especificaciones técnicas:**

1. El método debe utilizar el método paramétrico creado anteriormente.
2. Usar **`httpx`** para realizar las consultas de forma **concurrente** (en lugar de `requests`).
3. Usar `MAX_CONCURRENT=2` con un **`asyncio.Semaphore`** para extraer todos los datos de la API.


## 7. Almacenamiento en MongoDB

**Tareas:**

- Agregar un servicio **MongoDB** al `docker-compose.yml`.
- Extraer los datos de la API **variando todos los parámetros relevantes** con un **mecanismo para evitar duplicados**.


## Licenica

**Todos los derechos reservados.** No se concede licencia para usar, copiar, modificar ni distribuir este código sin autorización previa y por escrito del titular de los derechos.

Los datos electorales pertenecen al Ministerio del Interior de la República Argentina y se rigen  por sus propios términos de uso.
