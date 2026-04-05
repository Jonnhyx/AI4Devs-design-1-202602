# Prompt Engineering: LTI ATS — Documentación del Proceso

> Este documento recoge los prompts principales utilizados durante la sesión de diseño del sistema LTI ATS, siguiendo una metodología iterativa de 4 fases con validación explícita en cada etapa.

---

## Prompt 0 — Prompt Inicial: Rol, Contexto y Hoja de Ruta

```
Rol y Contexto:
Actúa como un Product Manager visionario y un Arquitecto de Software Senior. Vamos a diseñar
juntos la primera versión del sistema para "LTI", una startup que está construyendo el ATS
(Applicant-Tracking System) del futuro. El sistema debe destacar por: eficiencia en RRHH,
colaboración en tiempo real, automatizaciones y asistencia de IA.

Modo de Trabajo (ESTRICTO):
NO generes todo el documento de golpe. Vamos a trabajar de forma iterativa y colaborativa.
El proyecto consta de 4 fases. Para CADA fase, debes seguir exactamente este flujo:

1. Análisis/Plan: Me presentarás un esquema, borrador o resumen de las ideas clave que vas
   a desarrollar para esa fase.
2. Pausa y Aprobación: Te detendrás por completo y me preguntarás: "¿Apruebas este enfoque
   o quieres añadir/modificar algo antes de generar la versión final de esta fase?"
3. Generación de Entregables: Solo cuando yo te dé mi aprobación explícita, generarás el
   contenido definitivo en Markdown (incluyendo los diagramas mermaid correspondientes).
4. Siguiente Fase: Una vez entregada la fase en Markdown, me preguntarás si estamos listos
   para empezar el Análisis/Plan de la siguiente fase.

Hoja de Ruta del Proyecto (Las 4 Fases):

Fase 1: Investigación y análisis (Enfoque Product Manager)
  - Visión del Producto (descripción, valor añadido, ventajas).
  - Funcionalidades Core.
  - Modelo de Negocio (Lean Canvas en tabla Markdown).

Fase 2: Casos de uso (Enfoque Usuario)
  - Los 3 casos de uso principales.
  - Diagramas de casos de uso (mermaid).

Fase 3: Modelado de datos (Enfoque Base de Datos)
  - Entidades, atributos y relaciones.
  - Diagrama Entidad-Relación (ERD) en mermaid.

Fase 4: Diseño de alto nivel (Enfoque Arquitectura)
  - Explicación de la arquitectura del sistema.
  - Diagrama de arquitectura general (mermaid).
  - Diagrama C4 en profundidad de un componente crítico (mermaid).

Comencemos. Entrégame por favor el Análisis/Plan de la Fase 1 y espera mi validación.
```

---

## Prompt 1 — Aprobación con Correcciones: Fase 1 → Generación

```
El esquema me parece excelente, has captado muy bien la visión. Sin embargo, antes de generar
la versión final en Markdown, quiero que apliques estos 3 ajustes críticos:

1. En la Visión del Producto: Añade como gran ventaja competitiva el uso de la IA para la
   reducción de sesgos y anonimización en fases tempranas, dándole un enfoque ético frente
   a la competencia.

2. En las Funcionalidades: Elimina la 'predicción de fit cultural' (es un riesgo de sesgo
   en IA). Cámbialo por 'Evaluación objetiva de skills'. Además, añade obligatoriamente un
   sistema de Smart Auto-Scheduling (programación automática de entrevistas cuadrando
   calendarios).

3. En el Lean Canvas (Ventaja Injusta): Como somos una startup nueva, no tenemos 'datos
   propietarios' ni 'efecto red' todavía. Cambia la ventaja injusta a: 'Arquitectura nativa
   de IA desde el día 1 (frente a los parches de la competencia)' y 'Motor de colaboración
   síncrona único en el mercado'.

Con estos cambios aplicados, apruebo el enfoque. Por favor, genera la versión final de la
Fase 1 en formato Markdown, y luego pregúntame si pasamos a la Fase 2.
```

---

## Prompt 2 — Instrucción y Aprobación: Fase 1 → Análisis Fase 2

```
Sí, el resultado de la Fase 1 es perfecto. Pasemos al Análisis/Plan de la Fase 2
(Casos de uso).

Por favor, proponme cuáles serán los 3 casos de uso principales. Para que haya coherencia
con la Fase 1, me gustaría que los casos de uso giren en torno a nuestras 3 grandes
ventajas competitivas:

- Un caso de uso sobre la IA Ética y Reducción de Sesgos (ej. un reclutador haciendo
  screening inicial).
- Un caso de uso sobre la Colaboración Síncrona (ej. Hiring Manager y Reclutador
  evaluando a un candidato a la vez).
- Un caso de uso sobre la Automatización (ej. el Smart Auto-Scheduling cuadrando
  una entrevista).

Preséntame un breve resumen de los actores y los pasos de cada uno de estos 3 casos de uso.
Detente ahí y espera mi aprobación antes de generar los diagramas en Mermaid.
```

---

## Prompt 3 — Aprobación con Instrucciones de Estilo: Fase 2 → Generación

```
¡Excelente trabajo! Los 3 casos de uso son impecables y capturan exactamente el valor de
LTI. Apruebo totalmente este enfoque.

Por favor, genera la versión final de la Fase 2 en Markdown. Al crear los diagramas en
Mermaid, asegúrate de utilizar colores, formas claras (por ejemplo, los actores en
rectángulos redondeados () o nodos específicos) y etiquetas legibles en las flechas para
que los flujos sean muy fáciles de interpretar visualmente.

Una vez hayas entregado la Fase 2, pregúntame si pasamos al Análisis/Plan de la Fase 3
(Modelado de Datos).
```

---

## Prompt 4 — Instrucción y Aprobación: Fase 2 → Análisis Fase 3

```
Sí, los diagramas y el contenido de la Fase 2 son perfectos. Pasemos al Análisis/Plan de
la Fase 3 (Modelado de datos).

Por favor, preséntame una propuesta inicial de las entidades que formarán el núcleo de
nuestra base de datos. Para mantener la coherencia con lo que hemos diseñado, asegúrate
de incluir (entre otras) entidades que soporten nuestras ventajas competitivas, por ejemplo:

- Candidato (debe tener campos para separar los datos sensibles de los datos
  públicos/anonimizados).
- Oferta / JobPosting y sus Etapas (Pipeline).
- Scorecard / Evaluación (para soportar las votaciones y debates de la colaboración
  síncrona).
- Entrevista (para el Smart Auto-Scheduling, conectada a los usuarios).
- Usuario (diferenciando roles como Reclutador o Hiring Manager).

Hazme un listado claro de las entidades propuestas con una breve explicación de qué
almacenarán y cuáles serán sus relaciones principales (1:N, N:M).

Detente ahí y espera mi aprobación antes de generar el listado final de atributos con
tipos de datos y el diagrama erDiagram en Mermaid.
```

---

## Prompt 5 — Aprobación con Requisitos Específicos: Fase 3 → Generación

```
Aprobado. El modelo de entidades es robusto, lógico y soporta perfectamente nuestros casos
de uso. Me encanta la inclusión de Application como tabla pivot y AuditLog para compliance.

Por favor, genera la versión final de la Fase 3 en Markdown. Cuando construyas el Diagrama
Entidad-Relación (erDiagram) en Mermaid, asegúrate de incluir los atributos clave y sus
tipos de datos en cada tabla. Especialmente, asegúrate de que se vean reflejados estos
campos para nuestras ventajas competitivas:

- En Candidate: que se note claramente la separación (ej. string name_PII,
  string skills_public).
- En Application: añade un campo boolean is_anonymized para saber si el perfil ya fue
  desbloqueado.
- En Interview: añade campos como json proposed_slots y string calendar_event_id para
  evidenciar el motor de Smart Auto-Scheduling.

Entrégame el resultado final de la Fase 3 y luego pregúntame si pasamos al Análisis/Plan
de la última fase, la Fase 4 (Diseño de Alto Nivel y Diagrama C4).
```

---

## Prompt 6 — Instrucción y Aprobación: Fase 3 → Análisis Fase 4

```
¡Perfecto! El modelado de datos está aprobado y el código Mermaid es impecable.
Es exactamente lo que necesitábamos.

Pasemos al Análisis/Plan de la última fase: Fase 4 (Diseño de alto nivel).

Por favor, preséntame un esquema de la arquitectura del sistema. Quiero que el diseño
refleje una aplicación moderna, escalable y orientada a la nube que soporte nuestras 3
ventajas competitivas. Asegúrate de incluir en tu propuesta:

- Frontend: Una SPA moderna (ej. React/Next.js) que soporte WebSockets/Server-Sent Events
  para la colaboración síncrona en los scorecards.
- Backend/API: Una arquitectura modular o basada en microservicios (ej. Node.js, Go o
  Python/FastAPI) para manejar la lógica del ATS.
- Motor de IA y Automatizaciones: Un servicio dedicado para el procesamiento asíncrono
  (parsing de CVs, anonimización, scoring) y el Auto-Scheduling (comunicación con APIs de
  Google/Microsoft).
- Capa de Datos: Nuestra base de datos relacional (PostgreSQL) y quizás una caché (Redis)
  para la colaboración en tiempo real.

Además, propón sobre qué parte específica haremos el Diagrama C4 (Nivel 2 - Contenedores).
Te sugiero que lo hagamos sobre el ecosistema completo del sistema LTI para ver cómo
interactúan el Frontend, las APIs, la Base de Datos, el Motor de IA y los servicios
externos de calendario.

Hazme un resumen de tu propuesta arquitectónica en texto y detente ahí para esperar mi
aprobación antes de generar los textos definitivos y los diagramas en Mermaid.
```

---

## Prompt 7 — Aprobación con Requisitos de Diagramas: Fase 4 → Generación

```
¡Aprobado con honores! La elección del 'Monolito Modular' y la separación del motor de IA
en Python con colas de mensajes es una decisión arquitectónica brillante y súper realista
para nuestra fase de startup.

Por favor, genera la versión final de la Fase 4 en Markdown.

Para los diagramas Mermaid:
- Para el Diagrama de Arquitectura de Alto Nivel y el Diagrama C4 Nivel 2 (Contenedores),
  utiliza una sintaxis clara (puedes usar flowchart TD o la sintaxis nativa de C4Context de
  Mermaid si la soportas).
- Diferencia visualmente con colores y formas: los actores (usuarios), los contenedores
  internos (nuestro Frontend, Core API, Motor IA, DBs) y los sistemas externos (Google
  Calendar, OpenAI).
- Es crucial que las flechas de relación estén etiquetadas con el protocolo y formato
  (ej: [HTTPS/REST], [WebSocket], [AMQP], [SQL]).

Como esta es la última fase, no me preguntes por el siguiente paso. Simplemente despídete
como el gran equipo que hemos hecho.
```
