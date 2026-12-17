# Identificadores persistentes, APIs y OAI-PMH

Práctica de la asignatura *El Ciclo de Vida de los Datos* (Máster en Ciencia de Datos, Universidad de Cantabria, curso 2026-2027).

Autor: Sergio Iglesias López (GitHub `sergioiglesias1`)

## Contenido

| Ruta | Qué es |
|---|---|
| `iglesias_sergioiglesias1_apis_oai.ipynb` | Notebook con la parte guiada (bloques A a D), los cuatro ejercicios con sus salidas e interpretaciones y la declaración de uso de IA |
| `evidencias/` | Respuestas guardadas (JSON, XML, CSV y parquet) y su ficha de origen `*.origen.json`, con la URL pedida, la URL final, el estado HTTP, el tipo de contenido, los saltos y el instante UTC de recuperación |
| `salidas/` | CSV de Iris descargado de Zenodo en el bloque C |

Las evidencias usan una clave distinta por ejercicio y operación:

| Prefijo | Ejercicio |
|---|---|
| `ej1_` | Inventario de identificadores (DOI de dataset, software y artículo, ORCID, Handle y ROR) |
| `ej2_` | Comparación de los repositorios OAI-PMH de DIGITAL.CSIC y HAL |
| `ej3_` | Un mismo dataset de Zenodo (16912309) por REST y por OAI-PMH |
| `ej4_` | API de GBIF, con tres operaciones |

## Ejecución

El notebook necesita Python 3 con `requests`, `pandas` y `pyarrow` (para guardar los parquet del ejercicio 2).

```bash
pip install -r requirements.txt
jupyter notebook iglesias_sergioiglesias1_apis_oai.ipynb
```

Las consultas se hacen en vivo contra servicios públicos, así que al volver a ejecutarlo pueden cambiar algunos resultados y se sobrescriben las evidencias. Las salidas guardadas en el notebook y los ficheros de `evidencias/` corresponden a la ejecución del 10 de diciembre de 2026.
