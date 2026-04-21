# Signal Bridge

Signal Bridge is a data and analytics stack for studying how news signals relate to market or entity events. It combines a PySpark-based ingestion and enrichment pipeline with a static keyword event-study dashboard you can open in a browser.

## Repository layout

| Path | Description |
|------|-------------|
| `notebooks/data-pipeline.ipynb` | End-to-end pipeline: environment setup, Spark, external APIs, and MongoDB export. |
| `web/keyword-dashboard.html` | Standalone dashboard UI for exploring keyword-centric event windows. |

## Prerequisites

- Python 3 with Jupyter
- Java 17 (for Spark)
- PySpark and related drivers as used in the notebook
- MongoDB on `localhost:27017` (or adjust connection strings in the notebook)

The notebook uses the MongoDB database name `signal_bridge` and collection `news_c1` by default. Change `MONGO_DB` and collection variables if your deployment uses different names.

## Quick start

1. Open `notebooks/data-pipeline.ipynb` in Jupyter or VS Code and run cells from the top, updating paths (for example `JAVA_HOME`) for your machine.
2. Open `web/keyword-dashboard.html` in a browser for the dashboard experience.

## License

Add a license file if you plan to publish this repository publicly.
