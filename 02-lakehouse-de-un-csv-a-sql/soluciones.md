# Soluciones — DP-700 #2

Las respuestas a las [preguntas tipo examen](preguntas.md).

**1 · B.** Es la definición de Microsoft Learn. La A describe solo la parte de data lake. La C es un elemento de Power BI. La D describe una base de datos KQL, que es otro elemento de Fabric.

**2 · B.** Según Microsoft, una capacidad es un conjunto de recursos asignado a Fabric, y su tamaño determina la potencia de cálculo disponible; se mide en unidades de capacidad (CU) y los tamaños se llaman F2, F4, F8… El área de trabajo (A) vive en una capacidad, pero no es la capacidad. Una licencia (C) es por persona. Files (D) es una carpeta del lakehouse.

**3 · C.** En palabras de Microsoft, PPU no aprovisiona una capacidad de Fabric; para elementos que no son de Power BI, como un lakehouse, hace falta una capacidad F o una prueba. La A confunde las funciones Premium de Power BI con Fabric. La B y la D no cambian el requisito de capacidad.

**4 · B.** Microsoft dice que, con el rol de visor, un usuario con licencia Free puede ver contenido de Power BI si el área está en una F64 o mayor, en una capacidad Premium o en la prueba de Fabric. En una capacidad F más pequeña, cada persona necesita Pro, Premium por usuario o una prueba individual: por eso la A y la C son falsas. La D también, porque en esas capacidades basta la licencia Free.

**5 · B.** Files es para archivos tal como llegan o que no están en formato Delta. Tables (A) es para tablas Delta. El endpoint (C) no es una carpeta: es la forma de consultar con T-SQL. Mi área de trabajo (D) es un área, no una carpeta del lakehouse.

**6 · B.** Según Microsoft, Delta Lake combina archivos Parquet, un formato por columnas, y un registro de transacciones que anota los cambios. No son archivos de Excel (A), ni un CSV con índice (C), ni JSON (D).

**7 · B.** Al crear un lakehouse, Fabric genera automáticamente su SQL analytics endpoint. Un warehouse (A), un eventhouse (C) o una pipeline (D) son elementos distintos que se crean aparte.

**8 · B.** El endpoint permite SELECT y crear vistas, pero no insertar, actualizar ni borrar datos; para eso Microsoft remite a Spark. Ningún rol cambia eso (C), y una vista (D) sirve para consultar, no para borrar.

**9 · B.** El SQL analytics endpoint solo ve tablas Delta de la carpeta Tables; Microsoft dice que Parquet, CSV y otros formatos no se pueden consultar por el endpoint. Por eso la A es falsa. Cambiar la extensión (C) no convierte el archivo, y aunque fuera Parquet tampoco aparecería. Un modelo semántico (D) es para Power BI y no hace que el endpoint vea el archivo.

## Fuentes (consultadas el 21/11/2026)

- [Microsoft Learn — What is a lakehouse in Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)
- [Microsoft Learn — Create a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/create-lakehouse)
- [Microsoft Learn — Load to Delta Lake tables](https://learn.microsoft.com/en-us/fabric/data-engineering/load-to-tables)
- [Microsoft Learn — SQL analytics endpoint of a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint)
- [Microsoft Learn — Delta Lake in Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/delta-lake-overview)
- [Microsoft Learn — Microsoft Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)

← [Volver al episodio](README.md)
