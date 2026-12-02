---
title: "Lección 3: Modos de agente: Plan y Autopilot"
description: "Explora los modos de agente: usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar y verificar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Empezamos añadiendo una función pequeña al proyecto. Sin embargo, los cambios más amplios necesitan un proceso más sólido. La aplicación GitHub Copilot está diseñada para trabajar con el flujo existente de una organización y ayudarnos a crear lo que necesitamos de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una función, comprobarás que el código es válido, verificarás que la función se comporta como esperas y, finalmente, la combinarás correctamente en el proyecto.

> [!NOTE]
> Usarás la misma sesión durante todo el flujo de trabajo de esta función. Normalmente se usarían sesiones o solicitudes de incorporación de cambios distintas para diferentes tipos de archivos, pero simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- Iniciarás una sesión de agente desde una incidencia de GitHub.
- Definirás los requisitos en el modo **Plan**.
- Implementarás la función con el modo **Autopilot**.
- Revisarás el código.
- Validarás manualmente la función en un canvas del navegador.

Mientras sigues trabajando en la función, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación MCP, crearás un agente de QA y abrirás la PR de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas que visitan el sitio necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero hay que acordar algunos detalles antes de programar, como la combinación de categorías. Usarás el modo Plan para resolver estas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Incorporar agentes de programación con IA al flujo de desarrollo no cambia sus fundamentos; de hecho, los hace aún más importantes. La mayoría de las personas desarrolladoras siguen un proceso parecido a este:

1. Abrir una incidencia registrada que describa el trabajo.
2. Crear un plan de implementación.
3. Desarrollar y revisar el código.
4. Ejecutar pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando se haya revisado el código y se completen correctamente los procesos de integración continua, combinar el código.

> [!NOTE]
> Los detalles concretos dependen del equipo y de la organización, pero la mayoría de los procesos son variaciones de los pasos anteriores.

Si sigues este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos y pasa por el mismo proceso de validación que el código escrito manualmente.

## Modos de sesión

El **modo de sesión** controla la autonomía del agente. Puedes seleccionarlo en el menú desplegable que aparece debajo del campo del mensaje y cambiarlo en cualquier momento:

- **Interactive:** tú y el agente trabajáis en equipo. El agente propone cambios y espera a que le respondas antes de continuar.
- **Plan:** el agente crea primero un plan. Lo revisas y apruebas antes de que lo ejecute.
- **Autopilot:** el agente trabaja de forma completamente autónoma: escribe código, ejecuta pruebas e itera sin esperar a que le respondas.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Inicia una sesión desde la incidencia

Antes de empezar, confirma que la PR de las valoraciones se ha combinado y que la copia local de `main` está actualizada.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio de Tailspin Toys y, después, **Issues** en la navegación superior del repositorio. Abre **Allow users to filter games by category and publisher**. Esta incidencia ya existe en la plantilla; no tienes que crear otra.
2. Selecciona **New session** y elige un **new working tree** basado en `main` actualizado.

    ![Vista de una incidencia en la aplicación GitHub Copilot con una flecha que señala el botón New session](../../../_images/app-new-session-from-issue.png)

3. Confirma que la incidencia está adjunta a la sesión y selecciona **Plan** en el selector de modo.

> [!NOTE]
> Si no se encuentra Node.js o npm, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en el terminal, pero no en la sesión, revisa la configuración de `PATH` o del gestor de versiones de la aplicación y ciérrala por completo antes de volver a abrirla. Reintenta la operación y las comprobaciones que fallaron; no vuelvas a instalar npm solo porque el agente no lo encuentra.

## Planifica la funcionalidad de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has empezado desde la incidencia, Copilot ya tiene la solicitud de funcionalidad en contexto. Envía este mensaje:

```plaintext
Build this feature.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluye filtros por categoría y editorial, controles accesibles, cambios en el acceso a datos y pruebas. Aclara cualquier comportamiento dudoso, como la combinación de varias categorías o qué ocurre cuando no hay juegos que coincidan.

El plan debe incluir lint, pruebas unitarias, pruebas de extremo a extremo y comprobaciones de tipos con las herramientas existentes del proyecto. Limítalo a implementar y probar el filtrado; crearás la PR después de completar el flujo de calidad. Pide los cambios necesarios antes de aprobar el plan y guarda el enlace de la incidencia y las aclaraciones acordadas para validarlos más adelante.

## Aprueba explícitamente Autopilot

Cuando estés conforme con el plan, selecciona **Approve and implement this plan** o la opción equivalente de tu versión. Comprueba el modo activo; no des por hecho que la aprobación cambia automáticamente el modo. Confirma que el indicador muestra **Autopilot**.

Copilot empezará a implementar la función. Seguirá el plan acordado, generará código y ejecutará pruebas de forma iterativa.

> [!NOTE]
> Al aprobar el plan, la implementación puede empezar inmediatamente, así que revísalo primero. Si Copilot informa de dependencias ausentes o conflictos de puertos, resuelve el problema de configuración antes de dar por completas las comprobaciones. Detén solo los servidores que hayas iniciado tú.

## Revisa y verifica la implementación

Una vez generado el código, revísalo antes de combinarlo, como harías con cualquier otro cambio. También ejecutaremos el sitio para comprobar que todo funciona.

1. Abre **Changes** e inspecciona la implementación del filtrado y las pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de categorías y editoriales. Comprueba que los cambios siguen las instrucciones existentes del repositorio.
3. Revisa los resultados de lint, las pruebas unitarias y de extremo a extremo y la comprobación de tipos. Una comprobación omitida no cuenta como superada.
4. Resuelve los errores y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración E2E de Playwright compila y sirve una vista previa, y puede reutilizar un servidor local. Asegúrate de que el servidor probado pertenece a este árbol de trabajo y no a una lección anterior.

## Explora la nueva funcionalidad

El código parece correcto, pero ¿funciona? Inicia la aplicación como antes y abre el sitio en un canvas del navegador.

1. Envía este mensaje para pedir a Copilot que inicie la aplicación y abra la página en el canvas:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y confirma que los resultados coinciden. Borra el filtro, selecciona una editorial y confirma que los resultados corresponden a esa editorial.
4. Combina filtros de categoría y editorial, y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, comprueba el comportamiento acordado para combinarlas.
5. Prueba una combinación sin juegos coincidentes y revisa el estado vacío. Borra o restablece los filtros y confirma que vuelve a aparecer la lista completa.
6. Cuando termines, pide a Copilot que detenga el servidor de desarrollo de esta sesión:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Conserva la sesión para las lecciones siguientes

Todavía no crees ni combines la PR del filtrado. Conserva esta sesión, el árbol de trabajo y la rama para las lecciones 4 a 8. A continuación, aplicarás instrucciones personalizadas al código del filtrado y añadirás mejoras de habilidad y QA antes de crear y combinar la PR conjunta en la lección 8. Puedes dejar la sesión inactiva después de detener su servidor de desarrollo y volver a ella en la siguiente lección.

## Resumen y próximos pasos

Has usado distintos modos de agente para crear y revisar una función. En esta lección:

- Has iniciado una sesión de agente desde una incidencia de GitHub.
- Has definido los requisitos en modo **Plan**.
- Has implementado la función con el modo **Autopilot**.
- Has revisado el código.
- Has validado manualmente la función en un canvas del navegador.

A continuación, veremos cómo generar código de acuerdo con las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
