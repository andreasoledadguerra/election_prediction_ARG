# Election Prediction ARG

(English)

Research and data-extraction project on Argentine election aimed al building a foundation for election result prediction. Data is obtained from the Ministerio del Interior's results API (datos.gob.ar / resultados.ministerior.gob.ar) and stored in MongoDB.

--- 

## Installation and requirements

### Prerequisites

- **Python** 3.11 or higher
- **Docker** and **Docker Compose** v2


### Main dependencies

| Package | Purpose |
| --- | ---|
| `httpx` | Async HTTP client for concurrent requests |
| `pymongo` | Persisting API responses in MOngoDB |
| `python-dotenv` | Loading environment variables from `.env` |


### Steps

1. Clones the repository and switch to `develop`: **

    ```bash
    git clone https:///github.com/andreasoledadguerra/election_predicition_ARG.git
    cd election_prediction_ARG
    git checkout develop
    ```

2. **Create and activate a virtual environment:**

    ```bash
    python -m venv .env
    source .env/bin/activate # Linux / macOS
    .env\Scripts\activate # Windows

3. **Install dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

4. **Configure environment variables:**
    ```bash
    cp .env.example .env
    ```

5. **Start the services:**

    ```bash
    docker compose up -d
    docker compose ps  # check that postgres and mongo are in 'running' state
    ```

6. **Run the extraction:**

    ```bash
    python main.py
    ```

### Project structure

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

--- 

### 1. API research and exploration

**Goal:** explore 'datos.gob.ar` and the Ministerio del Interior's API results, document what data can be obtained, and access all data for a specific election year.

**Tasks:**

- Explore [datos.gib.ar](https://datos.gob.ar) and document what the API offers.

- Download the OpenAPI `.yaml` from the documentation at <https://resultados.mininterior.gob.ar/desarrollo> and view it in the [Swagger Editor](https://editor.swagger.io).

- Document what the API provides: endpoints, required and optional parameters, returned fields, amd response structure.

- Acces **all data for a specific election year**.

- Analize what can be done with this data:
    - Obtain it **manually** (curl / Postman / Swagger).
    - Identify which data is usefulfor predictionand how to use it.
    -List the fields returned by each response.

*Deliverable:** a document with the analysis of endpoints, parameters, and fields.

---

## 2. Infraestructure with Docker Compose

A `docker-compose-yml`provides the required services.

**Requirements:**

- **PostgresSQL**
- **MongoDB** to store raw API responses

Start the services:

```bash
docker compose up -d
```

---

## 3. Authentication and token acquisition 

Go to [Authentication](src/repositories/resultados_mininterior_gob_ar/README.md)


## 4. Parametric function to query the API

Create a **parametric function** that queries the API's main endpoint, with all relevant parameters configurable.

---

## 5. `APIDatosGobRepository` class

Create the `APIDatosGobRepository` class, the object that makes the API calls, **replacing the parametric function** from the previous  milestone requested.

---

## 6. Bulk concurrent extraction

A second method that **reuses the first one** to extract all data from the API.

**Execution:** the script runs from m̀ain.py`and extracts all API data under spedicif parameters.

```bash
python main.py
```

*Technical specifications:**

1. Use **`httpx`** to make requests **concurrently** (instead of 'requests`.)
2. Use `MAX_CONCURRENT=2`with an **`asyncio.Semaphore`** to extract all API data.

---

# 7. Storage in MOngoDB

**Tasks:**

- Add a **MongoDB** service to `docker-compose.yml`.
- Extract data from the API **varying all relevant parameters**, with a **mechanism to avoid duplicates**.

---

## License

**All rights reserved.** No license is granted to use, copy, modify, or distribute this code without prior written permission from the rights holder.

The electoral data belongs to the Ministerio del Interior de la República Argentina and is governed by its own terms of use.