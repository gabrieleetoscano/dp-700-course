# Soluciones — DP-700 #3

Las respuestas a las [preguntas tipo examen](preguntas.md).

**1 · A.** Microsoft indica que con el starter pool, sin bibliotecas ni propiedades personalizadas, la sesión suele arrancar en 5 a 10 segundos. La B no corresponde a nada. La C es falsa: Spark se ejecuta en Fabric, no en tu PC. La D es lo que puede pasar en casos concretos, por ejemplo si los starter pools de tu región están ocupados y Fabric tiene que lanzar un clúster nuevo, pero no siempre.

**2 · C.** PySpark es el lenguaje por defecto; también se pueden usar Scala, Spark SQL y SparkR, y mezclarlos en el mismo notebook. La A es el lenguaje del warehouse y del SQL analytics endpoint. La B se puede usar, pero no es el predeterminado. La D es el lenguaje de las bases de datos KQL.

**3 · A.** El lakehouse predeterminado se monta en el notebook, y por eso basta con la ruta relativa, la que copias con **...** → copiar la ruta relativa para Spark. La B no funciona: el código se ejecuta en Spark, no en tu PC. La C es la dirección de la página, no la del archivo. La D es falsa: Spark lee el CSV directamente de Files.

**4 · A.** Sin `header`, Spark trata la primera línea como datos y pone nombres genéricos (`_c0`, `_c1`…). La B separa las columnas, pero no les da nombre. La C afecta a cómo se leen los caracteres, no a los nombres. La D no tiene sentido: precisamente estás leyendo el archivo para crear la tabla.

**5 · C.** En Fabric, el formato por defecto de las tablas de Spark es Delta. La D es la trampa: da igual el formato del origen. La A y la B no son el formato por defecto de una tabla.

**6 · B.** `overwrite` sustituye la tabla si ya existe. La A añadiría las filas a las que ya hay, y las duplicaría. La C no es la que sustituye los datos. La D no hace falta.

**7 · B.** El comando mágico `%%sql` cambia el lenguaje solo de esa celda. La A funciona, pero no hace falta. La C es otra herramienta: el endpoint usa T-SQL y es de solo lectura para los datos. La D no tiene nada que ver con el lenguaje.

---

Respuestas comprobadas en la documentación oficial: [Develop, execute, and manage Microsoft Fabric notebooks](https://learn.microsoft.com/es-es/fabric/data-engineering/author-execute-notebook) · [How to use Microsoft Fabric notebooks](https://learn.microsoft.com/es-es/fabric/data-engineering/how-to-use-notebook) · [Use a notebook to load data into your lakehouse](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-notebook-load-data) · [Apache Spark compute in Microsoft Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/spark-compute) · [Lakehouse and Delta Lake tables](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-and-delta-tables) · [Apache Spark — CSV Files](https://spark.apache.org/docs/3.5.6/sql-data-sources-csv.html)
