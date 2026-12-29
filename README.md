# MongoDB with Python

Python examples for storing and querying structured data with MongoDB.

## Implemented capabilities

- Implemented Python-based storage and querying of structured records using MongoDB.
- Included admission data and notebook-based database operations.

## Architecture / workflow

```text
Admission data → Python client → MongoDB → query results
```

## Advantages and trade-offs

Flexible document storage supports changing record structures. Use a disposable database for local exercises.

## Repository structure

`mongo.py` — Python example; `working with mongo DB.ipynb` — notebook; `Admission_Prediction.csv` — sample data.

## Installation and usage

Install MongoDB or configure an accessible instance, then install PyMongo. Review the connection settings in `mongo.py` before running it.
