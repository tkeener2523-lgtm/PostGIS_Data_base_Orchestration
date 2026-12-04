# PostGIS Database Orchestration

**Student:** Tucker Keener
**Course:** GIST 604B – Open Source GIS
**Module:** Module 4: PostGIS Database Orchestration
**University of Arizona**

## Project Description
This project establishes a containerized PostgreSQL and PostGIS spatial database environment using Docker. It details the end-to-end workflow of configuring database connections, creating spatial databases, downloading workshop datasets, and batch-importing complex vector shapefiles into PostGIS using command-line tools.

## Tools and Technologies
- PostgreSQL
- PostGIS

## What I Did
- Set up PostGIS enabled with PostgreSQL database using docker
- Imported spatial datasets into databases
- Wrote SQL queries
- Performed geometry operations

## How to View / Run
1. Open the assignment repository in a GitHub Codespace or clone it locally.
2. Open a terminal and start the database container:
    docker compose up -d
3. Open the PostgreSQL Explorer in VS Code, connect to the database instance using the local credentials (localhost, user: postgres, password: postgres),       and access the nyc database.
4. Execute SQL queries or spatial functions against the imported tables (public.nyc_neighborhoods, public.nyc_census_blocks,                                    public.nyc_streets,public.nyc_subway_stations).

## Repository Structure
data/ — Houses local directory structures and downloaded spatial datasets (data/nyc/).
docker-compose.yml — Container orchestration configuration for the PostgreSQL/PostGIS database service.


    .
    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   └── Dockerfile
    ├── sql/
    │   ├── 01_basic_sql_queries.sql
    │   ├── 02_geometry_queries.sql
    │   ├── 03_spatial_relationships.sql
    │   └── 04_spatial_joins.sql
    ├── demos/
    │   ├── demo_aggregation_queries.sql
    │   ├── demo_basic_queries.sql
    │   ├── demo_filtering_queries.sql
    │   └── demo_postgis_queries.sql
    └── docker-compose.yml

