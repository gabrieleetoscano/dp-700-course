# 03 · Tu primer notebook en Microsoft Fabric

Tercer episodio del curso DP-700 en español: qué es un notebook, cómo funciona la sesión de Spark y cómo leer un CSV con PySpark, limpiarlo, guardarlo como tabla Delta y consultarlo con Spark SQL.

🎥 **Canal:** https://www.youtube.com/@DeHechoCiencia

## En esta carpeta

| Archivo | Qué es |
|---|---|
| [practica-guiada.md](practica-guiada.md) | Crea tu primer notebook, conéctale el lakehouse del episodio anterior, lee el CSV de accidentes de tráfico de Madrid con PySpark, guárdalo como tabla Delta y consúltalo con `%%sql`. 9 pasos. |
| [preguntas.md](preguntas.md) | 7 preguntas tipo examen sobre el vídeo, en el mismo orden. |
| [soluciones.md](soluciones.md) | Las respuestas, explicadas. Míralas después de contestar. |

## Qué se ve en el vídeo

- Qué es un notebook: celdas de código y el resultado justo debajo
- Apache Spark, el motor de los notebooks, y la sesión de Spark con los starter pools
- Los lenguajes: PySpark por defecto, Spark SQL, Scala y SparkR en el mismo notebook
- Crear un notebook y conectarle un lakehouse
- Leer un CSV con PySpark: header, separador y encoding
- display, printSchema y count
- Guardar una tabla Delta con overwrite y saveAsTable
- Consultarla con Spark SQL gracias al comando mágico `%%sql`, y verla en el SQL analytics endpoint

## Datos

[Accidentes de tráfico de la ciudad de Madrid](https://datos.gob.es/es/catalogo/l01280796-accidentes-de-trafico-de-la-ciudad-de-madrid), Ayuntamiento de Madrid, licencia CC BY 4.0.

## Enlaces oficiales

- [Desarrollar, ejecutar y administrar notebooks de Microsoft Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/author-execute-notebook)
- [Cómo usar los notebooks de Microsoft Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/how-to-use-notebook)
- [Cargar datos en el lakehouse con un notebook](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-notebook-load-data)
- [Proceso de Apache Spark en Microsoft Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/spark-compute)
- [Lakehouse y tablas Delta Lake](https://learn.microsoft.com/es-es/fabric/data-engineering/lakehouse-and-delta-tables)

¿Algo no te sale? Pregúntalo en los comentarios del vídeo.

← [Volver al curso DP-700](../README.md)
