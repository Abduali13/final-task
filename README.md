Final task

I have created main-service and report-service projects with spring intializr and dockerfiles for each of them.


I had a problem building docker compose for my project. 
Exactly, for running main-service. I have resolved this problem with creating database inside postgres container.

Here is the docker exec code:

docker exec -e PGPASSWORD='mypassword' -it postgres-db psql -U myuser -d mydatabase -c "CREATE DATABASE myuser OWNER myuser;"

