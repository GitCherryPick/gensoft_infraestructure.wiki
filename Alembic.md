## Alembic

ALEMBIC nos ayudara en migraciones.

Las migraciones son necesarias cuando existen cambios en la base de datos para ello será necesario ejecutar:

`alembic init alembic`  --> para cada microservicio si es que no se ha creado anteriormente

`alembic revision --autogenerate -m "Fix migration"`  --> para generar la migracion

` alembic upgrade head`  --> para aplicar la migracion