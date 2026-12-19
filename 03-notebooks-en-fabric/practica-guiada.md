# Práctica guiada — Tu primer notebook en Fabric

La práctica del vídeo, paso a paso: creas un notebook, le conectas el lakehouse del episodio anterior, lees con PySpark el CSV de los accidentes de tráfico de Madrid de 2025, limpias columnas y fechas, lo guardas como tabla Delta y lo consultas con Spark SQL.

Cada paso tiene un **Hecho cuando**. Si no puedes marcarlo, no sigas: apunta qué te ha salido y pregúntalo en los comentarios del vídeo.

**Sobre los nombres de los botones.** Están en inglés, como en la documentación oficial de Microsoft. Si tienes la interfaz en español, el botón está en el mismo sitio con el nombre traducido.

## Antes de empezar

- Tu cuenta de Fabric con la prueba gratuita activada ([episodio 1](../01-microsoft-fabric-desde-cero/)).
- El área de trabajo del curso y el lakehouse del episodio 2, con el CSV de los accidentes en **Files**.

## 1 · Crea el notebook

En tu área de trabajo: **New item** → **Notebook**. Ponle un nombre, por ejemplo `nb_accidentes`, y elige el área de trabajo del curso.

Arriba verás el lenguaje: por defecto es **PySpark (Python)**. Con la flecha puedes cambiarlo a Spark (Scala), Spark SQL o SparkR. Para esta práctica, déjalo en PySpark.

**Hecho cuando** tienes un notebook vacío con una celda de código en PySpark.

## 2 · Conecta el lakehouse

En el panel de la izquierda: **Add data items** → **From OneLake catalog** → elige el lakehouse del episodio anterior.

**Hecho cuando** en el explorador de la izquierda ves tu lakehouse con sus carpetas **Files** y **Tables**, y dentro de **Files** el CSV de los accidentes.

## 3 · Lee el CSV (celda 1)

En **Files**, abre los tres puntos (**...**) del CSV y copia la ruta relativa para Spark. Pégala en `RUTA` y ejecuta la celda:

```python
RUTA = "Files/accidentes/accidentes_trafico_policia_2025.csv"  # pega aquí tu ruta relativa

df = (spark.read
      .option("header", True)       # la primera línea son los encabezados
      .option("sep", ";")           # el separador de tu CSV
      .option("encoding", "UTF-8")  # la codificación del archivo
      .csv(RUTA))

display(df)
```

No hace falta crear la `SparkSession`: en un notebook de Fabric ya está creada y se llama `spark`.

La primera ejecución arranca la sesión de Spark. Con el starter pool suele tardar entre 5 y 10 segundos; si los starter pools de tu región están ocupados, Fabric lanza un clúster nuevo y puede tardar entre 2 y 5 minutos.

**Hecho cuando** ves la tabla con las columnas separadas y los acentos bien. Si salen todas las columnas juntas, revisa el separador; si los acentos salen rotos, revisa la codificación.

## 4 · Mira el esquema y cuenta las filas (celda 2)

```python
df.printSchema()
df.count()
```

**Hecho cuando** sabes cuántas filas tiene tu DataFrame y has visto que todas las columnas son de tipo `string`. Es lo que hay que arreglar en los pasos siguientes.

## 5 · Limpia los nombres de las columnas (celda 3)

```python
import re
import unicodedata

def limpiar(nombre):
    # quita los acentos, cambia lo que no sea letra o número por "_" y pasa a minúsculas
    sin_acentos = unicodedata.normalize("NFKD", nombre).encode("ascii", "ignore").decode("ascii")
    return re.sub(r"[^0-9a-zA-Z]+", "_", sin_acentos).strip("_").lower()

df_limpio = df.toDF(*[limpiar(c) for c in df.columns])
print(df_limpio.columns)
```

**Hecho cuando** todas las columnas están en minúsculas, sin acentos y sin espacios, y has apuntado cómo se llama ahora la columna de la fecha.

## 6 · Convierte la columna de fecha (celda 4)

```python
from pyspark.sql import functions as F

COL_FECHA = "fecha"   # el nombre de tu columna de fecha después de limpiar

df_limpio = df_limpio.withColumn(COL_FECHA, F.to_date(F.col(COL_FECHA), "dd/MM/yyyy"))
df_limpio.select(COL_FECHA).show(5)
```

La columna `fecha` deja de ser un texto y pasa a ser una fecha, con el mismo nombre. El patrón `dd/MM/yyyy` es día, mes y año: es como viene la fecha en el archivo de Madrid. Si `fecha` sale vacía (`null`) o la celda da error, mira en la celda 1 cómo viene en tu archivo, ajusta el patrón y ejecuta otra vez las celdas 3 y 4.

**Hecho cuando** `fecha` se ve como `2025-01-01` y no como `null`.

## 7 · Guárdalo como tabla Delta (celda 5)

```python
df_limpio.write.mode("overwrite").saveAsTable("accidentes_2025_limpia")
```

`overwrite` significa que, si la tabla ya existe, la sustituye. No hace falta indicar el formato: en Fabric las tablas de Spark se guardan en Delta.

**Hecho cuando**, después de refrescar el explorador, aparece `accidentes_2025_limpia` en **Tables** (dentro de su esquema, si tu lakehouse tiene esquemas).

## 8 · Consúltala con Spark SQL (celda 6)

Sin salir del notebook, en una celda nueva:

```sql
%%sql
SELECT COUNT(*) FROM accidentes_2025_limpia
```

`%%sql` es un comando mágico: cambia el lenguaje solo de esa celda. También puedes elegir Spark SQL en el desplegable del lenguaje.

**Hecho cuando** el número coincide con el `count()` del paso 4. En el vídeo salen 51.067 filas; con otra versión del archivo puede salirte otro número.

## 9 · Compruébalo desde el SQL analytics endpoint

Guarda el notebook y detén la sesión. Abre el **SQL analytics endpoint** del lakehouse, el que vimos en el episodio anterior, y despliega el esquema y **Tables**.

**Hecho cuando** ves `accidentes_2025_limpia` también desde el endpoint. Si todavía no aparece, espera un poco y refresca.

---

Fuentes, en la documentación oficial (consultadas el 05/12/2026):
[Develop, execute, and manage Microsoft Fabric notebooks](https://learn.microsoft.com/es-es/fabric/data-engineering/author-execute-notebook) ·
[How to use Microsoft Fabric notebooks](https://learn.microsoft.com/es-es/fabric/data-engineering/how-to-use-notebook) ·
[Use a notebook to load data into your lakehouse](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-notebook-load-data) ·
[Apache Spark compute in Microsoft Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/spark-compute) ·
[Lakehouse and Delta Lake tables](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-and-delta-tables) ·
[SQL analytics endpoint of a lakehouse](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-sql-analytics-endpoint) ·
[Apache Spark — CSV Files](https://spark.apache.org/docs/3.5.6/sql-data-sources-csv.html) ·
[Apache Spark — Datetime patterns](https://spark.apache.org/docs/3.5.6/sql-ref-datetime-pattern.html) ·
[Accidentes de tráfico de la ciudad de Madrid (datos.gob.es)](https://datos.gob.es/es/catalogo/l01280796-accidentes-de-trafico-de-la-ciudad-de-madrid)
