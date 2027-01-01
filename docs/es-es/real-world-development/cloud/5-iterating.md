---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funcionalidad. Le has pedido que documente el código, cree una función de juegos relacionados para que el equipo de diseño la pruebe e implemente mejoras de accesibilidad, como los modos de alto contraste y claro. Ahora revisarás los cambios y, si hace falta, enviarás comentarios para que Copilot mejore el resultado.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Hay que revisar el código generado y seguir el proceso habitual. Revisaremos las propuestas de Copilot para documentar el código, mostrar juegos relacionados y añadir funciones de accesibilidad antes de habilitar la revisión por parte del resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

El agente de Copilot trabaja de forma asíncrona y sin supervisión directa. Para mantener el trabajo seguro, se aplican ciertas restricciones:

- Copilot solo puede leer el repositorio y escribir **únicamente** en la rama que utiliza para su código.
- El agente trabaja en GitHub Actions, en un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- De forma predeterminada, el [acceso a recursos externos está limitado](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empezaremos por la primera solicitud de incorporación de cambios (PR) que ha creado el agente: la documentación del código. Para ello, usaremos la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Es posible que veas un aviso de que el firewall ha bloqueado a GitHub Copilot. Es lo esperado: Copilot tiene acceso limitado a recursos externos, incluidas las llamadas a servidores MCP externos. Si lo necesitas, puedes [personalizar o desactivar el firewall del agente en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de PR.
3. Abre la solicitud con un título parecido a **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la marca **[WIP]**. Espera a que termine. Puede tardar unos minutos.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Inspecciona el código actualizado, incluidos los comentarios TSDoc y demás documentación. El resultado exacto puede variar.

   Comprueba que haya comentarios TSDoc, que se sigan las convenciones de TypeScript y que los archivos incluyan encabezados de comentarios. Estos cambios reflejan las instrucciones personalizadas que revisaste al principio del Ejercicio 2.

6. Cuando termines la revisión, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos aparecerán en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro se superarán. Puede tardar unos minutos.

## Pide cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR, como harías con cualquier integrante del equipo, o añadir comentarios en línea al código. Copilot los verá y podrá iniciar otra sesión para resolverlos. Como el resultado es probabilístico, no podemos especificar un texto único. Por ejemplo, podrías pedirle que:

- añada al principio de cada archivo de código un comentario breve que explique su función.
- añada comentarios TSDoc a los archivos TypeScript y Astro.
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación y menciona a **@copilot**. Usa una de las ideas anteriores u otra petición relacionada con la documentación.
2. Selecciona **View Session** para observar cómo Copilot realiza los cambios. Copilot inicia otra sesión.
3. Selecciona **Back to pull request** para volver a la PR.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, verás una confirmación nueva en la PR.
5. Selecciona **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés conforme. Después, puedes marcar la PR como lista para revisión y combinarla en la rama principal.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Ahora revisa la PR que Copilot ha creado para mostrar juegos relacionados en la página de detalles.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR con un título parecido a **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Cuando termines la revisión, vuelve a **Conversation** y desplázate hacia abajo.
6. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
7. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos aparecerán en las comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro se superarán. Puede tardar unos minutos.
9. **Opcional:** cambia a esta rama en tu Codespace para probar manualmente la función de juegos relacionados. Abre el terminal y ejecuta estos comandos; sustituye `<branch-name>` por el nombre de la rama de Copilot, por ejemplo, **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función de juegos relacionados. Puedes iterar sobre ella añadiendo comentarios en la pestaña **Conversation**. Por ejemplo, puedes pedir que se ajuste el número de juegos que se muestran o que se añadan encabezados y comentarios TSDoc. Recuerda que esta incidencia se asignó **antes** de actualizar las instrucciones personalizadas.

## Revisa las funciones de accesibilidad

Por último, revisaremos las funciones implementadas por el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste que solicitaste en el Ejercicio 3 como el modo claro que pediste en el Ejercicio 4.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR con un título parecido a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la marca **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Selecciona **Files changed** para revisar el código generado.
5. Examina la implementación y presta atención a:
   - los componentes de interfaz para cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias.
   - los cambios de CSS o estilos para los modos de alto contraste y claro.
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado.
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
6. Cuando termines, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos aparecerán en las comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro se superarán. Puede tardar unos minutos.
10. **Opcional:** cambia a esta rama en tu Codespace para probar las funciones de accesibilidad. Abre el terminal y ejecuta los comandos siguientes; sustituye `<branch-name>` por el nombre de la rama creada por Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador. Confirma que funcionan y que las preferencias se conservan al volver a cargar las páginas.

El agente personalizado de accesibilidad ha guiado a Copilot para implementar estas funciones siguiendo buenas prácticas. Si encuentras algún problema o posible mejora, menciona a **@copilot** en un comentario para pedir cambios, como hiciste con las otras PR.

## Ejercicio opcional: sigue delegando

El agente en la nube es útil para delegar tareas reales del backlog mientras te ocupas de otras cosas. Practica creando incidencias y asignándolas a Copilot. Algunas ideas:

- crear un formulario de interés para patrocinadores en la página de detalles del juego.
- implementar paginación en la página de juegos.
- añadir validación de entrada y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizadas del repositorio** para conocer su efecto en el trabajo del agente.
- **Has asignado incidencias al agente de Copilot en la nube** y has observado cómo prepara el entorno, planifica y trabaja de forma asíncrona.
- **Has creado y usado un agente personalizado** para accesibilidad, con modos de alto contraste y claro.
- **Has usado la página de agentes de Copilot como panel de control** para supervisar y guiar la sesión de accesibilidad.
- **Has revisado e iterado sobre las solicitudes del agente**, mencionando a `@copilot` para pedir cambios y aprobando los flujos de trabajo.

## Repaso y pasos siguientes

Has completado el recorrido del agente en la nube. Si quieres seguir aprendiendo, estos talleres complementan lo que has practicado:

- 🖥️ **[Taller de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración con MCP en el IDE.
- 💻 **[Taller de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente de QA, Playwright MCP, Agent Merge y un puente opcional de `/delegate` al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente una incidencia de refactorización o cobertura de pruebas.
- crea un agente personalizado para otro ámbito.
- configura `copilot-setup-steps.yml` para una pila tecnológica diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de Copilot en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
