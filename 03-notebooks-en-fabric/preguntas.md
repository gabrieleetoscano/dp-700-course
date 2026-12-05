# Preguntas tipo examen — DP-700 #3

Siete preguntas sobre lo que hemos visto en el vídeo, en el mismo orden. No son preguntas del DP-700, pero están inspiradas en su estilo. Contéstalas todas antes de mirar las [soluciones](soluciones.md): si aciertas cinco o más, estás listo para el siguiente episodio.

**1 · Ejecutas la primera celda de un notebook en un área de trabajo con el starter pool por defecto, sin bibliotecas extra. Según Microsoft, ¿cuánto suele tardar en arrancar la sesión?**

- A) Entre 5 y 10 segundos.
- B) Unos 30 minutos.
- C) Nada: la sesión de Spark se ejecuta en tu PC.
- D) Siempre entre 2 y 5 minutos.

**2 · ¿Cuál es el lenguaje por defecto de un notebook de Spark en Fabric?**

- A) T-SQL.
- B) Scala.
- C) PySpark.
- D) KQL.

**3 · Tienes un notebook de PySpark con un lakehouse conectado como predeterminado, y en la carpeta `Files/ventas` hay un CSV. ¿Cuál es la forma más sencilla de indicar su ubicación al leerlo?**

- A) La ruta relativa, que empieza por `Files/`.
- B) La ruta de tu PC donde descargaste el archivo.
- C) La URL del portal de Fabric que ves en el navegador.
- D) No se puede: primero hay que convertirlo en tabla.

**4 · Lees un CSV con `spark.read.csv(ruta)` sin ninguna opción, y las columnas se llaman `_c0`, `_c1`, `_c2`… ¿Qué te falta?**

- A) La opción `header` a verdadero.
- B) La opción `sep` con el separador.
- C) La opción `encoding` a `"UTF-8"`.
- D) Guardar antes el archivo como tabla.

**5 · En un notebook de Fabric ejecutas `df.write.saveAsTable("ventas")` sin indicar ningún formato. ¿En qué formato se guarda la tabla?**

- A) CSV.
- B) JSON.
- C) Delta.
- D) El mismo formato que el archivo de origen.

**6 · Tu tabla ya existe y quieres volver a cargarla entera, sin que las filas se dupliquen. ¿Qué modo de escritura usas con `saveAsTable`?**

- A) `append`.
- B) `overwrite`.
- C) `ignore`.
- D) Ninguno: hay que borrar la tabla a mano antes.

**7 · El lenguaje de tu notebook es PySpark y quieres ejecutar una consulta de Spark SQL en una celda. ¿Qué haces?**

- A) Crear otro notebook con Spark SQL como lenguaje.
- B) Escribir `%%sql` en la primera línea de la celda.
- C) Abrir el SQL analytics endpoint.
- D) Cambiar el lakehouse predeterminado.
