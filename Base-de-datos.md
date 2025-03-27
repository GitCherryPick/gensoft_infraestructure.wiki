# Ubicación:
Cada tabla debe tener una clase respectiva en la carpeta models.

# Convenciones de nombres
* TABLAS: Usar los mismos nombres especificados en el modelo de la BD 
* COLUMNAS: snake_case
* CLASES: CamelCase
* RELACIONES: Utilizar sufijo "`_rel`" como nombre de variable en backrefs o back_populates.

### Uso de `back_populates` o `backrefs`?
Si se usa `back_populates`, ambas clases relacionadas deben especificarse.
Si se usa `backrefs`, es suficiente con una clase.

### Si existen valores de entradas predefinidos:
Usar la clase Enum con los respectivos valores.