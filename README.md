# falapovo-back

Nescessário ter o NodeJS instalado para rodar o servidor

# CONFIGURAÇÕES BANCO DE DADOS

docker run --name falapovo-mobile
  -e POSTGRES_USER=postgres
  -e POSTGRES_PASSWORD=123456
  -e POSTGRES_DB=falapovo_db
  -p 5434:5432
  -v falapovo-mobile_pgdata:/var/lib/postgresql/data
  -d postgres