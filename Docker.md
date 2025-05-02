Este repositorio podria considerarse el backend principal, contiene docker-compose para manejar los containers de manera simple.

Ejecuta lo siguiente la primera vez:
`docker compose up`

Ejecuta lo siguiente cada que realices un cambio en el codigo:
`docker compose up --build`
si deseas que se ejecute en segundo plano: `docker compose up --build -d`

En Docker Desktop/Container -> Por el momento obtendrias algo similar a :
![image](https://github.com/user-attachments/assets/4b960335-a46e-4729-a575-ddebea5cab59)

# Cuando eliminar imagenes - contenedores?

Si hacemos cambios en Dockerfile, si es necesario eliminar las imagenes y ejecutar `docker compose up --build`.

Si hacemos cambios en la estructura o codigo, deberia ser suficiente con el comando anterior pero tambien podemos asegurarnos eliminando los contenedores.