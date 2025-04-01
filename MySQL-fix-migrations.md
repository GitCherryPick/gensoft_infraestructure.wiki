Si tienes algunos errores con las migraciones, puede deberse a que Alembic interrumpe algunas migraciones, por lo que puede considerar como atributos repetidos, por lo tanto, acá se registrarán algunos comandos que podrían ayudar en ciertas migraciones con las que el equipo tuvo que lidiar:

### Para acceder desde la consola a nuestra base de datos
`docker exec -it gensoft_infraestructure-mysql-db-1 mysql -u root -p`
En MYSQL> `use user_db;`
`show tables;`

### Podria ser un error:
`ALTER TABLE users ADD COLUMN created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP;`

`ALTER TABLE users ADD COLUMN updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;`
