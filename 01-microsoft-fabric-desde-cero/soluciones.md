# Soluciones — DP-700 #1

Las respuestas a las [preguntas tipo examen](preguntas.md).

**1 · B.** Fabric es un SaaS: no instalas nada y Microsoft gestiona la infraestructura. Junta en un solo sitio herramientas que antes iban sueltas, como Data Factory, Synapse y Power BI. La A confunde el producto con la interfaz. La C describe algo donde gestionas tú los servidores. La D lo reduce a un conector, cuando Fabric trae su propio almacenamiento, OneLake.

**2 · A.** Hay exactamente un OneLake por tenant, es decir, por organización, y todas las cargas de trabajo leen y escriben en él: Microsoft lo llama «el OneDrive de los datos». La B lo confunde con algo que se crea por área de trabajo. La C es falsa: viene incluido con Fabric. La D lo confunde con una carpeta local; OneLake está en la nube.

**3 · A.** El pipeline orquesta: decide qué se ejecuta, en qué orden y cuándo, por ejemplo un copy job y luego un notebook. La B transforma datos con Power Query, pero no organiza otros procesos. La C es para datos en tiempo real. La D solo sirve para leer tablas con SQL.

**4 · B.** Cada vez que creas un lakehouse, Fabric crea solo un SQL analytics endpoint para leer sus tablas con SQL sin tocar Spark. La A es otro elemento que se crea aparte. La C es para datos en tiempo real. La D es falsa.

**5 · B.** El data warehouse funciona con T-SQL y ahí también escribes: creas tablas, cargas datos y los actualizas. La A solo sirve para leer. La C guarda bases de datos KQL. La D es para informes, no para cargar datos.

**6 · A.** El eventstream recoge, transforma y manda los eventos a su destino, y lo normal es que acaben en un eventhouse, que guarda bases de datos KQL. La B y la C no están pensadas para datos que no paran de llegar. La D usa T-SQL, no KQL.

**7 · D.** Power BI está dentro de Fabric, pero su certificación es el PL-300. Las otras tres son las cargas de trabajo en las que se centra el DP-700.

**8 · B.** 60 días. Ni la A ni la C son la duración de la prueba, y la D es falsa: caduca aunque la estés usando.

**9 · B.** Con un correo personal no te puedes registrar directamente. La vía que documenta Microsoft es crear una cuenta gratuita de Azure con ese correo, crear dentro un usuario de Microsoft Entra ID y entrar en Fabric con ese usuario para activar la prueba. Los pasos están en la [práctica guiada](practica-guiada.md).

**10 · B.** La prueba no incluye Copilot ni las experiencias de IA como los agentes de datos. Para este curso no hacen falta. Las otras tres opciones sí están en la prueba.

---

Respuestas comprobadas en la documentación oficial de Microsoft: [What is Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) · [OneLake overview](https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview) · [Data Factory end-to-end tutorial](https://learn.microsoft.com/en-ca/Fabric/data-factory/tutorial-end-to-end-introduction) · [Query and analyze lakehouse data](https://learn.microsoft.com/training/modules/get-started-lakehouses/4-explore-data-lakehouse) · [Get started with an Eventhouse](https://learn.microsoft.com/en-ca/training/modules/query-data-kql-database-microsoft-fabric/2-get-started-with-kql-queries) · [Microsoft Fabric trial capacity](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial) · [Free trial with your personal email](https://learn.microsoft.com/en-us/fabric/fundamentals/free-trial-account-personal-email)
