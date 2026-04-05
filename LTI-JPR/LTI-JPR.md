# Diseño de Sistema: LTI ATS

> Documento maestro de diseño del producto y arquitectura técnica de LTI, el Applicant Tracking System de nueva generación.

---

## Tabla de Contenidos

1. [Fase 1 — Investigación y Análisis](#fase-1--investigación-y-análisis)
   - [1.1 Visión del Producto](#11-visión-del-producto)
   - [1.2 Funcionalidades Core](#12-funcionalidades-core)
   - [1.3 Modelo de Negocio — Lean Canvas](#13-modelo-de-negocio--lean-canvas)
2. [Fase 2 — Casos de Uso](#fase-2--casos-de-uso)
   - [2.1 Diagrama General de Actores](#21-diagrama-general-de-actores-y-casos-de-uso)
   - [2.2 CU-01 — Screening Anónimo con IA Ética](#22-cu-01--screening-anónimo-con-ia-ética)
   - [2.3 CU-02 — Evaluación Colaborativa en Tiempo Real](#23-cu-02--evaluación-colaborativa-en-tiempo-real)
   - [2.4 CU-03 — Smart Auto-Scheduling de Entrevista](#24-cu-03--smart-auto-scheduling-de-entrevista)
3. [Fase 3 — Modelado de Datos](#fase-3--modelado-de-datos)
   - [3.1 Entidades y Atributos](#31-entidades-y-atributos)
   - [3.2 Diagrama Entidad-Relación](#32-diagrama-entidad-relación)
4. [Fase 4 — Diseño de Alto Nivel](#fase-4--diseño-de-alto-nivel)
   - [4.1 Explicación de la Arquitectura](#41-explicación-de-la-arquitectura)
   - [4.2 Diagrama de Arquitectura de Alto Nivel](#42-diagrama-de-arquitectura-de-alto-nivel)
   - [4.3 Diagrama C4 — Nivel 2: Contenedores](#43-diagrama-c4--nivel-2-contenedores)

---

## Fase 1 — Investigación y Análisis

### 1.1 Visión del Producto

#### ¿Qué es LTI?

LTI es un **Applicant Tracking System de nueva generación**, diseñado para empresas en fase de crecimiento (50–500 empleados) que necesitan contratar con velocidad, calidad y equidad. No es un repositorio de CVs mejorado: es una **plataforma de inteligencia colaborativa para la contratación**, donde reclutadores, hiring managers y candidatos convergen en un flujo único, asistido por IA desde el primer día.

#### Propuesta de Valor

> *"Contrata más rápido, mejor y con menos sesgos — mientras tu equipo trabaja en sincronía."*

LTI elimina los tres grandes problemas del hiring moderno:
- **Procesos fragmentados** entre herramientas (email, hojas de cálculo, calendarios, scorecards)
- **Decisiones opacas** y subjetivas que generan malas contrataciones y riesgos legales
- **Candidatos abandonados** por falta de comunicación automatizada

#### Ventajas Competitivas Clave

| # | Ventaja | Descripción |
|---|---|---|
| 1 | **IA Ética y Reducción de Sesgos** | Motor de IA que anonimiza datos sensibles (nombre, género, origen) en fases tempranas del screening. Las decisiones se basan en competencias verificables, no en patrones históricos discriminatorios. Esto posiciona a LTI como el ATS de referencia para empresas con compromisos DEI (Diversidad, Equidad e Inclusión). |
| 2 | **Colaboración Síncrona en Tiempo Real** | Los equipos de hiring trabajan juntos sobre el mismo pipeline simultáneamente — comentarios en vivo, scorecards compartidos y votaciones de panel sin cambiar de herramienta. Como Figma, pero para contratación. |
| 3 | **Automatización Inteligente de Flujos** | Constructor visual no-code de pipelines de selección, con disparadores automáticos, comunicaciones personalizadas y Smart Auto-Scheduling de entrevistas. |

---

### 1.2 Funcionalidades Core

#### Bloque 1 — Gestión de Candidatos

- Parsing de CV con IA (extracción estructurada de experiencia, skills, educación)
- **Screening anónimo**: ocultación automática de datos personales sensibles hasta fase definida por el equipo
- Scoring objetivo basado en requisitos del puesto
- Historial unificado del candidato (todas las interacciones en una línea de tiempo)
- Base de datos de talento reutilizable (talent pool)

#### Bloque 2 — Pipeline de Selección

- Vista Kanban visual con etapas personalizables por rol
- Drag & drop de candidatos entre etapas
- Notificaciones automáticas al candidato en cada transición
- SLA por etapa (alertas si un candidato lleva demasiado tiempo en una fase)

#### Bloque 3 — Colaboración en Tiempo Real

- Scorecards compartidos y editables simultáneamente
- Sistema de comentarios con menciones (@hiring manager)
- Votación estructurada del panel (thumbs up/down + justificación obligatoria)
- Vista unificada de feedback sin reuniones intermedias

#### Bloque 4 — Automatización e IA

- Constructor visual no-code de flujos de selección
- Filtros inteligentes con criterios objetivos y ponderables
- Respuestas automáticas y comunicación personalizada por etapa
- **Evaluación objetiva de skills**: tests técnicos integrados, evaluación por competencias verificables y benchmarking contra el perfil del puesto
- **Smart Auto-Scheduling**: sincronización con Google Calendar / Outlook, detección automática de disponibilidad del panel entrevistador, propuesta y confirmación de slots sin intervención manual

---

### 1.3 Modelo de Negocio — Lean Canvas

| Bloque | Contenido |
|---|---|
| **Problema** | 1. Los ATS actuales son repositorios pasivos, no asistentes activos. 2. La coordinación entre reclutadores y hiring managers ocurre fuera del sistema (email, Slack). 3. Los procesos de selección reproducen sesgos inconscientes sin mecanismos de control. |
| **Segmento de Clientes** | Empresas mid-market y scale-ups (50–500 empleados) en fase de crecimiento activo. Perfil principal: Head of Talent / CHRO con presupuesto de herramientas HR. Secundario: hiring managers técnicos (Engineering, Product). |
| **Propuesta de Valor Única** | El único ATS que combina IA ética (anti-sesgo nativa), colaboración síncrona en tiempo real y automatización inteligente — sin necesidad de integraciones externas para el flujo core. |
| **Solución** | Plataforma SaaS con: motor IA de screening anónimo, pipeline visual colaborativo, Smart Auto-Scheduling, evaluación objetiva de skills y constructor no-code de flujos. |
| **Canales** | Venta directa inbound (SEO/contenido sobre DEI + hiring efficiency), partnerships con consultoras HR, marketplace de integraciones (Slack, GSuite, LinkedIn), trials self-serve. |
| **Fuentes de Ingresos** | SaaS por seats de reclutador (€79/mes/seat). Tier IA Premium (screening avanzado, analytics predictivo): +€30/seat/mes. Tier Enterprise (SSO, SLA, onboarding dedicado): precio negociado. |
| **Estructura de Costes** | Infraestructura cloud (AWS/GCP), coste de modelos IA (OpenAI / modelos propios fine-tuned), equipo de ingeniería (mayor coste), ventas y CS, compliance legal (GDPR, EEOC). |
| **Métricas Clave** | Time-to-hire (reducción objetivo: -40%), Quality of Hire (90 días post-contratación), tasa de adopción del panel entrevistador, NPS del candidato, churn mensual de cuentas. |
| **Ventaja Injusta** | 1. **Arquitectura nativa de IA desde el día 1**: los competidores (Greenhouse, Lever, Workday) han añadido IA como capa sobre sistemas legacy — LTI la tiene en el núcleo, lo que permite velocidad de iteración y precisión imposible de replicar a corto plazo. 2. **Motor de colaboración síncrona único en el mercado ATS**: ningún competidor directo ofrece edición simultánea en tiempo real sobre el pipeline — es una barrera técnica y de experiencia de usuario difícil de copiar. |

---

## Fase 2 — Casos de Uso

### 2.1 Diagrama General de Actores y Casos de Uso

```mermaid
flowchart LR
    classDef actor fill:#4A90D9,stroke:#2C5F8A,color:#fff
    classDef usecase fill:#F0F5FF,stroke:#597EF7,color:#1D3461
    classDef system fill:#7B68EE,stroke:#4B3DA8,color:#fff

    R([Reclutador]):::actor
    HM([Hiring Manager]):::actor
    CAND([Candidato]):::actor
    SYS([Sistema LTI / IA]):::system

    CU1["CU-01 · Screening Anónimo con IA Ética"]:::usecase
    CU2["CU-02 · Evaluación Colaborativa en Tiempo Real"]:::usecase
    CU3["CU-03 · Smart Auto-Scheduling de Entrevista"]:::usecase

    R --- CU1
    R --- CU2
    R --- CU3
    HM --- CU2
    HM --- CU3
    CAND --- CU3
    SYS --- CU1
    SYS --- CU2
    SYS --- CU3
```

---

### 2.2 CU-01 — Screening Anónimo con IA Ética

**Actores:** Reclutador, Candidato, Motor IA de LTI
**Ventaja competitiva:** IA Ética y Reducción de Sesgos

```mermaid
flowchart TD
    classDef actor fill:#4A90D9,stroke:#2C5F8A,color:#fff
    classDef ia fill:#7B68EE,stroke:#4B3DA8,color:#fff
    classDef process fill:#E6F7FF,stroke:#1890FF,color:#003A70
    classDef decision fill:#FFF7E6,stroke:#D48806,color:#613400
    classDef output_ok fill:#F6FFED,stroke:#52C41A,color:#135200
    classDef output_ko fill:#FFF1F0,stroke:#FF4D4F,color:#5C0011

    R([Reclutador]):::actor
    CAND([Candidato]):::actor
    IA([Motor IA LTI]):::ia

    R -->|"1 · Define criterios objetivos del puesto"| OF[Oferta publicada con criterios]:::process
    CAND -->|"2 · Aplica y adjunta CV"| CV[CV recibido por el sistema]:::process
    CV -->|"3 · Ingesta automática"| IA
    IA -->|"4 · Elimina nombre, foto, edad, género, origen"| ANON[Perfil anonimizado]:::process
    IA -->|"5 · Evalúa skills y experiencia vs. criterios"| SCORE[Ranking objetivo generado]:::process
    SCORE -->|"6 · Revisa ranking sin datos personales"| R
    R -->|"7 · Decide y registra justificación"| DEC{¿Candidato avanza?}:::decision
    DEC -->|"Sí"| NEXT[Pasa a siguiente etapa del pipeline]:::output_ok
    DEC -->|"No"| REJ[Descartado · Justificación auditada y almacenada]:::output_ko
```

---

### 2.3 CU-02 — Evaluación Colaborativa en Tiempo Real

**Actores:** Reclutador, Hiring Manager, Sistema LTI
**Ventaja competitiva:** Colaboración Síncrona

```mermaid
flowchart TD
    classDef actor fill:#4A90D9,stroke:#2C5F8A,color:#fff
    classDef system fill:#7B68EE,stroke:#4B3DA8,color:#fff
    classDef shared fill:#FFF0F6,stroke:#EB2F96,color:#520339
    classDef process fill:#E6F7FF,stroke:#1890FF,color:#003A70
    classDef decision fill:#FFF7E6,stroke:#D48806,color:#613400
    classDef output_ok fill:#F6FFED,stroke:#52C41A,color:#135200
    classDef output_ko fill:#FFF1F0,stroke:#FF4D4F,color:#5C0011
    classDef output_esc fill:#F9F0FF,stroke:#9254DE,color:#22075E

    R([Reclutador]):::actor
    HM([Hiring Manager]):::actor
    SYS([Sistema LTI]):::system

    R -->|"1 · Abre perfil y comparte sesión"| SC[Scorecard compartido · sesión en vivo]:::shared
    HM -->|"2 · Se une a la sesión colaborativa"| SC
    SC -->|"3a · Completa su sección del scorecard"| EV1[Evaluación del Reclutador]:::process
    SC -->|"3b · Completa su sección del scorecard"| EV2[Evaluación del Hiring Manager]:::process
    EV1 -->|"4 · Consolida puntuaciones"| SYS
    EV2 -->|"4 · Consolida puntuaciones"| SYS
    SYS -->|"5 · Detecta discrepancias significativas"| DEBATE[Debate en chat integrado]:::process
    DEBATE -->|"6 · Emiten voto final razonado"| VOTO{Resultado del panel}:::decision
    VOTO -->|"Consenso positivo"| OK[Candidato avanza al siguiente paso]:::output_ok
    VOTO -->|"Consenso negativo"| KO[Candidato descartado · feedback registrado]:::output_ko
    VOTO -->|"Sin consenso"| ESC[Escalado a decisor final]:::output_esc
```

---

### 2.4 CU-03 — Smart Auto-Scheduling de Entrevista

**Actores:** Reclutador, Hiring Manager, Candidato, Smart Scheduler LTI, API de Calendario
**Ventaja competitiva:** Automatización Inteligente

```mermaid
flowchart TD
    classDef actor fill:#4A90D9,stroke:#2C5F8A,color:#fff
    classDef system fill:#7B68EE,stroke:#4B3DA8,color:#fff
    classDef calendar fill:#FFF0F6,stroke:#EB2F96,color:#520339
    classDef process fill:#E6F7FF,stroke:#1890FF,color:#003A70
    classDef output fill:#F6FFED,stroke:#52C41A,color:#135200
    classDef reminder fill:#FFF7E6,stroke:#D48806,color:#613400

    R([Reclutador]):::actor
    HM([Hiring Manager]):::actor
    CAND([Candidato]):::actor
    LTI([Smart Scheduler LTI]):::system
    CAL([Google Calendar · Outlook API]):::calendar

    R -->|"1 · Avanza candidato y selecciona panel"| LTI
    LTI -->|"2 · Solicita disponibilidad de entrevistadores"| CAL
    CAL -->|"3 · Devuelve agenda y slots libres"| LTI
    LTI -->|"4 · Calcula ventanas horarias compatibles"| SLOTS[Propuesta de 3 slots óptimos]:::process
    SLOTS -->|"5 · Envía enlace de auto-confirmación"| CAND
    CAND -->|"6 · Selecciona su slot preferido"| LTI
    LTI -->|"7 · Crea evento con link de videollamada"| EVENT[Evento confirmado en todos los calendarios]:::output
    EVENT -->|"8 · Notificación de confirmación"| R
    EVENT -->|"8 · Notificación de confirmación"| HM
    EVENT -->|"8 · Notificación de confirmación"| CAND
    EVENT -->|"9 · Programa recordatorios automáticos"| REM[Recordatorios · 24h y 1h antes]:::reminder
```

---

## Fase 3 — Modelado de Datos

### 3.1 Entidades y Atributos

#### `USER` — Usuario del sistema

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `full_name` | `string` | Nombre completo |
| `email` | `string` | Email corporativo (único) |
| `password_hash` | `string` | Contraseña encriptada |
| `role` | `enum` | `RECRUITER`, `HIRING_MANAGER`, `ADMIN` |
| `is_active` | `boolean` | Cuenta activa/desactivada |
| `created_at` | `timestamp` | Fecha de alta |

#### `CANDIDATE` — Candidato (doble capa de datos)

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `name_PII` | `string` | **[Sensible]** Nombre real — oculto en fase anónima |
| `email_PII` | `string` | **[Sensible]** Email personal |
| `phone_PII` | `string` | **[Sensible]** Teléfono |
| `photo_url_PII` | `string` | **[Sensible]** URL de foto |
| `skills_public` | `string` | **[Público]** Skills evaluables por la IA |
| `experience_public` | `string` | **[Público]** Años y áreas de experiencia |
| `education_public` | `string` | **[Público]** Nivel y área de estudios |
| `ai_score` | `float` | Puntuación global generada por el motor IA |
| `created_at` | `timestamp` | Fecha de registro |

#### `JOB_POSTING` — Oferta de Empleo

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `user_id` | `int` FK | Reclutador propietario |
| `title` | `string` | Título del puesto |
| `department` | `string` | Departamento |
| `description` | `text` | Descripción completa |
| `evaluation_criteria` | `json` | Criterios objetivos ponderados para la IA |
| `status` | `enum` | `DRAFT`, `PUBLISHED`, `CLOSED` |
| `published_at` | `timestamp` | Fecha de publicación |
| `created_at` | `timestamp` | Fecha de creación |

#### `PIPELINE_STAGE` — Etapa del Pipeline

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `job_posting_id` | `int` FK | Oferta a la que pertenece |
| `name` | `string` | Nombre de la etapa (ej. "Entrevista técnica") |
| `order` | `int` | Posición en el pipeline |
| `sla_days` | `int` | Días máximos en esta etapa antes de alerta |

#### `APPLICATION` — Candidatura *(entidad pivot central)*

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `candidate_id` | `int` FK | Candidato que aplica |
| `job_posting_id` | `int` FK | Oferta a la que aplica |
| `current_stage_id` | `int` FK | Etapa actual en el pipeline |
| `ai_score` | `float` | Puntuación IA específica para esta oferta |
| `is_anonymized` | `boolean` | `true` = datos PII ocultos · `false` = perfil desbloqueado |
| `status` | `enum` | `ACTIVE`, `REJECTED`, `HIRED`, `WITHDRAWN` |
| `applied_at` | `timestamp` | Fecha de candidatura |
| `updated_at` | `timestamp` | Última actualización de estado |

#### `SCORECARD` — Ficha de Evaluación Colaborativa

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `application_id` | `int` FK | Candidatura evaluada |
| `user_id` | `int` FK | Evaluador que la rellena |
| `competency_scores` | `json` | Puntuaciones por competencia `{"technical": 4, "communication": 3}` |
| `comments` | `text` | Observaciones del evaluador |
| `vote` | `enum` | `APPROVE`, `REJECT`, `NEUTRAL` |
| `submitted_at` | `timestamp` | Fecha de envío del scorecard |

#### `SCORECARD_COMMENT` — Comentario de Debate

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `scorecard_id` | `int` FK | Scorecard al que pertenece |
| `user_id` | `int` FK | Autor del comentario |
| `content` | `text` | Contenido del mensaje |
| `created_at` | `timestamp` | Fecha y hora del comentario |

#### `INTERVIEW` — Entrevista *(Smart Auto-Scheduling)*

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `application_id` | `int` FK | Candidatura asociada |
| `proposed_slots` | `json` | Slots generados por el motor `[{"start": "...", "end": "..."}]` |
| `confirmed_at` | `timestamp` | Momento en que el candidato confirmó |
| `duration_minutes` | `int` | Duración de la entrevista en minutos |
| `video_link` | `string` | URL de la videollamada generada automáticamente |
| `calendar_event_id` | `string` | ID del evento en Google Calendar / Outlook |
| `status` | `enum` | `PENDING`, `CONFIRMED`, `CANCELLED` |
| `created_at` | `timestamp` | Fecha de creación de la solicitud |

#### `INTERVIEW_PANEL` — Panel de Entrevistadores

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `interview_id` | `int` FK | Entrevista a la que pertenece |
| `user_id` | `int` FK | Entrevistador asignado |
| `calendar_confirmed` | `boolean` | Si el evento aparece en su calendario |
| `created_at` | `timestamp` | Fecha de asignación |

#### `AUDIT_LOG` — Registro de Auditoría

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | `int` PK | Identificador único |
| `application_id` | `int` FK | Candidatura sobre la que se actúa |
| `user_id` | `int` FK | Usuario que tomó la decisión |
| `action` | `string` | Acción realizada (ej. `STAGE_ADVANCE`, `REJECTED`, `PII_UNLOCKED`) |
| `justification` | `text` | Justificación obligatoria registrada |
| `created_at` | `timestamp` | Fecha y hora exacta de la acción |

---

### 3.2 Diagrama Entidad-Relación

```mermaid
erDiagram
    USER {
        int id PK
        string full_name
        string email
        string password_hash
        string role
        boolean is_active
        timestamp created_at
    }

    CANDIDATE {
        int id PK
        string name_PII
        string email_PII
        string phone_PII
        string photo_url_PII
        string skills_public
        string experience_public
        string education_public
        float ai_score
        timestamp created_at
    }

    JOB_POSTING {
        int id PK
        int user_id FK
        string title
        string department
        text description
        json evaluation_criteria
        string status
        timestamp published_at
        timestamp created_at
    }

    PIPELINE_STAGE {
        int id PK
        int job_posting_id FK
        string name
        int order
        int sla_days
    }

    APPLICATION {
        int id PK
        int candidate_id FK
        int job_posting_id FK
        int current_stage_id FK
        float ai_score
        boolean is_anonymized
        string status
        timestamp applied_at
        timestamp updated_at
    }

    SCORECARD {
        int id PK
        int application_id FK
        int user_id FK
        json competency_scores
        text comments
        string vote
        timestamp submitted_at
    }

    SCORECARD_COMMENT {
        int id PK
        int scorecard_id FK
        int user_id FK
        text content
        timestamp created_at
    }

    INTERVIEW {
        int id PK
        int application_id FK
        json proposed_slots
        timestamp confirmed_at
        int duration_minutes
        string video_link
        string calendar_event_id
        string status
        timestamp created_at
    }

    INTERVIEW_PANEL {
        int id PK
        int interview_id FK
        int user_id FK
        boolean calendar_confirmed
        timestamp created_at
    }

    AUDIT_LOG {
        int id PK
        int application_id FK
        int user_id FK
        string action
        text justification
        timestamp created_at
    }

    USER ||--o{ JOB_POSTING : "crea"
    USER ||--o{ SCORECARD : "rellena"
    USER ||--o{ SCORECARD_COMMENT : "escribe"
    USER ||--o{ INTERVIEW_PANEL : "participa en"
    USER ||--o{ AUDIT_LOG : "genera"

    JOB_POSTING ||--o{ PIPELINE_STAGE : "define etapas"
    JOB_POSTING ||--o{ APPLICATION : "recibe"

    CANDIDATE ||--o{ APPLICATION : "genera"

    APPLICATION }o--|| PIPELINE_STAGE : "está en"
    APPLICATION ||--o{ SCORECARD : "es evaluada en"
    APPLICATION ||--o{ INTERVIEW : "programa"
    APPLICATION ||--o{ AUDIT_LOG : "es auditada en"

    SCORECARD ||--o{ SCORECARD_COMMENT : "contiene debate"

    INTERVIEW ||--o{ INTERVIEW_PANEL : "incluye en panel"
```

---

## Fase 4 — Diseño de Alto Nivel

### 4.1 Explicación de la Arquitectura

#### Patrón Arquitectónico: Monolito Modular con Servicio IA Independiente

LTI adopta un **Monolito Modular** como estrategia de backend principal. El Core API Service agrupa toda la lógica del ATS en módulos internos bien delimitados (`Auth`, `Jobs`, `Candidates`, `Pipeline`, `Scorecards`, `Interviews`) que comparten infraestructura pero respetan contratos de interfaz claros entre ellos. Esto permite velocidad de desarrollo en etapa startup, sin renunciar a la posibilidad de extraer módulos como microservicios independientes cuando el volumen lo justifique.

El único servicio que se extrae desde el día 1 es el **AI & Automation Service**, en Python, porque tiene requisitos radicalmente distintos: procesamiento asíncrono, ecosistema ML nativo y dependencias de modelos LLM. Su desacoplamiento vía cola de mensajes garantiza que si el motor de IA sufre latencia o caídas, el ATS principal sigue operando con normalidad.

#### Decisiones Clave y su Justificación

| Componente | Tecnología | Justificación |
|---|---|---|
| Frontend | Next.js + React | SSR para páginas de oferta pública (SEO) y CSR para el dashboard interno en la misma base de código |
| Colaboración en tiempo real | WebSocket + Redis Pub/Sub | Redis actúa como broker entre instancias del API, permitiendo escalar horizontalmente sin perder eventos síncronos |
| API Gateway | Kong | Centraliza autenticación JWT, rate limiting y routing, desacoplando el frontend de la topología interna |
| Core API | Node.js + TypeScript | Rendimiento I/O-bound, tipado estricto y ecosistema maduro para APIs REST y WebSocket |
| AI Service | Python + FastAPI | Ecosistema nativo para ML/NLP (LangChain, spaCy, HuggingFace), asíncrono y ligero |
| Comunicación asíncrona | RabbitMQ (AMQP) | Desacopla el disparo de tareas IA del Core API — la cola persiste mensajes ante fallos del AI Service |
| Base de datos principal | PostgreSQL | Modelo relacional robusto, soporte JSONB para campos flexibles (`evaluation_criteria`, `proposed_slots`) y ACID para auditoría |
| Caché y Pub/Sub | Redis | Doble uso: caché de sesiones activas y broker de eventos para la colaboración síncrona |
| Almacenamiento de archivos | AWS S3 | CVs en bruto y documentos fuera de la base de datos — coste y escalabilidad óptimos |

---

### 4.2 Diagrama de Arquitectura de Alto Nivel

```mermaid
flowchart TD
    classDef actor fill:#4A90D9,stroke:#2C5F8A,color:#fff
    classDef frontend fill:#13C2C2,stroke:#006D75,color:#fff
    classDef gateway fill:#FA8C16,stroke:#AD4E00,color:#fff
    classDef service fill:#2F54EB,stroke:#10239E,color:#fff
    classDef ai fill:#722ED1,stroke:#391085,color:#fff
    classDef queue fill:#D48806,stroke:#613400,color:#fff
    classDef db fill:#389E0D,stroke:#135200,color:#fff
    classDef cache fill:#CF1322,stroke:#820014,color:#fff
    classDef storage fill:#08979C,stroke:#00474F,color:#fff
    classDef external fill:#595959,stroke:#262626,color:#fff

    subgraph ACTORS["Actores"]
        R([Reclutador]):::actor
        HM([Hiring Manager]):::actor
        CAND([Candidato]):::actor
    end

    subgraph CLIENT["Capa Cliente"]
        FE["Next.js SPA\nFrontend"]:::frontend
        WS["WebSocket Gateway\nSocket.io"]:::frontend
    end

    subgraph GATEWAY_LAYER["API Gateway"]
        GW["Kong API Gateway\nAuth · Rate Limiting · Routing"]:::gateway
    end

    subgraph SERVICES["Capa de Servicios"]
        CORE["Core API Service\nNode.js + TypeScript"]:::service
        MQ["RabbitMQ\nMessage Queue"]:::queue
        AI["AI & Automation Service\nPython + FastAPI"]:::ai
    end

    subgraph DATA["Capa de Datos"]
        PG[("PostgreSQL\nBase de datos principal")]:::db
        RD[("Redis\nCaché + Pub/Sub")]:::cache
        S3[("AWS S3\nObject Storage")]:::storage
    end

    subgraph EXTERNAL["Servicios Externos"]
        GCAL["Google Calendar API"]:::external
        MSG["Microsoft Graph API"]:::external
        OAI["OpenAI API"]:::external
        SGR["SendGrid / AWS SES"]:::external
    end

    R -->|"HTTPS"| FE
    HM -->|"HTTPS"| FE
    CAND -->|"HTTPS"| FE
    FE -->|"HTTPS / REST"| GW
    FE <-->|"WebSocket"| WS
    WS <-->|"Redis Pub/Sub"| RD
    GW -->|"HTTP / REST"| CORE
    CORE <-->|"Redis Pub/Sub"| RD
    CORE -->|"SQL / TCP"| PG
    CORE -->|"AMQP"| MQ
    CORE -->|"S3 API / HTTPS"| S3
    MQ -->|"AMQP"| AI
    AI -->|"SQL / TCP"| PG
    AI -->|"S3 API / HTTPS"| S3
    AI -->|"HTTPS / REST"| OAI
    AI -->|"OAuth2 / REST"| GCAL
    AI -->|"OAuth2 / REST"| MSG
    AI -->|"HTTPS / API"| SGR
```

---

### 4.3 Diagrama C4 — Nivel 2: Contenedores

```mermaid
C4Container
    title Diagrama C4 Nivel 2 — Contenedores del Sistema LTI ATS

    Person(recruiter, "Reclutador", "Gestiona ofertas, pipeline y evaluaciones colaborativas")
    Person(hm, "Hiring Manager", "Evalúa candidatos en tiempo real y participa en paneles de entrevista")
    Person(candidate, "Candidato", "Aplica a ofertas y confirma slots de entrevista")

    System_Boundary(lti, "LTI ATS Platform") {

        Container(frontend, "Frontend SPA", "Next.js / React", "Interfaz principal del sistema. Gestión del pipeline Kanban, scorecards colaborativos y portal público de candidatos")

        Container(ws, "WebSocket Gateway", "Socket.io / Node.js", "Canal bidireccional para la edición síncrona en tiempo real de scorecards compartidos entre evaluadores")

        Container(gateway, "API Gateway", "Kong", "Punto de entrada único. Valida tokens JWT, aplica rate limiting y enruta las peticiones hacia los servicios internos")

        Container(core, "Core API Service", "Node.js + TypeScript", "Núcleo del ATS. Módulos internos: Auth, Jobs, Candidates, Pipeline, Scorecards, Interviews. Expone REST API y publica eventos a Redis")

        Container(queue, "Message Queue", "RabbitMQ", "Desacopla el Core API del AI Service. Persiste tareas de parsing, scoring y scheduling para procesamiento asíncrono")

        Container(ai, "AI & Automation Service", "Python + FastAPI", "Motor de IA: parsing de CVs, anonimización de PII, scoring objetivo de candidatos y Smart Auto-Scheduling de entrevistas via APIs de calendario")

        ContainerDb(postgres, "PostgreSQL", "Base de datos relacional", "Fuente de verdad del sistema. Almacena usuarios, candidatos, ofertas, candidaturas, scorecards, entrevistas y registros de auditoría")

        ContainerDb(redis, "Redis", "Caché + Message Broker", "Caché de sesiones activas y rankings IA. Canal Pub/Sub para propagar eventos de colaboración entre instancias del Core API y el WebSocket Gateway")

        Container(storage, "Object Storage", "AWS S3", "Almacenamiento de CVs en bruto, documentos adjuntos y assets. Referenciados desde PostgreSQL por URL")
    }

    System_Ext(gcal, "Google Calendar API", "Consulta disponibilidad de entrevistadores y crea eventos de entrevista con link de videollamada")
    System_Ext(msgraph, "Microsoft Graph API", "Alternativa empresarial a Google Calendar para organizaciones con ecosistema Microsoft / Outlook")
    System_Ext(openai, "OpenAI API", "LLM externo para parsing estructurado de CVs, detección de entidades PII y scoring inteligente de candidatos")
    System_Ext(sendgrid, "SendGrid / AWS SES", "Envío de emails transaccionales: confirmaciones de candidatura, slots de entrevista y recordatorios automáticos")

    Rel(recruiter, frontend, "Gestiona el ATS", "HTTPS")
    Rel(hm, frontend, "Evalúa candidatos", "HTTPS")
    Rel(candidate, frontend, "Aplica y confirma entrevistas", "HTTPS")
    Rel(recruiter, ws, "Sesión colaborativa de scorecard", "WebSocket")
    Rel(hm, ws, "Sesión colaborativa de scorecard", "WebSocket")

    Rel(frontend, gateway, "Llamadas a la API", "HTTPS / REST")
    Rel(ws, redis, "Publica y suscribe eventos de colaboración", "Redis Pub/Sub")
    Rel(gateway, core, "Enruta peticiones autenticadas", "HTTP / REST")
    Rel(core, redis, "Publica eventos de pipeline y sesión", "Redis Pub/Sub")
    Rel(core, postgres, "Lee y persiste datos del ATS", "SQL / TCP")
    Rel(core, queue, "Encola tareas de IA y scheduling", "AMQP")
    Rel(core, storage, "Sube CVs y documentos adjuntos", "S3 API / HTTPS")
    Rel(queue, ai, "Consume y procesa tareas asíncronas", "AMQP")
    Rel(ai, postgres, "Actualiza scores, PII flags y slots", "SQL / TCP")
    Rel(ai, storage, "Lee CVs en bruto para parsing", "S3 API / HTTPS")
    Rel(ai, openai, "Parsing de CVs y scoring con LLM", "HTTPS / REST")
    Rel(ai, gcal, "Consulta disponibilidad y crea eventos", "OAuth2 / REST")
    Rel(ai, msgraph, "Consulta disponibilidad y crea eventos", "OAuth2 / REST")
    Rel(ai, sendgrid, "Envía confirmaciones y recordatorios", "HTTPS / API")
```

---

*Documento generado en colaboración iterativa · LTI ATS · 2026*
