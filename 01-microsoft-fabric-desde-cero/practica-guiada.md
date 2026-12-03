# Práctica guiada — Tu cuenta de Fabric, paso a paso

Esta es la guía que prometí en el vídeo: cómo conseguir una cuenta y activar la prueba gratuita de Fabric para seguir el curso. No hay que escribir código.

Cada paso tiene un **Hecho cuando**. Si no puedes marcarlo, no sigas: apunta qué te ha salido y pregúntalo en los comentarios del vídeo.

**Sobre los nombres de los botones.** Están en inglés, como en la documentación oficial de Microsoft. Si tienes la interfaz en español, el botón está en el mismo sitio con el nombre traducido.

## 1 · Elige tu camino

Con un correo personal (Outlook, Gmail, Yahoo y similares) no puedes entrar directamente en Fabric. Hay dos caminos:

- **Tienes cuenta de trabajo o de estudiante:** úsala y salta al paso 4.
- **Solo tienes un correo personal:** sigue los pasos 2 y 3. Es la vía que documenta Microsoft: creas una cuenta gratuita de Azure y, dentro, un usuario con el que entras en Fabric.

**Hecho cuando** sabes cuál de los dos caminos es el tuyo.

## 2 · Crear una cuenta gratuita de Azure

Necesitas tu correo personal y un teléfono. Durante el registro, Azure puede pedirte un número de teléfono y un método de pago para verificar tu identidad. Según Microsoft, no te cobran nada salvo que cambies tú a una suscripción de pago.

1. Ve a la [página de la cuenta gratuita de Azure](https://azure.microsoft.com/pricing/purchase-options/azure-account?icid=azurefreeaccount).
2. Selecciona **Try Azure for free**.
3. Si ya tienes cuenta de Azure, inicia sesión con ella. Si no, selecciona **Sign up** y regístrate con tu correo personal.
4. Sigue los pasos hasta el final del registro.

**Hecho cuando** puedes entrar en el portal de Azure.

## 3 · Crear tu usuario en Microsoft Entra ID

1. En el portal de Azure, busca y abre **Microsoft Entra ID**.
2. En el menú de la izquierda, despliega **Manage** y selecciona **Users**.
3. Selecciona **New user** y luego **Create new user**. Crea el usuario, ponle una contraseña y termina. No hace falta asignar roles ni rellenar nada más.
4. Vuelve a **Users** y copia el nombre principal de usuario (UPN) del usuario que acabas de crear. Es el nombre con el que vas a entrar en Fabric.

**Hecho cuando** tienes apuntados el UPN y la contraseña de tu usuario nuevo.

## 4 · Entrar en Fabric

1. Ve a [app.fabric.microsoft.com](https://app.fabric.microsoft.com).
2. Inicia sesión: con tu cuenta de trabajo o de estudiante si vienes del primer camino, o con el UPN y la contraseña del paso 3.
3. Si te lo pide, activa la verificación en dos pasos con la app Microsoft Authenticator. Microsoft la recomienda.

**Hecho cuando** ves la página de inicio de Fabric.

## 5 · Activar la prueba gratuita de 60 días

1. Haz clic en el icono de tu perfil, arriba a la derecha.
2. Selecciona **Free trial**.
3. Elige una región para tu capacidad y selecciona **Activate**.

La prueba dura 60 días y trae casi todo lo que vamos a usar en el curso. Lo que no incluye es Copilot ni los agentes de datos: para el curso no hacen falta.

**Hecho cuando** al abrir de nuevo tu perfil ves el estado de la prueba con los días que te quedan.

## 6 · Reconocer los elementos de cada carga de trabajo

En Fabric, haz clic en **New item** y recorre la lista **sin crear nada**. Busca estos elementos y apunta en qué carga de trabajo está cada uno:

- copy job, dataflow Gen2 y pipeline
- lakehouse y notebook
- warehouse
- eventstream y eventhouse

Al lado de cada uno, escribe en una frase para qué sirve. Luego marca cuáles entran en el DP-700 y qué carga de trabajo es del PL-300.

**Hecho cuando** sabes decir, sin mirar, qué usarías para copiar datos, para transformarlos sin código, para orquestar varios pasos, para escribir con SQL y para datos en tiempo real.

---

Fuentes: [Start a Microsoft Fabric free trial with a personal email](https://learn.microsoft.com/es-es/fabric/fundamentals/free-trial-account-personal-email) · [Create a user in Microsoft Entra ID](https://learn.microsoft.com/es-es/entra/fundamentals/how-to-create-delete-users#create-a-new-user) · [Microsoft Fabric trial capacity](https://learn.microsoft.com/es-es/fabric/fundamentals/fabric-trial) · [What is Microsoft Fabric?](https://learn.microsoft.com/es-es/fabric/fundamentals/microsoft-fabric-overview). Comprobado en la documentación oficial el 30/11/2026.

Siguiente: pon a prueba lo que has visto con las [preguntas tipo examen](preguntas.md).
