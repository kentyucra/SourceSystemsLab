# Lab 1: Sakila Database Setup

This lab uses a Dockerized MySQL database populated with the Sakila sample dataset. This database is intended to be used by the Python notebooks within this folder.

## Setup Instructions

1. **Start the database:**
   Open your terminal in this folder (`lab1`) and run:
   ```bash
   docker-compose up -d
   ```

2. **Wait for initialization:**
   The database container will automatically run the schema and data scripts located in `sakila-db/`. The initial data load might take a minute. You can check the health status with:
   ```bash
   docker-compose ps
   ```

## Connection Details for Python Notebooks

Use the following parameters to connect your SQLAlchemy or `mysql-connector` engine:

- **Host:** `localhost`
- **Port:** `3306`
- **User:** `root`
- **Password:** `password`
- **Database:** `sakila`

## Stopping the Database
When you are finished, you can stop the container by running `docker-compose down`.