---
title: "Ejercicio 2 - Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso una actualización sencilla suele requerir cambios en varios archivos y ejecutar pruebas. El flujo habitual de desarrollo implica localizar los archivos pertinentes, hacer cambios, ejecutar pruebas, depurar, averiguar qué archivo se ha pasado por alto y volver a modificarlo.

Para eso sirve el modo de agente de Copilot.

El modo de agente trabaja con mayor autonomía en el IDE. Explora la estructura del proyecto, realiza cambios coordinados, ejecuta tareas como las pruebas y corrige los errores que detecta. Vamos a usarlo para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE y permite iterar rápidamente; el agente en la nube trabaja de forma asíncrona como un compañero de equipo y se comunica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- dejar que el modo de agente explore el proyecto, localice los archivos pertinentes y haga cambios coordinados.
- implementar funcionalidad en la interfaz y la capa de datos.
- revisar los cambios y las pruebas que genere Copilot antes de integrarlos.

## Escenario

El catálogo de juegos crece y quieres que los usuarios puedan filtrar por categoría y editorial. En el ejercicio anterior añadiste una función auxiliar de editoriales; ahora completarás el resto de los cambios en la capa de datos, la interfaz y las pruebas con el modo de agente.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio para conocer sus funciones actuales.

Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática para desarrolladores. Permite mostrar juegos y sus detalles. El sitio es una única aplicación Astro que genera HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Las funciones reutilizables de acceso a datos están en `src/lib/`, y la interactividad se añade con pequeños elementos `<script>` de Astro que usan las API estándar del DOM.

### Inicia el sitio

Para facilitar la ejecución del sitio, hay una tarea `npm run dev` que inicia el servidor de desarrollo de Astro.

1. Vuelve a tu codespace. Deberías estar en `main` después del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, aparecerá un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo que te ofrece abrir `http://localhost:4321` en un navegador, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona `http://localhost:4321` en el terminal para abrir el sitio.

> [!NOTE]
> En un codespace, el enlace local se redirige automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado a tu codespace, que ahora aloja el servidor web.

### Explora el sitio

Las funciones principales del sitio son:

- **Página principal**: muestra los juegos de mesa, sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: muestra más información al seleccionar un juego, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar, vuelve a tu codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación. El modo y el modelo varían entre ejercicios; se indicarán cuando sean relevantes.

La primera versión del sitio funciona, pero queremos añadir funciones. Empieza por revisar el backlog. La plantilla del proyecto ya creó incidencias; pide a Copilot que te las muestre.

1. Selecciona **Agent** en el selector de agentes de la vista Chat. El agente planifica e implementa cambios en varios archivos, ejecuta comandos del terminal y utiliza herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Este taller no expresa preferencia por un modelo concreto. Utilizamos Claude Sonnet 4.5 al prepararlo para que las sugerencias sean más coherentes, pero las salidas pueden variar porque los modelos de lenguaje son probabilísticos. Es normal.

> [!NOTE]
> Copilot puede utilizar un comando MCP distinto debido a su naturaleza probabilística, pero debería poder completar la tarea.

3. Envía a Copilot este prompt para consultar el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que muestra las incidencias.
5. Revisa la lista generada.

Copilot también habrá priorizado las tareas según su utilidad para el usuario.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que le proporcionará contexto. Utilizarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funcionalidad al sitio.

1. En tu codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa la orientación, que incluye:
   - una descripción de la arquitectura.
   - principios de diseño de componentes, facilidad de prueba y accesibilidad.
   - enlaces a instrucciones para distintos tipos de archivo, incluidos Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones y permiten reutilizar y dividir el contenido en conjuntos más manejables.

## Implementa los filtros

Para completar el filtrado hay que:

- añadir o perfeccionar la lógica de filtrado en la capa de datos (`src/lib/`).
- añadir o actualizar las pruebas.
- actualizar la página de juegos para incorporar la interfaz de filtrado.

También hay que ejecutar y superar las pruebas antes de integrar los cambios. El modo de agente puede encargarse de estas tareas.

1. Continúa en la conversación actual o selecciona **New Chat** para iniciar otra.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Ejemplo de selección de las instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que sigue seleccionado **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad de la incidencia correspondiente:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos pertinentes, incluidos los de la capa de datos, la interfaz y las pruebas. Después, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar unos minutos en explorar, modificar archivos y ejecutar pruebas. Mientras trabaja, puede que aparezcan los botones **Keep** y **Undo** en el editor. No es necesario seleccionarlos hasta que termine.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot Chat solicita permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede que haya pausas o que algunas pruebas fallen mientras Copilot itera entre la generación de código y las pruebas.

   ![Sesión de Copilot Chat con los cambios propuestos](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examina el código generado en busca de problemas.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador donde se está ejecutando el sitio y prueba los filtros.
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y pasos siguientes

¡Enhorabuena! Has utilizado el modo de agente de GitHub Copilot para añadir funciones al sitio de Tailspin Toys. Has aprendido a:

- implementar funciones en la interfaz y la capa de datos.
- explorar el proyecto, localizar archivos y coordinar cambios.
- revisar los cambios y las pruebas antes de integrarlos.

A continuación, [probarás la funcionalidad con Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementa la paginación

Al crecer la lista de juegos, puede que necesites añadir paginación. Usa lo aprendido para pedir a Copilot que la implemente. Ten en cuenta las prácticas existentes y los archivos de instrucciones, decide si el usuario podrá elegir el tamaño de página y proporciona a Copilot el contexto necesario. Puede que tengas que iterar y aclarar la petición; forma parte del flujo normal de trabajo.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
