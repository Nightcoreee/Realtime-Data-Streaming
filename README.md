# Realtime Data Streaming – End-to-End Data Engineering Project

An end-to-end streaming data pipeline: fetch data from an API, orchestrate it with Airflow, stream it through Kafka, process it with Spark, and store it in Cassandra. The whole system runs in Docker.

> Built by following the tutorial video *Realtime Data Streaming | End To End Data Engineering Project* as a way to learn data engineering.

## Architecture

```
randomuser.me API
        │
        ▼
Apache Airflow ──► PostgreSQL (Airflow metadata)
        │
        ▼
Apache Kafka + Zookeeper ──► Control Center / Schema Registry
        │
        ▼
Apache Spark (master + worker)
        │
        ▼
Cassandra
```

| Component | Role |
|---|---|
| **randomuser.me API** | Source of random user data |
| **Apache Airflow** | Schedules and orchestrates the pipeline |
| **PostgreSQL** | Stores Airflow metadata |
| **Apache Kafka + Zookeeper** | Real-time data streaming |
| **Control Center + Schema Registry** | Kafka monitoring and schema management |
| **Apache Spark** | Stream processing |
| **Cassandra** | Stores the processed data |
| **Docker / Docker Compose** | Packages and runs all services |

## Tech Stack

Python, Apache Airflow, Apache Kafka, Apache Zookeeper, Apache Spark, Cassandra, PostgreSQL, Docker.

## Project Structure

```
Data_Streaming/
├── dags/
│   └── kafka_stream.py      # Airflow DAG: fetches data from the API and pushes it to Kafka
├── script/
│   ├── entrypoint.sh        # Initializes Airflow when the container starts
│   └── requirements.txt     # Dependencies for the Airflow container
├── docker-compose.yml       # Defines all services
├── requirements.txt         # Dependencies for running scripts locally
├── spark_stream.py          # Spark job: reads from Kafka, writes to Cassandra
└── README.md
```

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (allocate at least 6–8 GB of RAM to Docker)
- Python 3.x
- Git

## Getting Started

**1. Clone the repository**

```bash
git clone <your-repo-url>
cd Data_Streaming
```

**2. Create and activate a virtual environment (for running scripts locally)**

```powershell
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**3. Start the services**

```bash
docker-compose up -d
```

Check that the containers are running:

```bash
docker ps
```

**4. Open the web UIs**

| Service | URL |
|---|---|
| Airflow | http://localhost:8080 |

See `docker-compose.yml` for the ports of Kafka Control Center, Spark, and the other services.

**5. Run the pipeline**

1. Open the Airflow UI, unpause the DAG in `dags/kafka_stream.py`, and trigger it.
2. Run the Spark job (`spark_stream.py`) to read data from Kafka and write it to Cassandra.
3. Verify the data in Cassandra.

**6. Stop everything**

```bash
docker-compose down
```

## Notes

- Airflow runs inside Docker, so there is no need to install `apache-airflow` locally (it is not officially supported on Windows).
- If you add a library for a DAG, update `script/requirements.txt` and rebuild the image: `docker-compose up -d --build`.
- Do not commit the `.venv/` folder or `.env` files to Git.
