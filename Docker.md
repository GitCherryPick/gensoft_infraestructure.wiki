Este repositorio podria considerarse el backend principal, contiene docker-compose para manejar los containers de manera simple.

Ejecuta lo siguiente:
`docker compose up`

En Docker Desktop/Container -> Por el momento obtendrias algo similar a :
![image](https://github.com/user-attachments/assets/4b960335-a46e-4729-a575-ddebea5cab59)

# Cuando eliminar imagenes - contenedores?

Si hacemos cambios en Dockerfile, si es necesario eliminar las imagenes y ejecutar `docker compose up --build`.

Si hacemos cambios en la estructura o codigo, deberia ser suficiente con el comando anterior pero tambien podemos asegurarnos eliminando los contenedores.