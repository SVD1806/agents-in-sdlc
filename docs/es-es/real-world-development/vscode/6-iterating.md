---
title: "Ejercicio 6: Itera sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisión y gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

A lo largo de este laboratorio, has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir filtros en el cliente y el servidor, el servidor MCP de Playwright para probar manualmente los cambios en un navegador y, después, un agente personalizado para implementar mejoras de accesibilidad —modos de alto contraste y claro— y has orientado la sesión en curso para ampliar el trabajo. Ahora publicarás esos cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian por incorporar IA generativa. Sigue siendo necesario revisar el trabajo que produce Copilot. Vamos a publicar los cambios de accesibilidad desde el codespace, abrir una solicitud de incorporación de cambios y revisar el diff antes de involucrar al resto del equipo.

## Publica las funciones de accesibilidad

Los modos de alto contraste y claro que implementaste con el agente personalizado de accesibilidad en el [ejercicio 4][exercise-4] y el [ejercicio 5][exercise-5] están confirmados en el codespace. Publícalos en una rama y abre una solicitud de incorporación de cambios para que el resto del equipo pueda revisarlos.

1. Vuelve al codespace.
2. Abre la vista **Source Control** en VS Code.
3. Confirma que los cambios de accesibilidad están confirmados mediante commits. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code te ofrecerá abrir la nueva rama en github.com. Acepta el aviso o ve al repositorio manualmente y selecciona **Compare & pull request** en el banner de la rama.
6. Escribe un título claro, por ejemplo, `Add high-contrast and light-mode toggles`, y una descripción breve que resuma qué has hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona la pestaña **Files changed** para revisar todo el trabajo. Presta especial atención a:
   - los componentes de interfaz para alternar entre los modos;
   - el uso del almacenamiento local para guardar las preferencias;
   - los cambios CSS o de estilo para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado;
   - el código JavaScript o TypeScript que gestiona el cambio de modo.
9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían completarse correctamente.

> [!TIP]
> ¿Quieres una segunda opinión sobre el trabajo de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele algo como «revisa esta PR para detectar otros problemas de WCAG» o «sugiere mejoras en la navegación con teclado». Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: sigue explorando en local

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se adquiere con la práctica. Puedes probar estas ideas en futuras sesiones desde VS Code:

- Añadir un formulario para que las personas que respaldan un juego expresen su interés en la página de detalles.
- Implementar paginación en la página de la lista de juegos.
- Añadir validación de entradas y gestión de errores a los asistentes de acceso a datos de `src/lib/`.
- Ampliar el alcance del agente de accesibilidad; por ejemplo, auditar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el recorrido de VS Code. En este laboratorio:

- **Has utilizado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor MCP de Playwright y dejado que Copilot use un navegador para verificar el filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has dirigido el modo de agente para coordinar cambios en varias capas.** En una sesión has añadido una función de filtrado que afecta al cliente, al servidor y a las pruebas.
- **Has usado un agente personalizado.** Has seleccionado el agente de accesibilidad en el selector de agentes y has observado cómo implementaba el modo de alto contraste en el repositorio.
- **Has gestionado y orientado una sesión de agente.** Has revisado los cambios propuestos en el editor, aceptado los que querías y ampliado la sesión con un mensaje de seguimiento para añadir el modo claro.
- **Has completado el ciclo con una solicitud de incorporación de cambios.** Has publicado tu trabajo local y lo has revisado de principio a fin como lo haría tu equipo.

## Repaso y próximos pasos

Aquí termina el recorrido obligatorio de VS Code. Puedes detenerte aquí: has completado el taller.

Si quieres ampliar tu experiencia con las capacidades de los agentes de Copilot, los otros recorridos abarcan escenarios relacionados en distintos entornos:

- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente personalizado de QA, Playwright MCP, Agent Merge y traspasos con contexto.
- ☁️ **[Recorrido del agente en la nube](../../cloud/)**: asigna incidencias al agente en la nube, supervisa las sesiones desde la página de agentes e itera de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir desarrollando lo que empezaste aquí. [awesome-copilot][awesome-copilot] es una excelente fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: Incorpora Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, desplegar un Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
