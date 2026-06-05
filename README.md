Tutorial following https://neon.com/postgresql/tutorial

branch of the main branch and commit your progress on your own branch

Run compose:

# Start the service
`docker compose up -d` or with wipe !important if you change config in docker file `docker compose up --build -d`


## Seed database 

`cd raw-data`

Optional - Remove existing db if you need`docker exec -it postgres-db dropdb -U postgres dvdrental`

Optional - Create new db if you need`docker exec -it postgres-db createdb -U postgres dvdrental`

create temp directory
`docker exec -it postgres-db mkdir -p /tmp/dump`

move the restore files
`docker cp dvdrental postgres-db:/tmp/dump/dvdrental`

go in bash in docker 
`docker exec -it postgres-db bash`

start restore
`pg_restore -U postgres -d dvdrental /tmp/dump/dvdrental`

## Stop
`docker compose down`

## Stop and remove volumes

`docker compose down -v`

## Misc

### Open shell and run commands

`docker exec -it postgres-db psql -U postgres -d postgresdb -c "SELECT version();"`
