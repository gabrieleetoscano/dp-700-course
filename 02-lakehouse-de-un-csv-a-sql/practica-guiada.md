# Práctica guiada — Tu primer lakehouse, de un CSV a SQL

Los pasos siguen el vídeo del episodio 2: mismos menús y mismo orden.

Crear tu primer lakehouse en Microsoft Fabric, subir el CSV de accidentes de tráfico de Madrid, convertirlo en tabla Delta y consultarlo con SQL.

## Antes de empezar

- **La cuenta del primer episodio**, con la prueba de Fabric activada y el área de trabajo `dp700-curso` creada en la capacidad de prueba. Si todavía no la tienes, haz primero la práctica del primer episodio.
- **Nunca el tenant de tu trabajo** para practicar.
- **Unos 25 minutos.**
- Los nombres de botones y menús van en **negrita** y como los escribe la documentación de Microsoft, en inglés. Con el portal en español los verás traducidos en el mismo sitio.

## 1 · Descarga el CSV y mira su separador

Descarga el CSV de 2025 del conjunto «Accidentes de tráfico de la ciudad de Madrid» (enlace en las Fuentes). Se llama `accidentes_trafico_policia_2025.csv`. Licencia CC BY 4.0: si publicas algo con él, cita al Ayuntamiento de Madrid. \[Fuente: datos.gob.es\]

Ábrelo con el Bloc de notas y mira solo la primera línea: son los nombres de las columnas, separados por un carácter.

**Hecho cuando** has visto que las columnas van separadas por punto y coma (`;`), como en el vídeo (lo necesitas en el paso 5), y tienes apuntado cómo se llama la columna del número de expediente.

## 2 · Comprueba dónde vas a trabajar

Abre **Workspaces** → `dp700-curso` → **Workspace settings**, en la sección donde se elige el tipo de área de trabajo (en material antiguo, «license mode»).

**Hecho cuando** ves que el tipo es **Fabric Trial**. Sin una capacidad de prueba o de pago, Microsoft dice que no aparece la opción de crear un lakehouse. \[Fuentes: Fabric licenses; Create a lakehouse\]

*No cambies nada en esta pantalla:* la configuración del área tiene su propio episodio.

## 3 · Crea el lakehouse

En `dp700-curso`: **New item** → busca **Lakehouse** → **Lakehouse**. Nombre: `accidentes_madrid`. Deja la casilla **Lakehouse schemas** como viene (marcada por defecto) y selecciona **Create**. \[Fuente: Create a lakehouse\]

Reglas del nombre: empieza por una letra; después solo letras, números y guiones bajos; sin espacios; máximo 123 caracteres. Hace falta rol Contributor o superior en el área.

**Hecho cuando** se abre el explorador del lakehouse con las carpetas **Files** y **Tables**, y en el área de trabajo ves también el **SQL analytics endpoint** con el mismo nombre. \[Fuentes: Create a lakehouse; SQL analytics endpoint\]

## 4 · Sube el archivo a Files

En los tres puntos (**...**) de **Files**: **Upload** → **Upload files** → elige el CSV. \[Fuente: Load a CSV into a lakehouse as a Delta table\]

*Si el nombre del archivo tuviera caracteres especiales,* Microsoft dice que hay que renombrarlo antes de cargarlo. El nuestro no tiene.

**Hecho cuando** ves el CSV dentro de **Files**. Si abres **Tables**, todavía no hay nada: el archivo solo está en Files.

## 5 · Conviértelo en tabla Delta

En los tres puntos (**...**) del CSV: **Load to tables** → **New table**. En el diálogo:

- **New table name:** déjalo como lo propone Fabric a partir del nombre del archivo, `accidentes_trafico_policia_2025`, como en el vídeo. Solo admite caracteres alfanuméricos y guiones bajos, sin espacios ni guiones.
- **Column header:** marcado, porque la primera fila son los nombres de las columnas. Si no lo marcas, las columnas se llaman `_c0`, `_c1`, `_c2`…
- **Separator:** punto y coma (`;`), el que viste en el paso 1.

Después, **Load**. \[Fuentes: Load to Delta Lake tables; Load a CSV into a lakehouse\]

**Hecho cuando** la tabla `accidentes_trafico_policia_2025` aparece en **Tables**.

*Si la carga falla por los nombres de columna:* Microsoft dice que los caracteres no válidos se sustituyen por guiones bajos y que, si no sale un nombre válido, la carga falla. Desde aquí no se pueden cambiar los nombres ni los tipos; para eso Microsoft remite a un notebook, que es el episodio siguiente. \[Fuente: Load to Delta Lake tables\]

## 6 · Revisa la tabla

Despliega la tabla en el explorador para ver sus columnas y tipos, y selecciónala para ver una vista previa de los datos. \[Fuente: Load a CSV into a lakehouse\]

**Hecho cuando** ves la tabla con sus columnas y sabes cómo se llama la columna del número de expediente (la necesitas en el paso 7).

## 7 · Consúltala con SQL

Cambia al **SQL analytics endpoint** con el desplegable de la parte superior derecha de la cinta del lakehouse (también puedes abrirlo desde el área de trabajo). Abre una consulta con **New SQL query**, pega esto con tus nombres y selecciona **Run**: \[Fuentes: SQL analytics endpoint; SQL query editor\]

```sql
SELECT
    COUNT(*) AS filas,
    COUNT(DISTINCT [COLUMNA_EXPEDIENTE]) AS expedientes
FROM [accidentes_trafico_policia_2025];
```

Si la tabla está dentro de un esquema, escríbela como aparece en el explorador del endpoint.

**Hecho cuando** tienes los dos números. En el vídeo salen 51.067 filas y 21.688 expedientes distintos; si el Ayuntamiento ha actualizado el archivo de 2025 después, tus cifras pueden ser algo mayores.

*Si la tabla todavía no aparece en el endpoint:* Microsoft dice que los cambios se detectan solos y que hay formas de refrescar los metadatos a mano. Espera un poco o refresca. \[Fuente: SQL analytics endpoint\]

## 8 · Comprueba lo que el endpoint no ve

En el explorador del endpoint, busca el CSV que subiste a Files.

**Hecho cuando** has comprobado que no aparece: el endpoint solo ve tablas Delta de **Tables**. \[Fuente: What is a lakehouse\]

*Opcional:* prueba un `DELETE` sobre la tabla desde el endpoint y mira el error. El endpoint es de solo lectura para los datos. \[Fuente: SQL analytics endpoint\]

## Fuentes (consultadas el 21/11/2026)

- [Microsoft Learn — What is a lakehouse in Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)
- [Microsoft Learn — Create a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/create-lakehouse)
- [Microsoft Learn — Load to Delta Lake tables](https://learn.microsoft.com/en-us/fabric/data-engineering/load-to-tables)
- [Microsoft Learn — Load a CSV into a lakehouse as a Delta table](https://learn.microsoft.com/en-us/fabric/data-engineering/get-started-csv-upload)
- [Microsoft Learn — SQL analytics endpoint of a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint)
- [Microsoft Learn — SQL query editor](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-query-editor)
- [Microsoft Learn — Microsoft Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)
- [datos.gob.es — Accidentes de tráfico de la ciudad de Madrid](https://datos.gob.es/es/catalogo/l01280796-accidentes-de-trafico-de-la-ciudad-de-madrid)
- [CSV 2025](https://datos.madrid.es/dataset/300228-0-accidentes-trafico-detalle/resource/300228-1-accidentes-trafico-detalle-csv/download/accidentes_trafico_policia_2025.csv)
- [Ayuntamiento de Madrid — Estructura del conjunto de datos desde 2019](https://datos.madrid.es/FWProjects/egob/Catalogo/Seguridad/Ficheros/Estructura_DS_Accidentes_trafico_desde_2019.pdf)


← [Volver al episodio](README.md)
