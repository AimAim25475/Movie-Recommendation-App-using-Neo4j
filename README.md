Movie Recommendation App using Neo4j
=====================================

Project Overview
----------------
This project is a Movie Recommendation Web Application built using:

- Python (FastAPI)
- Neo4j Graph Database
- Docker & Docker Compose
- HTML (Frontend)

The system allows users to:
- Add movie reviews
- Search for movie reviews
- Update and delete reviews
- Get recommendations for similar movies based on genres

The project demonstrates CRUD operations (Create, Read, Update, Delete) 
using Neo4j and Cypher Query Language in a real-world use case.

System Architecture
-------------------
Frontend (HTML)
        ↓
FastAPI (Python Backend)
        ↓
Neo4j Graph Database
        ↓
Docker Containers

Services:
- API: http://localhost:8000
- Neo4j Browser: http://localhost:7474

Technologies Used
-----------------
- Python 3.11
- FastAPI
- Uvicorn
- Neo4j
- Cypher Query Language
- Docker
- Docker Compose

Graph Data Model
----------------
Nodes:
- User
- Movie
- Review
- Genre

Relationships:
- (User)-[:WROTE]->(Review)
- (Review)-[:REVIEWS]->(Movie)
- (Movie)-[:IN_GENRE]->(Genre)

Installation Guide
------------------

1. Install Docker
Download Docker Desktop from:
https://www.docker.com/

Make sure Docker is running before proceeding.

2. Place Project Files
Ensure the following files are in the same folder:
- docker-compose.yml
- Dockerfile
- requirements.txt
- app.py
- crud.py
- db.py
- models.py
- static/index.html

3. Run the Application
Open Terminal inside the project folder and run:

docker-compose up -d

This will:
- Download Neo4j image
- Build FastAPI container
- Start both services

4. Access the Application

Web Application:
http://localhost:8000

Neo4j Browser:
http://localhost:7474

Default Login:
Username: neo4j
Password: neo4j1234

How to Use
----------

Add Movie Review:
1. Open http://localhost:8000
2. Fill in user information and movie details
3. Select genres (Ctrl/Command for multiple selection)
4. Click Submit

Search Movie:
1. Enter movie title
2. Click Search
3. View reviews and similar movie recommendations

Update Review:
1. Click Edit
2. Modify comment and rating
3. Confirm update

Delete Review:
1. Click Delete
2. Confirm deletion

Stopping the Application
------------------------
To stop containers:

docker-compose down

Database data is stored in Docker volume (neo4j_data).

Learning Objectives
-------------------
- Graph database concepts
- Cypher query language
- Backend API development with FastAPI
- Docker containerization
- Recommendation logic using graph relationships

End of README
