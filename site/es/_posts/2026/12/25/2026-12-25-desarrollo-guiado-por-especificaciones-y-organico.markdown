---
layout: post
title: "Spec Driven Development (SDD) y Organic Driven Development (ODD): dos formas de avanzar"
date: 2026-12-25 12:00:00 +0100
categories: software-development methodology
lang: es
translation_key: spec-driven-vs-organic-driven-development
translated_url: /software-development/methodology/2026/12/25/spec-driven-development-vs-organic-driven-development.html
permalink: /es/software-development/methodology/2026/12/25/desarrollo-guiado-por-especificaciones-y-organico.html
published: false
---

![Ilustración comparativa de SDD y ODD: un plano técnico se transforma en ramas orgánicas, con el texto «SDD vs ODD».]({{ '/assets/images/posts/sdd-vs-odd-banner.png' | relative_url }})


Al empezar un proyecto de software, ¿cuánto conviene decidir antes de escribir código? Si el problema está claro, el equipo puede acordar requisitos y criterios de aceptación. Si todavía hay dudas, conviene dejar margen para probar ideas y aprender.

**Spec Driven Development** y **Organic Driven Development** ponen el énfasis en momentos distintos. SDD define qué se va a construir antes de implementarlo; ODD permite que el diseño y los requisitos se ajusten con lo aprendido en cada iteración. A menudo se combinan ambos enfoques: se fijan los acuerdos claros y el resto se descubre durante el trabajo.

## ¿Qué es Spec Driven Development?

Las prácticas basadas en especificaciones son anteriores a la IA. En los flujos de trabajo de la NASA de los años 60 ya se definía qué debía hacer el software y cómo comprobarlo.[1] Hoy SDD también se usa con agentes de IA: la especificación guía la planificación, el desglose del trabajo, la implementación y la validación.[2] El grado de formalidad varía. Algunas prácticas usan especificaciones formales y legibles por máquina; otras, documentos más sencillos.

En **Spec Driven Development (SDD)**, el equipo escribe una especificación antes de implementar. Describe el problema, los resultados esperados y las restricciones. También puede indicar cómo comprobar que el trabajo está terminado.

No hace falta detallar cada decisión técnica. Conviene dejar claros los acuerdos que podrían generar dudas: qué debe hacer la funcionalidad, qué límites debe respetar y cómo se comprobará que cumple su objetivo.

Este enfoque ayuda cuando varios equipos necesitan coordinarse, equivocarse sale caro o habrá que revisar las decisiones más adelante. Acordar las expectativas antes de escribir código también puede evitar correcciones tardías.

## ¿Qué es Organic Driven Development?

**Organic Driven Development (ODD)** designa un enfoque iterativo, no un estándar universal. Parte de una necesidad o una hipótesis y deja que la solución evolucione con el uso. El equipo construye incrementos pequeños, observa qué funciona y cambia el rumbo cuando los datos o los comentarios lo aconsejan.

La idea coincide con algunos principios ágiles: aceptar cambios en los requisitos y permitir que diseños y arquitecturas emerjan del trabajo del equipo.[3] La comparación se centra en dos formas de trabajar, no en dos estándares definidos.

Las pruebas, las revisiones y la documentación siguen formando parte del proceso; se actualizan a medida que evoluciona el producto. No hace falta cerrar todo el alcance antes del primer incremento.

ODD puede ser útil cuando el problema aún no está claro, cuesta obtener requisitos fiables o un prototipo puede responder preguntas que la planificación no resuelve.

## Diferencias prácticas

| Aspecto | Spec Driven Development | Organic Driven Development |
| --- | --- | --- |
| Punto de partida | Requisitos y resultados acordados | Una necesidad inicial y una hipótesis |
| Cuándo se toman las decisiones | Muchas decisiones clave se explicitan antes de implementar | Las decisiones se refinan a medida que llega información |
| Cómo se valida el progreso | Se contrasta el resultado con criterios definidos | Se evalúa cada incremento con pruebas y retroalimentación |
| Fortaleza habitual | Alineación, trazabilidad y previsibilidad | Adaptación, descubrimiento y ciclos de aprendizaje cortos |
| Riesgo habitual | Especificar de más o tratar el documento como inmutable | Perder coherencia o acumular decisiones implícitas |

La tabla muestra tendencias, no reglas. Un equipo SDD puede actualizar la especificación al aprender algo nuevo; uno ODD puede documentar las decisiones importantes. La diferencia está en qué guía el siguiente paso: un acuerdo previo o lo que aporta el último incremento.

## Ventajas y costes de cada enfoque

Una especificación bien enfocada alinea al equipo y deja constancia de por qué se tomaron ciertas decisiones. Redactarla y mantenerla lleva tiempo. Confundir detalle con certeza puede llevar a dedicar ese tiempo a describir un producto que todavía no se entiende.

El desarrollo orgánico puede acortar el tiempo entre una idea y lo que se aprende al probarla. También facilita cambiar de rumbo cuando los usuarios o los datos contradicen las hipótesis iniciales. A cambio, el equipo debe cuidar la arquitectura, las pruebas y la comunicación. Si cada cambio resuelve solo la necesidad inmediata, el producto puede perder coherencia y las razones de las decisiones acabar olvidadas.

Ninguno elimina la incertidumbre. SDD intenta resolver parte de ella antes de construir; ODD trabaja con ella durante el desarrollo.

## ¿Cuándo elegir cada uno?

El cuadrante ayuda a ordenar la conversación, no a dar una respuesta automática. El eje horizontal representa la incertidumbre sobre los requisitos; el vertical, el coste de equivocarse o de cambiar tarde.

El cuadrante resume estas señales:

![Matriz de decisión para SDD y ODD según la incertidumbre de los requisitos y el coste de error o cambio tardío; incluye opciones híbridas y de iteración ligera.]({{ '/assets/images/posts/sdd-vs-odd-plot.png' | relative_url }})

## Frameworks específicos para ambos paradigmas

Dos de los frameworks más usados para llevar estos enfoques a la práctica son:

 - **Spec Kit** es un toolkit de código abierto para aplicar SDD con agentes de programación. El flujo define qué se quiere construir y por qué, prepara un plan técnico, divide el trabajo en tareas y guía la implementación y la validación. El equipo puede adaptarlo a sus necesidades.[4]

 - **Gentle-AI** configura agentes de programación e incluye un flujo llamado Organic Driven Development. Las tareas pequeñas y bien entendidas pueden resolverse sin un documento de planificación. Para trabajos más amplios, el flujo guarda la especificación y el progreso en un documento que permite retomarlos después. Primero explora el código y entiende la petición; luego aplica comprobaciones acordes al cambio.[5]

Ambos proyectos organizan el trabajo con agentes, pero priorizan cosas distintas: Spec Kit pone la especificación en el centro; Gentle-AI ajusta el proceso al tamaño, el riesgo y la facilidad para retomar el trabajo.

## Greenfield y brownfield: el contexto importa

Según el estado del proyecto, se suele distinguir entre greenfield y brownfield:

- En un proyecto **greenfield**[7], que empieza desde cero, no hay decisiones heredadas que respetar, aunque sí puede haber dudas sobre el problema y los usuarios. Cuando los objetivos están claros, SDD ayuda a acordar límites y criterios de éxito. Para los aspectos aún inciertos, ODD permite probar ideas en pequeño y ajustar la especificación con lo aprendido.

- En un proyecto **brownfield**[8], el comportamiento del sistema, sus dependencias y sus convenciones condicionan los cambios. Antes de proponer una solución, conviene revisar el código, las pruebas y la documentación. SDD puede describir una mejora acotada y sus requisitos de compatibilidad; no hace falta redactar a posteriori una especificación de toda la aplicación.[6] ODD también encaja: los cambios pequeños y reversibles pueden avanzar en iteraciones cortas. Si el trabajo es más amplio, conviene guardar las decisiones y el progreso para poder retomarlo.[5]


En ambos casos, la elección depende de lo que se conoce y de cuánto costaría equivocarse. Un proyecto nuevo puede necesitar experimentación; uno existente, planificación cuidadosa para cambiar una parte crítica.


## Conclusión

SDD permite dejar por escrito los requisitos y decisiones ya claros; ODD ayuda a descubrir lo que aún falta por entender.

No hace falta elegir uno para todo el proyecto: se pueden especificar las decisiones que sería caro cambiar y probar en pequeño las partes que aún generan dudas.

El equilibrio dependerá del riesgo y de la rapidez con que se reciban comentarios.

## Referencias

1. [Desarrollo dirigido por especificaciones](https://es.wikipedia.org/wiki/Desarrollo_dirigido_por_especificaciones). Wikipedia. Definición y alcance formal de SDD.
2. Den Delimarsky, [Spec-driven development with AI: Get started with a new open source toolkit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/). GitHub Blog, 2 de septiembre de 2025. Flujo de trabajo de Spec Kit y especificaciones como artefactos vivos.
3. [Principios del Manifiesto Ágil](https://agilemanifesto.org/iso/es/principles.html). En particular, los principios sobre aceptar cambios y sobre requisitos y diseños que emergen del equipo.
4. [GitHub Spec Kit](https://github.com/github/spec-kit). Toolkit abierto con un flujo SDD y opciones para adaptarlo.
5. [Gentle-AI](https://github.com/Gentleman-Programming/gentle-ai). README y [guía de uso del flujo ODD](https://github.com/Gentleman-Programming/gentle-ai/blob/main/docs/usage.md#organic-driven-development-odd).
6. [How to adopt Spec Kit in an existing project](https://github.github.io/spec-kit/how-to/existing-projects.html). Guía para empezar con cambios acotados en una base de código existente.
7. [Greenfield project: software development](https://en.wikipedia.org/wiki/Greenfield_project#Software_development). Definición del desarrollo desde cero, sin integraciones heredadas que condicionen el diseño.
8. [Brownfield (software development)](https://en.wikipedia.org/wiki/Brownfield_(software_development)). Definición del desarrollo en presencia de sistemas existentes con los que debe coexistir.
