# Preguntas tipo examen — DP-700 #2

Nueve preguntas sobre lo que hemos visto en el vídeo, en el mismo orden. No son preguntas del DP-700, pero están inspiradas en su estilo. Contéstalas todas antes de mirar las [soluciones](soluciones.md): si aciertas siete o más, estás listo para el siguiente episodio.

**1 · ¿Qué es un lakehouse en Microsoft Fabric?**

- A) Una carpeta donde solo se guardan archivos, sin tablas.
- B) Un elemento que combina la escalabilidad de un data lake con las capacidades de consulta de un warehouse, con datos gestionados con Delta Lake y analizados con Spark y SQL.
- C) Un tipo de informe de Power BI.
- D) Una base de datos KQL para datos en tiempo real.

**2 · ¿Qué es una capacidad de Fabric?**

- A) El área de trabajo donde colaboras con tu equipo.
- B) Un conjunto de recursos de cálculo de tu organización; su tamaño decide cuánta potencia tienes.
- C) Una licencia de Power BI.
- D) La carpeta del lakehouse donde se guardan los archivos.

**3 · Un usuario tiene licencia Premium por usuario y ninguna capacidad de Fabric asignada. ¿Puede crear un lakehouse?**

- A) Sí, PPU incluye todas las funciones de Fabric.
- B) Sí, pero solo en Mi área de trabajo.
- C) No, PPU no aprovisiona una capacidad de Fabric.
- D) Sí, si antes publica un informe.

**4 · Una compañera con licencia Free y el rol de visor (Viewer) quiere ver un informe de Power BI de tu área de trabajo. ¿En qué caso puede?**

- A) Siempre: la licencia Free basta en cualquier área.
- B) Si el área está en una capacidad F64 o mayor, en una capacidad Premium o en la prueba de Fabric.
- C) Solo si el área está en una F2.
- D) Nunca: para ver informes hace falta siempre Premium por usuario.

**5 · Tienes imágenes y un JSON que no son tablas Delta. ¿En qué carpeta del lakehouse van?**

- A) Tables.
- B) Files.
- C) En el SQL analytics endpoint.
- D) En Mi área de trabajo.

**6 · ¿De qué está hecha una tabla Delta?**

- A) De archivos de Excel.
- B) De archivos Parquet y un registro de transacciones.
- C) De un CSV y un índice.
- D) Solo de archivos JSON.

**7 · Creas un lakehouse. ¿Qué genera Fabric automáticamente con él?**

- A) Un warehouse.
- B) Un SQL analytics endpoint.
- C) Un eventhouse.
- D) Una pipeline de datos.

**8 · Un analista quiere borrar unas filas de una tabla del lakehouse con un DELETE desde el SQL analytics endpoint. ¿Qué pasa?**

- A) Funciona.
- B) No puede: el endpoint es de solo lectura para los datos, y para modificarlos se usa Spark.
- C) Funciona solo con el rol Admin.
- D) Funciona si antes crea una vista.

**9 · Subes un CSV a la carpeta Files de un lakehouse y quieres consultarlo con T-SQL desde el SQL analytics endpoint. ¿Qué haces?**

- A) Nada, el endpoint lee todos los archivos de Files.
- B) Lo cargas como tabla Delta en Tables.
- C) Le cambias la extensión a .parquet.
- D) Creas un modelo semántico.

← [Volver al episodio](README.md)
