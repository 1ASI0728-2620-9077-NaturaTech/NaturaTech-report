<p align="center">
  <img src="Images/logotypes/upc-logo.png" alt="Logo de UPC" width="80">
</p>

<div align="center">

Universidad Peruana de Ciencias Aplicadas

Carrera de Ingeniería de Software

**1ASI0728**

**Arquitecturas De Software Emergentes**

NRC

**9077**


**Informe del Trabajo Final**


Docente:

**Jara Palacios, Marino Humberto**

Equipo:

**NaturaTech**

Proyecto:

**PlantSync**

<br>

Integrantes

<table style="border-collapse: collapse; border: none; margin-left: auto; margin-right: auto;">
  <thead>
    <tr>
      <th style="border: none; padding: 6px; text-align: center;">Código</th>
      <th style="border: none; padding: 6px; text-align: center;">Apellidos y Nombres</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: none; padding: 4px; font-weight: bold;">U202219481</td>
      <td style="border: none; padding: 4px;">Alaya Cabrera, Rodrigo</td>
    </tr>
    <tr>
      <td style="border: none; padding: 4px; font-weight: bold;">U202313172</td>
      <td style="border: none; padding: 4px;">Coca Lavado, Carlos Andrés</td>
    </tr>
    <tr>
      <td style="border: none; padding: 4px; font-weight: bold;">U20221G068</td>
      <td style="border: none; padding: 4px;">Almerco Rojas, Jocelyn Damaly</td>
    </tr>
    <tr>
      <td style="border: none; padding: 4px; font-weight: bold;">U202113432</td>
      <td style="border: none; padding: 4px;">La Madrid Lozano, Ivan Jeanpierre</td>
    </tr>
    <tr>
      <td style="border: none; padding: 4px; font-weight: bold;">U202310636</td>
      <td style="border: none; padding: 4px;">Zuñiga Murillo, Diego Sebastian</td>
    </tr>
  </tbody>
</table>

<br>

**Fecha de publicación:** septiembre de 2026

**Período 202620**

</div>
<div style="break-after: page;"></div>


# **Registro de Versiones**

| **Versión** | **Fecha** | **Autor(es)** | **Descripción de modificación** |
|-------------|------------|----------------|---------------------------------|
| 0.1 | 12/09/2026 | Rodrigo Alaya Cabrera | Definición inicial del Solution Profile |
| 0.1 | 12/09/2026 | Carlos Coca Lavado | Analisis de Competidores y Diseño de las entrevistas |
| 0.2 | 13/09/2026 | - | Desarrollo del Solution Profile y planteamiento del problema |
| 0.3 | 14/09/2026 | - | Desarrollo de needfinding, user personas y user task matrix |
| 0.4 | 15/09/2026 |Rodrigo Alaya Cabrera| Desarrollo de entrevistas y análisis del problema |
| 0.5 | 16/09/2026 | - | Desarrollo de Impact Mapping y análisis de competidores |
| 0.6 | 16/09/2026 | Carlos Coca Lavado | Desarrollo de Profile and Preferences Management Context y definición de épicas iniciales |
| 0.7 | 16/09/2026 | - | Desarrollo del Event Storming colaborativo y definición de bounded contexts |
| 0.8 | 16/09/2026 | Carlos Coca Lavado | Definición de segmentos objetivos y Startup Profile |
| 0.9 | 16/09/2026 | - | Desarrollo de diagramas C4 y avance en diseño de base de datos |
| 0.10 | 16/09/2026 | - | Desarrollo de Lean UX Hypothesis y Technical Stories |
| 0.11 | 16/09/2026 | - | Redacción y mejora de épicas y User Stories |
| 0.12 | 17/09/2026 | Rodrigo Alaya Cabrera | Desarrollo de antecedentes, problemática y entrevistas a empresas mineras |
| 0.13 | 19/09/2026 |- | Integración final del informe, ajustes de historias de usuario y validación de entregables |
| 0.14 | 20/09/2026 | - | Desarrollo de Style Guidelines, Information Architecture y sistemas de navegación y búsqueda |
| 0.15 | 24/09/2026 | Rodrigo Alaya Cabrera | Diseño de wireframes, mockups y user flows para Landing Page, Web App, Mobile App e IoT |
| 0.16 | 2/10/2026 | - | Desarrollo de prototipos de aplicaciones e integración del diseño UI/UX de la solución |
| 0.17 — TB2 | 12/11/2026 | Equipo NaturaTech: Rodrigo Alaya Cabrera; Carlos Andrés Coca Lavado; Jocelyn Damaly Almerco Rojas; Ivan Jeanpierre La Madrid Lozano; Diego Sebastian Zuñiga Murillo. Atribución individual de revisión por confirmar | Actualización documental para semana 12: UX, flujos y prototipos; capítulo VII, SCM, Sprint 1, protocolo y fichas guía de validación, pauta de videos, Student Outcome, conclusiones, bibliografía y anexos. Distingue evidencia real de pendientes de entrega |
| 0.18 — TF1 | 29/11/2026 | Revisión documental solicitada por Rodrigo Alaya Cabrera | Incorporación del papel de tecnologías emergentes y propuesta obligatoria de n8n en 4.1.1; documentación de Sprint 2 basada en cuatro repositorios, actualización del alcance móvil y landing, conclusiones de cierre y anexo de evidencia y faltantes verificables |
| 0.19 — TF1 | 29/11/2026 | Revisión integral solicitada por Rodrigo Alaya Cabrera | Cierre de redacción de los siete capítulos en README.md: To-Be, requisitos alineados al contrato, ADD, arquitectura actual, diccionario táctico y diagramas derivados de código/SQL, UX implementada, síntesis de entrevistas y pruebas nuevas web/backend/Flutter. Índice y referencias locales revisados |
<div style="break-after: page;"></div>

## Project Report Collaboration Insights

**TF1 — corte del 29/11/2026.** La revisión incorpora los repositorios de móvil y landing y documenta cambios posteriores a TB2 en 7.2.2.3. Los hashes y mensajes se obtuvieron del historial local; no se actualizaron capturas de Contributors/Pulse ni se comprobaron revisiones de pull requests. La contribución individual y las ceremonias deben sustentarse con sus registros originales, sin extender a todo el equipo la autoría de los commits seleccionados.

**TB2 — semanas 8 a 12.** El corte de revisión del 12/11/2026 conserva el trabajo previo y agrega trazabilidad con la implementación actual. El historial del informe contiene ramas `main`, `develop` y `feature/*`, además del merge `a60165a` del 12/11. Esto acredita integración mediante Git, pero no una adopción completa de GitFlow ni Conventional Commits en todos los repositorios: también existen mensajes de carga manual y merges. La política para nuevos cambios se describe en 7.1.2 y los commits reales en 7.2.1.3. Las imágenes siguientes corresponden al hito previo. El corte TF1 utiliza los hashes y autorías del historial local documentados en 7.2.2, sin presentar esas capturas como analíticos nuevos.

Link del repositorio: https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-report.git

+ TP1:

  Este insight muestra la distribución de los commits realizados por cada integrante del equipo durante el sprint. La evidencia permite visualizar el nivel de participación de los colaboradores y demuestra el uso de control de versiones, así como el trabajo colaborativo y continuo en el desarrollo del proyecto.

<p align="center">
  <img src="Images/insights/insight1.png" alt="insights1" width="500">
</p>

<p align="center">
  <img src="Images/insights/insight2.png" alt="insights1" width="600">
</p>

<div style="break-after: page;"></div>

# Tabla de Contenidos

  - [Student Outcome](#student-outcome)
- [Capítulo 1: Introducción](#capítulo-1-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
      - [User Persona: Interesados en comenzar a cuidar plantas](#user-persona-interesados-en-comenzar-a-cuidar-plantas)
      - [User Persona: Personas con experiencia en el cuidado de plantas](#user-persona-personas-con-experiencia-en-el-cuidado-de-plantas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. Empathy Mapping](#233-empathy-mapping)
      - [2.3.4. As-is Scenario Mapping](#234-as-is-scenario-mapping)
  - [2.4. Ubiquitous Language](#24-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
  - [3.2. User Stories](#32-user-stories)
    - [3.2.1. Technical Stories del contrato implementado](#321-technical-stories-del-contrato-implementado)
  - [3.3. Impact Mapping](#33-impact-mapping)
  - [3.4. Product Backlog](#34-product-backlog)
- [Capítulo IV: Strategic-Level Software Design](#capítulo-iv-strategic-level-software-design)
  - [4.1. Strategic-Level Attribute-Driven Design](#41-strategic-level-attribute-driven-design)
    - [4.1.1. Design Purpose](#411-design-purpose)
    - [4.1.2. Attribute-Driven Design Inputs](#412-attribute-driven-design-inputs)
      - [4.1.2.1. Primary Functionality (Primary User Stories)](#4121-primary-functionality-primary-user-stories)
      - [4.1.2.2. Quality Attribute Scenarios](#4122-quality-attribute-scenarios)
      - [4.1.2.3. Constraints](#4123-constraints)
    - [4.1.3. Architectural Drivers Backlog](#413-architectural-drivers-backlog)
    - [4.1.4. Architectural Design Decisions](#414-architectural-design-decisions)
    - [4.1.5. Quality Attribute Scenario Refinements](#415-quality-attribute-scenario-refinements)
  - [4.2. Strategic-Level Domain-Driven Design](#42-strategic-level-domain-driven-design)
    - [4.2.1. EventStorming](#421-eventstorming)
    - [4.2.2. Candidate Context Discovery](#422-candidate-context-discovery)
    - [4.2.3. Domain Message Flows Modeling](#423-domain-message-flows-modeling)
    - [4.2.4. Bounded Context Canvases](#424-bounded-context-canvases)
    - [4.2.5. Context Mapping](#425-context-mapping)
  - [4.3. Software Architecture](#43-software-architecture)
    - [4.3.1. Software Architecture System Landscape Diagram](#431-software-architecture-system-landscape-diagram)
    - [4.3.2. Software Architecture Context Level Diagrams](#432-software-architecture-context-level-diagrams)
    - [4.3.3. Software Architecture Container Level Diagrams](#433-software-architecture-container-level-diagrams)
    - [4.3.4. Software Architecture Deployment Diagrams](#434-software-architecture-deployment-diagrams)
- [Capítulo V: Tactical-Level Software Design](#capítulo-v-tactical-level-software-design)
  - [5.1. Bounded Context: IAM](#51-bounded-context-iam)
    - [5.1.1. Domain Layer](#511-domain-layer)
    - [5.1.2. Interface Layer](#512-interface-layer)
    - [5.1.3. Application Layer](#513-application-layer)
    - [5.1.4. Infrastructure Layer](#514-infrastructure-layer)
    - [5.1.5. Bounded Context Software Architecture Component Level Diagrams](#515-bounded-context-software-architecture-component-level-diagrams)
    - [5.1.6. Bounded Context Software Architecture Code Level Diagrams](#516-bounded-context-software-architecture-code-level-diagrams)
      - [5.1.6.1. Bounded Context Domain Layer Class Diagrams](#5161-bounded-context-domain-layer-class-diagrams)
      - [5.1.6.2. Bounded Context Database Design Diagram](#5162-bounded-context-database-design-diagram)
  - [5.2. Bounded Context: Profiles](#52-bounded-context-profiles)
    - [5.2.1. Domain Layer](#521-domain-layer)
    - [5.2.2. Interface Layer](#522-interface-layer)
    - [5.2.3. Application Layer](#523-application-layer)
    - [5.2.4. Infrastructure Layer](#524-infrastructure-layer)
    - [5.2.5. Bounded Context Software Architecture Component Level Diagrams](#525-bounded-context-software-architecture-component-level-diagrams)
    - [5.2.6. Bounded Context Software Architecture Code Level Diagrams](#526-bounded-context-software-architecture-code-level-diagrams)
      - [5.2.6.1. Bounded Context Domain Layer Class Diagrams](#5261-bounded-context-domain-layer-class-diagrams)
      - [5.2.6.2. Bounded Context Database Design Diagram](#5262-bounded-context-database-design-diagram)
  - [5.3. Bounded Context: PlantProfiles](#53-bounded-context-plantprofiles)
    - [5.3.1. Domain Layer](#531-domain-layer)
    - [5.3.2. Interface Layer](#532-interface-layer)
    - [5.3.3. Application Layer](#533-application-layer)
    - [5.3.4. Infrastructure Layer](#534-infrastructure-layer)
    - [5.3.5. Bounded Context Software Architecture Component Level Diagrams](#535-bounded-context-software-architecture-component-level-diagrams)
    - [5.3.6. Bounded Context Software Architecture Code Level Diagrams](#536-bounded-context-software-architecture-code-level-diagrams)
      - [5.3.6.1. Bounded Context Domain Layer Class Diagrams](#5361-bounded-context-domain-layer-class-diagrams)
      - [5.3.6.2. Bounded Context Database Design Diagram](#5362-bounded-context-database-design-diagram)
  - [5.4. Bounded Context: IoT Management](#54-bounded-context-iot-management)
    - [5.4.1. Domain Layer](#541-domain-layer)
    - [5.4.2. Interface Layer](#542-interface-layer)
    - [5.4.3. Application Layer](#543-application-layer)
    - [5.4.4. Infrastructure Layer](#544-infrastructure-layer)
    - [5.4.5. Bounded Context Software Architecture Component Level Diagrams](#545-bounded-context-software-architecture-component-level-diagrams)
    - [5.4.6. Bounded Context Software Architecture Code Level Diagrams](#546-bounded-context-software-architecture-code-level-diagrams)
      - [5.4.6.1. Bounded Context Domain Layer Class Diagrams](#5461-bounded-context-domain-layer-class-diagrams)
      - [5.4.6.2. Bounded Context Database Design Diagram](#5462-bounded-context-database-design-diagram)
  - [5.5. Bounded Context: CareScheduling](#55-bounded-context-carescheduling)
    - [5.5.1. Domain Layer](#551-domain-layer)
    - [5.5.2. Interface Layer](#552-interface-layer)
    - [5.5.3. Application Layer](#553-application-layer)
    - [5.5.4. Infrastructure Layer](#554-infrastructure-layer)
    - [5.5.5. Bounded Context Software Architecture Component Level Diagrams](#555-bounded-context-software-architecture-component-level-diagrams)
    - [5.5.6. Bounded Context Software Architecture Code Level Diagrams](#556-bounded-context-software-architecture-code-level-diagrams)
      - [5.5.6.1. Bounded Context Domain Layer Class Diagrams](#5561-bounded-context-domain-layer-class-diagrams)
      - [5.5.6.2. Bounded Context Database Design Diagram](#5562-bounded-context-database-design-diagram)
  - [5.6. Bounded Context: Inteligencia Botánica y Análisis Externo](#56-bounded-context-inteligencia-botánica-y-análisis-externo)
    - [5.6.1. Domain Layer](#561-domain-layer)
    - [5.6.2. Interface Layer](#562-interface-layer)
    - [5.6.3. Application Layer](#563-application-layer)
    - [5.6.4. Infrastructure Layer](#564-infrastructure-layer)
    - [5.6.5. Bounded Context Software Architecture Component Level Diagrams](#565-bounded-context-software-architecture-component-level-diagrams)
    - [5.6.6. Bounded Context Software Architecture Code Level Diagrams](#566-bounded-context-software-architecture-code-level-diagrams)
      - [5.6.6.1. Bounded Context Domain Layer Class Diagrams](#5661-bounded-context-domain-layer-class-diagrams)
      - [5.6.6.2. Bounded Context Database Design Diagram](#5662-bounded-context-database-design-diagram)
  - [5.7. Bounded Context: PlantGuidance](#57-bounded-context-plantguidance)
    - [5.7.1. Domain Layer](#571-domain-layer)
    - [5.7.2. Interface Layer](#572-interface-layer)
    - [5.7.3. Application Layer](#573-application-layer)
    - [5.7.4. Infrastructure Layer](#574-infrastructure-layer)
    - [5.7.5. Bounded Context Software Architecture Component Level Diagrams](#575-bounded-context-software-architecture-component-level-diagrams)
    - [5.7.6. Bounded Context Software Architecture Code Level Diagrams](#576-bounded-context-software-architecture-code-level-diagrams)
      - [5.7.6.1. Bounded Context Domain Layer Class Diagrams](#5761-bounded-context-domain-layer-class-diagrams)
      - [5.7.6.2. Bounded Context Database Design Diagram](#5762-bounded-context-database-design-diagram)
  - [5.8. Bounded Context: EcoRewards y Web3](#58-bounded-context-ecorewards-y-web3)
    - [5.8.1. Domain Layer](#581-domain-layer)
    - [5.8.2. Interface Layer](#582-interface-layer)
    - [5.8.3. Application Layer](#583-application-layer)
    - [5.8.4. Infrastructure Layer](#584-infrastructure-layer)
    - [5.8.5. Bounded Context Software Architecture Component Level Diagrams](#585-bounded-context-software-architecture-component-level-diagrams)
    - [5.8.6. Bounded Context Software Architecture Code Level Diagrams](#586-bounded-context-software-architecture-code-level-diagrams)
      - [5.8.6.1. Bounded Context Domain Layer Class Diagrams](#5861-bounded-context-domain-layer-class-diagrams)
      - [5.8.6.2. Bounded Context Database Design Diagram](#5862-bounded-context-database-design-diagram)
- [Capítulo VI: Solution UI/UX Design](#capítulo-vi-solution-uiux-design)
  - [6.1. Style Guidelines](#61-style-guidelines)
    - [6.1.1. General Style Guidelines](#611-general-style-guidelines)
    - [6.1.2. Web, Mobile and IoT Style Guidelines](#612-web-mobile-and-iot-style-guidelines)
  - [6.2. Information Architecture](#62-information-architecture)
    - [6.2.1. Organization Systems](#621-organization-systems)
    - [6.2.2. Labeling Systems](#622-labeling-systems)
    - [6.2.3. SEO Tags, Meta Tags and ASO Elements](#623-seo-tags-meta-tags-and-aso-elements)
    - [6.2.4. Searching Systems](#624-searching-systems)
    - [6.2.5. Navigation Systems](#625-navigation-systems)
  - [6.3. Landing Page UI Design](#63-landing-page-ui-design)
    - [6.3.1. Landing Page Wireframe](#631-landing-page-wireframe)
    - [6.3.2. Landing Page Mock-up](#632-landing-page-mock-up)
  - [6.4. Applications UX/UI Design](#64-applications-uxui-design)
    - [6.4.1. Applications Wireframes](#641-applications-wireframes)
      - [6.4.1.1. Web Applications Wireframes](#6411-web-applications-wireframes)
      - [6.4.1.2. Mobile Applications Wireframes](#6412-mobile-applications-wireframes)
    - [6.4.2. Applications Wireflow Diagrams](#642-applications-wireflow-diagrams)
      - [6.4.2.1. Web Applications Wireflow Diagrams](#6421-web-applications-wireflow-diagrams)
      - [6.4.2.2. Mobile Applications Wireflow Diagrams](#6422-mobile-applications-wireflow-diagrams)
    - [6.4.3. Applications Mock-ups](#643-applications-mock-ups)
    - [6.4.4. Applications User Flow Diagrams](#644-applications-user-flow-diagrams)
  - [6.5. Applications Prototyping](#65-applications-prototyping)
  - [6.6. IoT Device Design](#66-iot-device-design)
    - [6.6.1. Criterios de Diseño Físico e Introducción](#661-criterios-de-diseño-físico-e-introducción)
    - [6.6.2. Relación con la Arquitectura de Información y Guía de Estilos](#662-relación-con-la-arquitectura-de-información-y-guía-de-estilos)
    - [6.6.3. Diseño de Circuito (Hardware Architecture)](#663-diseño-de-circuito-hardware-architecture)
    - [6.6.4. Flujos de Interacción del Prototipo](#664-flujos-de-interacción-del-prototipo)
- [Capítulo VII: Product Implementation, Validation & Deployment](#capítulo-vii-product-implementation-validation--deployment)
  - [7.1. Software Configuration Management](#71-software-configuration-management)
    - [7.1.1. Software Development Environment Configuration](#711-software-development-environment-configuration)
    - [7.1.2. Source Code Management](#712-source-code-management)
    - [7.1.3. Source Code Style Guide & Conventions](#713-source-code-style-guide--conventions)
    - [7.1.4. Software Deployment Configuration](#714-software-deployment-configuration)
  - [7.2. Solution Implementation](#72-solution-implementation)
    - [7.2.1. Sprint 1](#721-sprint-1)
      - [7.2.1.1. Sprint Planning 1](#7211-sprint-planning-1)
      - [7.2.1.2. Sprint Backlog 1](#7212-sprint-backlog-1)
      - [7.2.1.3. Development Evidence for Sprint Review](#7213-development-evidence-for-sprint-review)
      - [7.2.1.4. Testing Suite Evidence for Sprint Review](#7214-testing-suite-evidence-for-sprint-review)
      - [7.2.1.5. Execution Evidence for Sprint Review](#7215-execution-evidence-for-sprint-review)
      - [7.2.1.6. Services Documentation Evidence for Sprint Review](#7216-services-documentation-evidence-for-sprint-review)
      - [7.2.1.7. Software Deployment Evidence for Sprint Review](#7217-software-deployment-evidence-for-sprint-review)
      - [7.2.1.8. Team Collaboration Insights during Sprint](#7218-team-collaboration-insights-during-sprint)
    - [7.2.2. Sprint 2](#722-sprint-2)
      - [7.2.2.1. Sprint Planning 2](#7221-sprint-planning-2)
      - [7.2.2.2. Sprint Backlog 2](#7222-sprint-backlog-2)
      - [7.2.2.3. Development Evidence for Sprint Review](#7223-development-evidence-for-sprint-review)
      - [7.2.2.4. Testing Suite Evidence for Sprint Review](#7224-testing-suite-evidence-for-sprint-review)
      - [7.2.2.5. Execution Evidence for Sprint Review](#7225-execution-evidence-for-sprint-review)
      - [7.2.2.6. Services Documentation Evidence for Sprint Review](#7226-services-documentation-evidence-for-sprint-review)
      - [7.2.2.7. Software Deployment Evidence for Sprint Review](#7227-software-deployment-evidence-for-sprint-review)
      - [7.2.2.8. Team Collaboration Insights during Sprint](#7228-team-collaboration-insights-during-sprint)
  - [7.3. Validation Interviews](#73-validation-interviews)
    - [7.3.1. Diseño de Entrevistas](#731-diseño-de-entrevistas)
    - [7.3.2. Registro de Entrevistas](#732-registro-de-entrevistas)
    - [7.3.3. Evaluaciones según heurísticas](#733-evaluaciones-según-heurísticas)
  - [7.4. Video About-the-Product](#74-video-about-the-product)
- [Conclusiones](#conclusiones)
  - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Anexo A: Procedencia de evidencia TF1](#anexo-a-procedencia-de-evidencia-tf1)
  - [Anexo B: Evidencias de entrega que requieren cierre](#anexo-b-evidencias-de-entrega-que-requieren-cierre)

<div style="break-after: page;"></div>

## Student Outcome

**Actualización TF1.** La documentación de Sprint 2 comunica el alcance de cuatro productos y diferencia implementación, ejecución local y despliegue. El apartado 4.1.1 explica tecnologías emergentes para una audiencia académica y justifica n8n mediante un proceso concreto. Estos son artefactos de comunicación escrita del proyecto; la atribución por integrante y la comunicación oral TF1 deben completarse con revisiones e intervenciones verificables. Se conserva a continuación el registro histórico del equipo, sin inventar testimonios ni declarar el logro individual de todos sus miembros.

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC-Student Outcome 3**

**Criterio:** *Capacidad de comunicarse efectivamente con un rango de audiencias*. En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC-Student Outcome 3.

**Evidencia escrita por integrante y alcance de comunicación oral.** El historial del repositorio del informe permite identificar los siguientes aportes. Las declaraciones históricas del cuadro posterior se conservan como registro del equipo. Los enlaces de About-the-Team y del producto están al cierre; no se asignan timings ni resultados de exposición individual que no se hayan contrastado.

| Integrante | Evidencia escrita localizable | Relación con el criterio de comunicación |
|---|---|---|
| Rodrigo Alaya Cabrera | Commits de los cuatro productos seleccionados en 7.2.2.3 y documentación técnica de sus README | Explica integración entre clientes, API y proveedores y conecta los artefactos con el informe |
| Jocelyn Damaly Almerco Rojas | `e3ef3a5`, 12/11/2026, docs: Modificación del cap 7; `13af159`, 05/10/2026, actualización de bounded contexts | Documentación de implementación y organización del diseño para lectura técnica |
| Diego Sebastian Zuñiga Murillo | `de7c962`, 12/11/2026, Update README.md; `c290c69`, 12/11/2026, Add files via upload | Evolución del informe y sus archivos; el mensaje no basta para atribuirle pruebas o exposición |
| Carlos Andrés Coca Lavado | `e851d69`, 05/10/2026, feat: update Student Outcome | Desarrollo del registro escrito de acciones y resultados del equipo |
| Ivan Jeanpierre La Madrid Lozano | Perfil y declaraciones históricas conservadas en el informe | No se identificó una autoría inequívoca en el historial consultado; no se le atribuyen commits de otras cuentas |

**Conclusión grupal de cierre.** El informe comunica necesidades, requisitos, diseño y evidencia de implementación para lectores técnicos y académicos. La trazabilidad escrita se apoya en artefactos versionados. La contribución oral se sustenta en los materiales audiovisuales aportados por el equipo y requiere contrastar las intervenciones individuales antes de certificar el logro de cada participante.

<table>
    <thead>
        <tr>
            <th>Criterio específico</th>
            <th>Acciones realizadas</th>
            <th>Conclusiones</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Comunico oralmente mis ideas y resultados con objetividad a personas de distintas especialidades y niveles, en el marco del proyecto de ingeniería.</td>
            <td>
                <b>AV1:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Presenté la propuesta PlantSync y expliqué las decisiones iniciales que guiaron el trabajo. También establecí la base del informe y expuse cómo se organizaba el proyecto.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Compartí con el equipo las ideas y observaciones que aporté al informe, procurando explicar su relación con las necesidades de los usuarios.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Expliqué las ideas y aportes que incorporé al informe y participé en el intercambio de propuestas del equipo.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Comuniqué al equipo mis aportes al informe y expliqué los puntos que ayudé a organizar y documentar.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Expliqué las contribuciones que realicé al informe y coordiné con el equipo la forma de presentarlas.<br><br>
                <b>TB1:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Expliqué la aplicación completa que desarrollé individualmente y su relación con los requisitos y el diseño documentados en el informe.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Presenté los apartados del informe en los que colaboré y expliqué cómo apoyaban la comprensión de la solución. Mi aporte fue documental; no desarrollé la aplicación.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Expliqué el contenido del informe que ayudé a preparar y cómo se relacionaba con la propuesta PlantSync. Mi aporte fue documental; no desarrollé la aplicación.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Comuniqué los aportes que realicé al informe y expliqué su relación con el proyecto. Mi aporte fue documental; no desarrollé la aplicación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Expliqué las partes del informe en las que colaboré. Mi aporte fue documental; no desarrollé la aplicación.<br><br>
                <b>AV2:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Expliqué los avances de la aplicación que desarrollé y cómo la documentación permitía entender sus componentes y su funcionamiento.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Comuniqué los avances y ajustes del informe en los que colaboré, usando los términos del proyecto para que el equipo pudiera revisarlos.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Expliqué los aportes que incorporé al informe y atendí las observaciones del equipo durante su revisión.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Presenté los cambios del informe en los que participé y expliqué su relación con los demás contenidos.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Compartí con el equipo el estado de mi colaboración documental y las observaciones que ayudé a integrar.<br><br>
                <b>TB2:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Expliqué el estado de la aplicación y la base del informe, distinguiendo lo implementado de lo que quedaba pendiente de validar.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Expliqué los apartados del informe en los que colaboré y distinguí la evidencia disponible de los aspectos pendientes.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Presenté mis aportes al informe y expliqué cómo contribuían a comunicar el estado del proyecto.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Comuniqué los cambios documentales en los que colaboré y expliqué la información que aún requería verificación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Expliqué mi colaboración en el informe y la importancia de mantener claras las evidencias y los pendientes.
            </td>
            <td>
                <b>Conclusión:</b> Concluimos que explicar el proyecto con claridad requiere relacionar la aplicación con los requisitos y el informe, y diferenciar lo implementado de lo que aún debe comprobarse. Reconozco el desarrollo individual de la aplicación por parte de Rodrigo y la colaboración documental del resto del equipo.
            </td>
        </tr>
        <tr>
            <td>Comunico por escrito mis ideas y resultados con objetividad a personas de distintas especialidades y niveles, en el marco del proyecto de ingeniería de software.</td>
            <td>
                <b>AV1:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Redacté la base del informe y organicé su estructura inicial. Además, desarrollé individualmente la aplicación; documenté la solución para que sus objetivos y componentes pudieran comprenderse.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Colaboré en la redacción y revisión del informe, aportando contenido y ajustes coordinados con el equipo. No desarrollé la aplicación.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Colaboré en la elaboración y revisión del informe, aportando contenido y correcciones acordadas con el equipo. No desarrollé la aplicación.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Apoyé la redacción y organización del informe, revisando que mis aportes quedaran claros y relacionados con el proyecto. No desarrollé la aplicación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Colaboré en la preparación y revisión del informe, coordinando mis aportes con el resto del equipo. No desarrollé la aplicación.<br><br>
                <b>TB1:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Documenté la aplicación que implementé y preparé la base de las secciones técnicas del informe para comunicar su estructura y funcionamiento.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Revisé y complementé el informe en las partes acordadas con el equipo, procurando que la información fuera comprensible y consistente. No desarrollé la aplicación.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Aporté redacción y revisión al informe, coordinando los cambios con el equipo para mantener una presentación coherente. No desarrollé la aplicación.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Colaboré en la organización y actualización del informe para facilitar la lectura de los contenidos del proyecto. No desarrollé la aplicación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Apoyé la revisión y preparación del informe según las tareas coordinadas con el equipo. No desarrollé la aplicación.<br><br>
                <b>AV2:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Actualicé la documentación de la aplicación y mantuve la relación entre sus componentes y la base del informe.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Colaboré en la revisión y mejora de la redacción del informe, atendiendo las observaciones acordadas. No desarrollé la aplicación.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Revisé y complementé el informe con los aportes que coordiné con el equipo. No desarrollé la aplicación.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Apoyé la actualización y organización del informe para que sus secciones mantuvieran continuidad. No desarrollé la aplicación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Colaboré en la revisión del informe y en la incorporación de ajustes coordinados. No desarrollé la aplicación.<br><br>
                <b>TB2:</b><br><br>
                <b>Rodrigo Alaya Cabrera:</b> Integré la documentación de cierre de la aplicación y distinguí los resultados comprobados de los pendientes de validación.<br><br>
                <b>Jocelyn Damaly Almerco Rojas:</b> Colaboré en la revisión y consolidación del informe, cuidando que las afirmaciones estuvieran respaldadas por la evidencia disponible. No desarrollé la aplicación.<br><br>
                <b>Carlos Andrés Coca Lavado:</b> Apoyé la revisión y consolidación del informe para comunicar con claridad el estado del proyecto. No desarrollé la aplicación.<br><br>
                <b>Diego Sebastian Zuñiga Murillo:</b> Colaboré en la organización y actualización del informe, procurando mantener la coherencia entre sus secciones. No desarrollé la aplicación.<br><br>
                <b>Ivan Jeanpierre La Madrid Lozano:</b> Contribuí a la revisión final del informe y a la incorporación de ajustes acordados. No desarrollé la aplicación.
            </td>
            <td>
                <b>Conclusión:</b> Concluimos que el informe permitió comunicar los objetivos, el diseño y el estado del proyecto a lectores técnicos y académicos. Rodrigo desarrolló la aplicación y estableció la base documental; los demás integrantes colaboramos en la preparación y revisión del informe. Esta distribución deja explícita la autoría de la implementación y reconoce el aporte documental del equipo.
            </td>
        </tr>
    </tbody>
</table>

</div>
<div style="break-after: page;"></div>


# Capítulo 1: Introducción
## 1.1. Startup Profile
### 1.1.1. Descripción de la startup
Nuestra startup, NatureTech, se establece con la misión de ofrecer soluciones tecnológicas para el mantenimiento de plantas en hogares, aprovechando al máximo las tecnologías IoT para promover un cambio positivo en el medio ambiente.

Nuestro producto, PlantSync, es un servicio digital accesible desde aplicaciones web y móvil que facilita a los usuarios el seguimiento y cuidado de sus plantas. Proporciona información en tiempo real sobre las condiciones ambientales, recomendaciones personalizadas de riego y fertilización, alertas automáticas, guías de cuidado e identificación de plantas mediante fotografías. Nuestro compromiso es fomentar la responsabilidad ambiental mientras contribuimos a la sostenibilidad.

**Misión**:
Nuestra misión es facilitar el cuidado de plantas en el hogar mediante soluciones tecnológicas accesibles e inteligentes. Nos comprometemos a proporcionar herramientas personalizadas que permitan a nuestros usuarios mantener sus plantas saludables mientras fortalecen su conexión con el medio ambiente.

**Visión**:
En un período de cinco años, NatureTech alcanzará la posición de vanguardia en el mercado de soluciones tecnológicas para el cuidado de plantas en el hogar. PlantSync se consolidará como la aplicación de referencia para entusiastas de la jardinería hogareña en América Latina, quienes buscan mantener sus plantas saludables y vibrantes. Nos destacaremos por la excelencia, la asequibilidad y la originalidad de nuestras soluciones.

**Valores**:
Promovemos la ecología como prioridad, la innovación tecnológica como motor de cambio y la eficiencia operativa como resultado. Nos comprometemos con la confiabilidad de nuestros sistemas, la prevención de contaminacion y la protección de la vida en cualquier entorno y medio.

### 1.1.2. Perfiles de integrantes del equipo

|  Nombres y Apellidos |    Codigo   | Descripción | Foto |
|----------------------|-------------|-------------|------|
| Jocelyn Damaly  Almerco Rojas | u20221G068  | Soy estudiante de Ingeniería de Software, con conocimientos en lenguajes como C++, SQL, HTML, CSS y JavaScript. Durante mi formación académica he fortalecido mis habilidades en análisis lógico, documentación técnica y diseño estructurado de software, además de adquirir conocimientos básicos en frameworks como Angular y Vue.js para el desarrollo frontend. Me interesa seguir desarrollando mis competencias en programación y participar en proyectos que me permitan aplicar buenas prácticas de desarrollo y mejorar la calidad de las soluciones tecnológicas. Me considero una persona responsable y comprometida con el aprendizaje continuo. |  ![Foto primero](Images/members/fotoJocy.png)  |
| Diego Sebastian Zuñiga Murillo |  U202310636  | Soy estudiante de la carrera de Ingeniería de Software, con interés en el diseño de arquitecturas de software, modelado de sistemas y la aplicación de buenas prácticas de desarrollo. A lo largo de mi formación he fortalecido mis habilidades en análisis técnico, gestión de requerimientos y trabajo colaborativo. Me motiva participar en proyectos innovadores que integren tecnologías emergentes para ofrecer soluciones eficientes y de alto impacto, manteniendo un firme compromiso con la calidad y la mejora continua. | ![Foto segundo](Images/members/foto-segundo.png)|
| Rodrigo Alaya Cabrera |  U202219481  | Soy una persona responsable, comprometida con mis objetivos y con gran disposición para aprender continuamente. Me adapto con facilidad al trabajo en equipo, aportando ideas y soluciones. Valoro mucho la eficiencia, la ética profesional y la mejora constante. Me esfuerzo por entregar siempre resultados de calidad, gestionando mis tareas con orden y enfoque. |  ![Foto Alaya](Images/members/fotoAlaya.JPG)  |
| Carlos Andrés Coca Lavado  | U202313172  | Mi Nombre es Carlos Andrés Coca, tengo 20 años, actualmente me encuentro cursando el octavo ciclo de la carrera de Ingeniería de Software. Cuento con conocimientos en C++, Python y HTML. y desde muy joven me ha interesado el desarrollo Web. Teniendo en cuenta el gran impacto que presentan a día de hoy las novedosas soluciones presentadas. | ![Foto cuarto](Images/members/foto-cr7.jpg)  |
<div style="break-after: page;"></div>

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

El proyecto aborda la organización del cuidado de plantas domésticas. Las entrevistas registradas en el capítulo II describen necesidades de orientación, recordatorios y consulta de condiciones de la planta. Para una persona principiante, el problema es comprender qué cuidado realizar y mantener una rutina. Para una persona con experiencia, se añade la necesidad de organizar varias plantas y consultar información sin depender de registros dispersos.




**Tabla N°1**
*Antecedentes y problemática*

| Dimensión 5W+2H | Delimitación de PlantSync |
|---|---|
| Who — quién | Personas principiantes y experimentadas en el cuidado doméstico de plantas; sus perfiles se desarrollan en 1.3 y 2.3 |
| What — qué | Dificultad para centralizar datos, programar cuidados, consultar historial y relacionar observaciones con acciones |
| Where — dónde | Interacción desde navegador y teléfono; plantas del entorno doméstico representadas mediante fichas y nodos asociados |
| When — cuándo | Registro inicial, planificación de una tarea, revisión de datos y consulta de una duda o fotografía |
| Why — por qué | El registro manual y las consultas aisladas separan información que el cuidador necesita revisar conjuntamente |
| How — cómo se aborda | Landing de presentación, web y móvil conectados con una API que administra plantas, tareas, telemetría, orientación y recompensas |
| How much — alcance cuantificable | Cuatro proyectos de producto revisados y cinco integrantes identificados en la carátula; no se cuenta con una medición longitudinal de supervivencia, ahorro de agua o retorno económico |

**Nota.** Elaboración propia.








La solución implementada concentra identidad, propiedad y reglas en una API Spring Boot. Vue y Flutter proporcionan los recorridos de gestión, mientras que la landing presenta el producto. El análisis fotográfico y el asistente consumen Gemini desde el servidor; el simulador IoT permite representar lecturas y recibos; el módulo de recompensas incorpora firma de billetera y emisión de medallas en Sepolia según su configuración.

El alcance no garantiza supervivencia de plantas ni precisión diagnóstica. La IA ofrece orientación y sus propuestas de acciones requieren confirmación y validaciones deterministas. Las medallas representan el cumplimiento de reglas de telemetría definidas por el proyecto; no constituyen moneda ni una certificación de salud vegetal.

**Recursos y costos.** Los archivos revisados documentan configuración para Netlify, Render y MySQL/Aiven, además de Gemini y acceso RPC a Sepolia. No incluyen facturas, tarifas contratadas ni un presupuesto aprobado. Por ello no se presentan precios de hardware, licencias o remuneraciones como costos reales del proyecto. El prototipo de dispositivo de 6.6 se conserva como artefacto de diseño y no como evidencia de una compra o instalación física.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

Nuestra plataforma integral de cuidado botánico fue diseñada para lograr que los usuarios mantengan la salud de sus plantas de forma óptima, eliminando la carga cognitiva del cuidado mediante tecnologías disruptivas. Hemos observado que los servicios actuales del mercado no interpretan efectivamente las señales bióticas, carecen de diagnósticos visuales precisos y no fomentan la constancia a largo plazo, dificultando la organización y continuidad de los cuidados. ¿Cómo podríamos mejorar nuestra plataforma para que nuestros clientes tengan más éxito evaluando la facilidad para registrar plantas, organizar cuidados y consultar orientación?

**Aspectos Específicos:**
+ **Domain:** Smart Gardening integrando IoT, Inteligencia Artificial Activa y Tecnologías Descentralizadas (Web3).
+ **Customer Segments:** Entusiastas novatos y cuidadores experimentados de plantas domésticas.
+ **Pain Points:** Incertidumbre al diagnosticar visualmente enfermedades botánicas, falta de tiempo para actuar físicamente sobre la planta y desmotivación con el paso de las semanas.
+ **Gap:** Inexistencia de soluciones que unifiquen sensores/actuadores (IoT) con diagnósticos fotográficos (Computer Vision), delegación autónoma de tareas (AI Agents) y sistemas de retención gamificados (Web3).
+ **Visión/Strategy:** Ecosistema multicomponente que democratice el cuidado botánico de precisión trasladando la carga de decisiones de la mente humana a un agente de inteligencia artificial con capacidades de actuación física.
+ **Initial Segment:** Entusiastas novatos con el hobby del cuidado de plantas y agendas apretadas.

#### 1.2.2.2. Lean UX Assumptions

<h5>Business Assumptions</h5>

1. **Creemos que nuestros clientes tienen la necesidad de:** Mantener sus plantas saludables sin requerir conocimientos botánicos avanzados ni invertir tiempo excesivo en diagnósticos manuales.
2. **Estas necesidades pueden resolverse con:** Una plataforma que integre sensores ambientales, diagnósticos fotográficos con Inteligencia Artificial, y un Agente Autónomo que accione sistemas de luz o riego, complementado con recompensas gamificadas en Web3.
3. **Nuestro clientes iniciales son (o serán):** Entusiastas novatos que han sufrido la muerte de sus plantas por no saber qué enfermedad tenían.
4. **El valor número uno que un cliente quiere obtener de nuestro servicio es:** Organizar y comprender los cuidados de sus plantas. Beneficios adicionales: orientación por fotografía, propuestas supervisadas desde el asistente y seguimiento de medallas digitales. Es una hipótesis de valor, no una garantía de resultados biológicos.
5. **Obtendremos la mayoría de nuestros clientes a través de:** La Landing Page del proyecto y marketing de contenidos destacando el uso de IA aplicada a la ecología hogareña.
6. **Ganaremos dinero mediante:** La venta de los nodos hardware IoT y suscripciones premium para interacciones ilimitadas con el Agente de Inteligencia Artificial.
7. **Nuestra competencia principal en el mercado será:** Aplicaciones genéricas de recordatorios de riego e identificadores básicos de plantas. Les ganaremos debido a: La integración total entre diagnóstico visual, ejecución autónoma en el hogar y gamificación criptográfica.
8. **El mayor riesgo de nuestro producto es:** Que los usuarios no confíen en delegar acciones físicas a una IA en su hogar. Resolveremos esto a través de: Un historial transparente y notificaciones push preventivas antes de que la IA tome una decisión.
9. **Otras supocisiones:** Que los usuarios cuentan con conectividad WiFi estable en el lugar donde ubican sus plantas.

<h5>User Assumptions</h5>

1. **¿Quién es el usuario?:** Personas urbanas con poco tiempo libre que sufren ansiedad al ver deteriorarse sus plantas por falta de conocimiento empírico.
2. **¿Dónde encaja nuestro producto en su trabajo o vida?:** Integrándose como un jardinero virtual autónomo en su bolsillo y en su hogar.
3. **¿Qué problemas resuelve nuestro producto?:** La confusión ante los síntomas visuales de enfermedades botánicas, el olvido de cuidados básicos y la falta de estímulo para crear el hábito del cuidado.
4. **¿Cuándo y cómo se utiliza nuestro producto?:** Diariamente a través del chat de la app móvil para conversar con el Agente IA, tomar fotos para diagnósticos instantáneos, y visualizar su colección de Eco-Tokens.
5. **¿Qué características (features) son importantes?:** Diagnóstico preciso por cámara (Computer Vision), el Chatbot Activo (AI Agent) para ejecutar riego/luz remotamente, y el Dashboard de recompensas Web3.
6. **¿Cómo debería verse y comportarse nuestro producto?:** Debe ser intuitivo, educativo y con un tono entusiasta que refuerce el éxito del usuario en su hobby.

#### 1.2.2.3. Lean UX Hypothesis Statements


<h4>Hypothesis Statement 01</h4>

Creemos que los expertos y principiantes cuidadores de plantas necesitan una plataforma con monitoreo automatizado mediante sensores IoT y Edge Computing que les permita conocer el estado real de sus plantas, midiendo factores como la humedad del suelo y la temperatura ambiental, sin depender exclusivamente de la observación visual. Sabremos que hemos tenido éxito cuando la tasa de adopción activa, comprendida por los usuarios que registran al menos una planta, vinculan un nodo IoT y mantienen la telemetría funcionando por más de 14 días consecutivos, se encuentre alrededor del 70% del total de usuarios registrados en la plataforma.


<h4>Hypothesis Statement 02</h4>

Creemos que complementar los datos de los sensores con diagnósticos instantáneos mediante Visión Computacional a partir de fotografías tomadas por el usuario ayudará a identificar enfermedades con mayor precisión que las guías tradicionales. Sabremos que esto es cierto cuando al menos el 70% de los usuarios con sensores instalados utilice la funcionalidad de análisis de imágenes y reporte una mejora visible en la salud de sus plantas tras aplicar las recomendaciones durante 2 semanas.

<h4>Hypothesis Statement 03</h4>
Creemos que la visualización en tiempo real de la telemetría sumada a la capacidad de delegar acciones físicas, como la activación de luces o riego, a un Agente Autónomo de Inteligencia Artificial será de gran ayuda para que los usuarios con poco tiempo mantengan rutinas de cuidado efectivas. Sabremos que esto es cierto cuando al menos el 40% de los usuarios interactúe con el asistente inteligente para automatizar tareas al menos 3 veces por semana.


<h4>Hypothesis Statement 04</h4>
Creemos que la implementación de un sistema de recompensas basado en Web3 y Smart Contracts, donde se otorgan medallas digitales denominadas Eco-Tokens por mantener la salud óptima de las plantas, será el mayor incentivo para la constancia de los principiantes. Sabremos que esto es cierto cuando los usuarios que acumulan recompensas en la blockchain demuestren una tasa de interacción con la plataforma un 30% superior a los usuarios que únicamente se guían por alertas estáticas del sistema.

#### 1.2.2.4. Lean UX Canvas




**Figura N°1**
*Lean UX Canvas*

<p align="center">

    <img src="Images/canvas/leanux.png" alt="leanux" width="850px" height="450px"/>


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






[Enlace al tablero en Miro](https://miro.com/app/board/uXjVHfgR13k=/?share_link_id=679214059458)


<div style="page-break-before: always;"></div>

## 1.3. Segmentos objetivo

Según Revista Economía (2020), los peruanos realizaron más de cincuenta y un mil búsquedas en línea relacionadas con áreas verdes entre los meses de enero y octubre. De estas consultas, un sesenta y seis por ciento correspondía al mantenimiento y mejora de jardines en el hogar. Además, el sesenta y cuatro por ciento de las personas que realizaron estas búsquedas tenían entre treinta y cuatro y cincuenta años. Esta tendencia nos indica de manera clara que existen segmentos con poder adquisitivo dispuestos a adoptar soluciones tecnológicas para facilitar el cuidado de sus espacios naturales domésticos.

<h3>Principiantes cuidadores de plantas</h3>

Personas interesadas en iniciarse en el cuidado de plantas que buscan evitar el fracaso inicial mediante tecnología sencilla.

<h5>Características demográficas:</h5>

  - Edad: De 18 a 45 años.

  - Ubicación: Residentes de zonas urbanas, específicamente departamentos, con espacio limitado y poco conocimiento botánico.

  - Nivel socioeconómico: Medio. Valoran soluciones que les ahorren tiempo y dinero al evitar que sus plantas mueran.

  - Nivel educativo: Con conocimientos de tecnología e interacción ágil con aplicaciones móviles.

<h3>Expertos cuidadores de plantas</h3>

Personas con amplia experiencia y colecciones botánicas que buscan optimizar el crecimiento de sus ejemplares mediante datos precisos.

<h4>Características demográficas:</h4>

- Edad: De 25 a 55 años.

- Ubicación: Residentes de áreas urbanas y suburbanas con espacios dedicados, tales como terrazas o jardines interiores.

- Nivel socioeconómico: Medio a alto. Dispuestos a invertir en hardware, como nodos IoT, para proteger plantas de alto valor o especies exóticas.

- Nivel educativo: Perfil tecnológico avanzado. Se sienten cómodos analizando gráficas de telemetría y comparando datos históricos.

<div style="page-break-before: always;"></div>

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

En la presente sección se analizaron a los principales competidores que representan el liderazgo actual en software de cuidado botánico e integración básica de hardware. El análisis permite identificar la brecha tecnológica que NaturaTech cubrirá mediante la implementación de tecnologías emergentes (Visión Computacional, Agentes Autónomos de IA integrados con IoT, y Smart Contracts sobre Web3), estableciendo una propuesta de valor única en el mercado y cumpliendo con los requerimientos de una arquitectura moderna y distribuida.

### 2.1.1. Análisis competitivo




**Tabla N°2**
*Análisis competitivo: Competitive Analysis Landscape*

<table>
  <tr>
    <th colspan="5">Competitive Analysis Landscape</th>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>¿Por qué llevar a cabo este análisis?</b></td>
    <td colspan="3">El objetivo es identificar las limitaciones de las aplicaciones actuales y comparar nuestra capacidad disruptiva (Agente de IA que ejecuta acciones físicas y recompensas Web3) frente a soluciones pasivas, asegurando una experiencia superior y un modelo de retención innovador.</td>
  </tr>
  <tr>
    <th colspan="2">Nombre</th>
    <th>NaturaTech</th>
    <th>Xiaomi Flower Care</th>
    <th>Planta App</th>
    <th>Vera: Plant Care Made Easy</th>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Logo</b></td>
    <td align="center"><img src="Images/logotypes/logo.png" alt="Startup logo" width="100"></td>
    <td align="center"><img src="Images/logotypes/XiaomiFlowerCare.jpg" alt="[Competidor 1]" width="100"></td>
    <td align="center"><img src="Images/logotypes/PlantaApp.png" alt="[Competidor 2]" width="100"></td>
    <td align="center"><img src="Images/logotypes/Vera.jpg" alt="[Competidor 3]" width="100"></td>
  </tr>
  <tr>
    <td rowspan="2"><b>Perfil</b></td>
    <td><b>Overview</b></td>
    <td>Ecosistema que combina Agentes Autónomos de IA con IoT para ejecutar acciones físicas, diagnósticos por visión computacional consumiendo servicios de terceros y un sistema de gamificación descentralizado (Web3).</td>
    <td>Sensor físico que mide humedad, fertilidad, luz y temperatura, vinculado a una app pasiva.</td>
    <td>App móvil de suscripción con guías, identificación y planes de cuidado manuales.</td>
    <td>App de inventario botánico con recordatorios de riego y seguimiento fotográfico.</td>
  </tr>
  <tr>
    <td><b>Ventaja competitiva ¿Qué valor ofrece a los clientes?</b></td>
    <td>El Agente IA diagnostica por foto y actúa físicamente en el entorno, premiando el éxito del usuario con Eco-Tokens y NFTs mediante Smart Contracts.</td>
    <td>Precisión de datos de hardware a bajo costo de adquisición.</td>
    <td>Algoritmo de recomendación basado en clima local y gran base de datos.</td>
    <td>Interfaz intuitiva enfocada en el registro visual y emocional.</td>
  </tr>
  <tr>
    <td rowspan="2"><b>Perfil de Marketing</b></td>
    <td><b>Mercado objetivo</b></td>
    <td>Hobbistas y principiantes atraídos por la automatización delegada a la IA y motivados por la "Gamificación Verde" y coleccionables digitales.</td>
    <td>Entusiastas de la tecnología y usuarios del ecosistema Smart Home de Xiaomi.</td>
    <td>Usuarios de smartphones que buscan soluciones de software sin hardware extra.</td>
    <td>Cuidadores jóvenes que priorizan la estética y el seguimiento en redes.</td>
  </tr>
  <tr>
    <td><b>Estrategias de Marketing</b></td>
    <td>Enfoque en "Care-to-Earn" (cuida para ganar recompensas Web3) y demostraciones de la IA actuando en el mundo físico.</td>
    <td>Distribución masiva global y SEO basado en "Smart Garden".</td>
    <td>Publicidad agresiva en TikTok/Instagram con modelo freemium.</td>
    <td>Marketing de comunidad en foros de entusiastas.</td>
  </tr>
  <tr>
    <td rowspan="3"><b>Perfil de Producto</b></td>
    <td><b>Productos &amp; Servicios</b></td>
    <td>App Móvil, Nodos IoT, Agente Autónomo IA (LLM integrado), Diagnóstico visual (API externa) y Billetera de Eco-Tokens (Web3).</td>
    <td>Sensor físico y app móvil de lectura.</td>
    <td>App móvil con escáner e IA de reconocimiento interno.</td>
    <td>App móvil gratuita de recordatorios.</td>
  </tr>
  <tr>
    <td><b>Precios y Costos</b></td>
    <td>Kits modulares IoT + Suscripción para tokens ilimitados y comandos físicos del Agente IA.</td>
    <td>Pago único por dispositivo ($15-$25 USD).</td>
    <td>Descarga gratuita; suscripción Premium para funciones completas.</td>
    <td>Gratuito (Modelo basado en recolección de datos o futuras funciones premium).</td>
  </tr>
  <tr>
    <td><b>Canales de distribución (Web y/o Móvil)</b></td>
    <td>Venta directa vía Web, DApp integrada y App Store / Play Store.</td>
    <td>Distribuidores de electrónica, tiendas oficiales Xiaomi y e-commerce.</td>
    <td>App Store y Google Play Store.</td>
    <td>App Store y Google Play Store.</td>
  </tr>
  <tr>
    <td rowspan="4"><b>Análisis SWOT</b></td>
    <td><b>Fortalezas</b></td>
    <td>La IA no solo aconseja, actúa. Fuerte retención de usuarios gracias a la acuñación de NFTs y Eco-Tokens basados en telemetría real desplegados sobre Web3.</td>
    <td>Hardware confiable y gran autonomía de batería.</td>
    <td>Marca líder y excelente interfaz de usuario.</td>
    <td>Simplicidad de uso y alta retención emocional.</td>
  </tr>
  <tr>
    <td><b>Debilidades</b></td>
    <td>Costos de consumo de APIs externas de IA (visión/LLM) y fricción inicial para usuarios no familiarizados con billeteras Web3.</td>
    <td>App limitada solo a la lectura; el usuario debe intervenir manualmente.</td>
    <td>Inexactitud al no contar con sensores físicos en tiempo real.</td>
    <td>Funciones muy limitadas sin cruce de datos ambientales.</td>
  </tr>
  <tr>
    <td><b>Oportunidades</b></td>
    <td>Auge de los ecosistemas Web3 y la alta demanda por Agentes de IA orientados a la acción física (IoT).</td>
    <td>Expansión hacia el riego automatizado en su ecosistema.</td>
    <td>Integración de su IA con sensores de terceros mediante APIs.</td>
    <td>Alianzas para venta de insumos in-app.</td>
  </tr>
  <tr>
    <td><b>Amenazas</b></td>
    <td>Fluctuación en los costos transaccionales (Gas) de redes Blockchain y dependencia de servicios externos de visión computacional.</td>
    <td>Obsolescencia de compatibilidad con nuevos SO móviles.</td>
    <td>Saturación del mercado de apps de recordatorios.</td>
    <td>Migración de usuarios hacia apps basadas en datos reales.</td>
  </tr>
</table>

**Nota.** Elaboración propia.








### 2.1.2. Estrategias y tácticas frente a competidores

**Afrontando las fortalezas de nuestros competidores**

Fortalezas de la competencia:
*   **Xiaomi Flower Care:** Bajo costo de adquisición y precisión en la lectura de hardware.
*   **Planta App:** Base de datos masiva, algoritmo consolidado y fuerte reconocimiento de marca.
*   **Vera:** Simplicidad excepcional y experiencia de usuario (UX) fluida y altamente emocional.

Nuestras fortalezas (NaturaTech):
*   **Análisis visual orientativo:** Uso de Gemini desde el backend para obtener observaciones sobre fotografías, con resultados inconclusos y errores explícitos cuando no se puede completar el análisis.
*   **Agente de IA con acciones supervisadas:** El LLM interpreta el contexto y genera propuestas que el usuario debe confirmar; el servidor valida condiciones y el dispositivo consulta comandos por HTTP. El seguimiento distingue propuesta, confirmación, entrega y ejecución.
*   **Gamificación Verde (Web3):** Uso de Smart Contracts para evaluar la telemetría histórica y acuñar (mint) Eco-Tokens o medallas NFT si el usuario mantiene niveles óptimos, desplegando la solución bajo plataformas Web3.

Estrategias:
*   Evolucionar el concepto de "App de jardinería" hacia un modelo de "Care-to-Earn", superando la retención puramente emocional de la competencia mediante recompensas digitales tangibles en la blockchain.
*   Posicionar a NaturaTech como el único asistente virtual verdaderamente autónomo que cierra la brecha entre el consejo digital y la acción física.

Tácticas:
*   Lanzar videos demostrativos donde un usuario escribe: *"Mi planta necesita luz urgente"* y el Agente de IA activa instantáneamente la lámpara IoT de forma autónoma, contrastando esto con las notificaciones pasivas de la competencia.
*   Promocionar galerías de NFTs exclusivos que los usuarios solo pueden desbloquear logrando rachas de 30 días de cuidados óptimos validados por los sensores.

**Afrontando las debilidades de nuestros competidores**

Debilidades clave de la competencia:
*   **Xiaomi:** Falta de actuadores; es un sistema de solo lectura que exige la intervención humana obligatoria.
*   **Planta/Vera:** Carencia total de datos reales del entorno y limitación a recordatorios estáticos.

Nuestras debilidades:
*   Barrera de adopción tecnológica al introducir Web3 (billeteras/tokens) a usuarios tradicionales, sumado a los costos operativos recurrentes de consumir APIs de terceros (LLMs y Visión Computacional).

Estrategias:
*   Abstraer por completo la complejidad de blockchain ("Invisible Web3") para que el usuario obtenga sus recompensas sin fricciones técnicas.
*   Optimizar la estructura de costos ofreciendo un modelo freemium controlado para el consumo de IA.

Tácticas:
*   Crear billeteras digitales automáticas en segundo plano al momento del registro, permitiendo que el usuario coleccione sus medallas NFT sin necesidad de gestionar llaves privadas inicialmente.
*   Limitar el número de diagnósticos por análisis de imagen en la capa gratuita y habilitar el Agente Autónomo (Action-Oriented AI) como característica de los planes premium o mediante el canje de "Eco-Tokens".

**Afrontando las oportunidades de nuestros competidores**

Oportunidades clave por competidor:
*   **Xiaomi Flower Care:** Posibilidad de integrar su hardware con su ecosistema de Smart Home.
*   **Planta App:** Capacidad de abrir su algoritmo vía API para integrarse con hardware de terceros.
*   **Vera:** Potencial para establecer canales de venta B2B (viveros, tiendas).

Nuestras oportunidades (NaturaTech):
*   Liderar el nicho emergente de Agentes de IA Físicos, combinando Server Side, Cloud e IoT bajo una arquitectura multicomponente.
*   Crear la primera economía circular botánica donde los tokens obtenidos por un buen cuidado tengan utilidad real.

Estrategias:
*   Desarrollar alianzas estratégicas con viveros y tiendas ecológicas para que los "Eco-Tokens" acuñados por los Smart Contracts sirvan como moneda de cambio o descuento en el mundo físico.

Tácticas:
*   Desplegar los Smart Contracts en redes Testnet (como Polygon o Ethereum) para asegurar transacciones fluidas y preparar el terreno para integraciones B2B con tiendas de plantas.
*   Habilitar un *marketplace* in-app donde la gamificación Web3 se traduzca en semillas, fertilizantes o actualizaciones para el hardware IoT.

**Afrontando las amenazas de nuestros competidores**

Amenazas clave por competidor:
*   **Xiaomi Flower Care:** Obsolescencia de software con nuevos SO móviles.
*   **Planta App:** Saturación del mercado con clones que ofrecen escaneo fotográfico gratuito.
*   **Vera:** Migración masiva de su base de usuarios hacia plataformas conectadas.

Nuestras amenazas:
*   Fallos de latencia o disponibilidad en las APIs externas de Visión Computacional o en el LLM, afectando la autonomía del Agente.
*   Fluctuación en los costos de gas de las redes blockchain y posible escepticismo inicial del público hacia las tecnologías Web3.

Estrategias:
*   Desvincular el éxito del producto de la especulación financiera, enfocando el componente Web3 estrictamente como un motor de "Gamificación Verde" y prueba de logro inmutable.
*   Diseñar una arquitectura resiliente y asíncrona entre el backend y los servicios de terceros para evitar bloqueos en el flujo del usuario.

Tácticas:
*   Mantener estados consultables y errores comprensibles en la comunicación HTTP con dispositivos y proveedores; el fallo de IA no debe originar comandos.
*   Educar al usuario mediante la interfaz sobre cómo sus medallas NFT representan un historial verificado de su habilidad botánica, fomentando la competencia sana y el status dentro de la comunidad de NaturaTech.

<div style="page-break-before: always;"></div>

### 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

Se diseñaron dos sets de preguntas orientados a recolectar datos demográficos, comportamentales y de validación directa de las tecnologías emergentes que componen el núcleo de NaturaTech: Visión Computacional, Agentes Autónomos de IA integrados con IoT, y Gamificación Verde basada en Web3.

**Entrevista para personas con experiencia como hobbista:**

1.- ¿Cuánto tiempo llevas cuidando plantas en tu hogar y qué motivó ese interés inicial?

2.- ¿Qué dificultades principales enfrentas al momento de diagnosticar a tiempo problemas complejos como plagas, hongos o deficiencias nutricionales?

3.- ¿Llevas algún registro de tus cuidados? ¿Cómo te aseguras de mantener las condiciones óptimas todos los días ante cambios de clima?

4.- ¿Qué opinas sobre utilizar una función de Inteligencia Artificial que identifique la especie exacta y diagnostique enfermedades con solo subir una foto de tu planta?

5.- ¿Qué tan útil te resultaría interactuar con un asistente virtual inteligente (vía chat) al que no solo le pidas consejos, sino que le puedas ordenar ejecutar acciones físicas en tu hogar (ej. "enciende la luz UV de mi suculenta")?

6.- ¿Confiarías en un sistema autónomo donde la IA analice el entorno y active actuadores (riego, luz) por su cuenta para corregir problemas antes de que la planta sufra daños irreversibles?

7.- ¿Estarías interesado en un sistema de "gamificación verde" que evalúe el historial de tu telemetría y te premie con recompensas descentralizadas (como Eco-Tokens o medallas NFT) si mantienes tu planta en niveles óptimos ininterrumpidos durante 30 días?

8.- ¿Sientes que recibir este tipo de incentivos digitales le agregaría valor, competitividad o un sentido de logro a tu experiencia como hobbista?

9.- ¿Qué otras funcionalidades avanzadas te gustaría encontrar en un ecosistema de jardinería que integre IA e Internet de las Cosas (IoT)?

10.- ¿Estarías dispuesto a pagar una suscripción para tener acceso a diagnósticos ilimitados por visión computacional y control automatizado de tu jardín?

11.- ¿Cómo te sentirías delegando parte de la toma de decisiones al software para mantener condiciones adecuadas sin tener que intervenir constantemente?

12.- En general, ¿crees que la integración de diagnósticos por IA, control físico autónomo y recompensas Web3 resolvería los cuellos de botella actuales en el cuidado de tus plantas?

<div style="break-after: page;"></div>

**Entrevista para personas con poca experiencia en el cuidado de plantas:**

1.- ¿Has tenido alguna vez una planta en casa? De ser así, ¿cómo fue esa experiencia y cuánto tiempo sobrevivió?

2.- ¿Qué problemas, miedos o frustraciones te impiden mantener tus plantas vivas actualmente?

3.- ¿Te resulta frustrante no saber qué le pasa a tu planta? ¿Te ayudaría una app donde solo tomas una fotografía y la Inteligencia Artificial te dice exactamente qué enfermedad tiene y cómo curarla?

4.- Si pudieras escribirle a un chat: "Mi planta se está secando, ayúdala", y el asistente virtual automáticamente activara un sistema de riego en tu casa, ¿lo usarías?

5.- ¿Qué tan cómodo/a te sentirías si una Inteligencia Artificial monitorea tu planta 24/7 y toma decisiones físicas por ti, como encender luces o regarla cuando lo necesite, sin que tengas que pedírselo?

6.- Sabiendo que a veces es difícil ser constante, ¿te motivaría un sistema de recompensas (gamificación) que te regale medallas digitales exclusivas (NFTs) o "Eco-Tokens" por lograr el objetivo de mantener viva y sana tu planta durante un mes?

7.- ¿Crees que recibir estos premios digitales haría que el cuidado de las plantas se sienta más como un juego entretenido y menos como una obligación o una tarea pesada?

8.- ¿Utilizas actualmente alguna aplicación, blog o comunidad en línea para orientarte? ¿Qué aspectos te agradan o te confunden de esas plataformas?

9.- ¿Te interesaría usar una aplicación que te envíe notificaciones preventivas y te permita ejecutar acciones de cuidado a distancia con un solo botón desde tu celular?

10.- ¿Estarías dispuesto/a a adquirir un kit básico de hardware inteligente (sensor y actuador de riego) si eso garantiza casi al 100% que tus plantas no mueran?

11.- ¿Pagarías una suscripción por tener a este "agente virtual inteligente" cuidando tus plantas de forma autónoma?

12.- ¿Consideras que delegar el cuidado a la tecnología disruptiva es la solución definitiva para perder el miedo a tener plantas en casa por falta de tiempo o conocimiento?

<div style="break-after: page;"></div>

### 2.2.2. Registro de entrevistas
Se han realizado las entrevistas de acuerdo al diseño de preguntas. Se puede visualizar el video de las entrevistas en el siguiente enlace:

**[Hacer clic aquí para ver el video de las entrevistas](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202219481_upc_edu_pe/IQB9oQbZhBX7RoBPiVA2usHiAaafYcwj3awpWjlGIKXH0w0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=UsbHgV)**


<h4>Principiantes cuidadores de plantas:</h4>




**Tabla N°3**
*Principiantes cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 1</td>
      <td><img src="Images/interviews/entrevista_1.png" alt="interview 1" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Marcelo Barrientos Quispe</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>20</td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>San Isidro</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante Ingenieria de Software</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>5:03</td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>0:08</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Marcelo Barrientos, estudiante de Ingenieria de software de 20 años, nos cuenta su experiencia al momento de cuidar sus plantas, se guia por foros y comunidades externas, nos mostro su postura a favor de que contar con una aplicación que le brinde los conocimientos necesarios, seria ideal para subsanar sus dudas</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








<br>




**Tabla N°4**
*Principiantes cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 2</td>
      <td><img src="Images/interviews/entrevista_2.png" alt="interview 2" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Marcelo Barretos Gonzales</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>21</td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>Lima</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>09:52 </td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>5:16</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Marcelo Barrientos, el cual se le pregunta acerca de que tan beneficioso seria para el una aplicación tecnológica relacionada con la agricultura o el cultivo, posiblemente enfocada en el análisis de imágenes (fotos) para diagnosticar problemas en plantas, recomendar soluciones y facilitar el control automático mediante sensores y retroalimentación.</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








<br>




**Tabla N°5**
*Principiantes cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 3</td>
      <td><img src="Images/interviews/entrevista_3.png" alt="interview 3" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Marcia Melgarejo Gomez</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>21</td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>San Miguel</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>7:01</td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>15:08</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Marcia Melgarejo Gómez (21), estudiante con problemas de falta de tiempo y olvidos para cuidar plantas. Su principal dificultad es no saber identificar las causas cuando se marchitan y la información confusa en internet. Considera muy útil una IA con reconocimiento fotográfico de enfermedades, control de riego remoto y automatización con supervisión. Le motiva la gamificación con tokens para crear el hábito y estaría dispuesta a comprar hardware accesible y pagar una suscripción económica si el sistema funciona.</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.









<br>


<h4>Expertos cuidadores de plantas:</h4>




**Tabla N°6**
*Expertos cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 4</td>
      <td><img src="Images/interviews/entrevista_4.png" alt="interview 4" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Henry Diaz Gutierrez</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>26 años</td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>Chorrillos</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante universitario</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>05:10</td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>22:17</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Henry Díaz Gutiérrez (26), estudiante universitario de Chorrillos, cuida plantas desde hace cinco años. Su principal dificultad es identificar enfermedades o deficiencias y recordar algunos cuidados. Le interesa una aplicación con IA para diagnosticar problemas mediante fotos y controlar riego o iluminación con IoT. Confiaría en la automatización si recibe avisos previos y pagaría una suscripción económica si realmente le resulta útil.</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








<br>




**Tabla N°7**
*Expertos cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 5</td>
      <td><img src="Images/interviews/entrevista_5.png" alt="interview 5" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Marllely Arias Segil</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>23 años</td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>Chorrillos</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante universitario</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>04:26</td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>27:28</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Marllely Arias (23), estudiante universitaria, cuida plantas desde hace tres años. Su mayor dificultad es reconocer la causa de los problemas y no lleva un registro fijo de cuidados. Considera útil la IA para identificar plantas y detectar enfermedades, además del control remoto de riego e iluminación. Usaría funciones automáticas con supervisión y pagaría si el precio es accesible.</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








<br>




**Tabla N°8**
*Expertos cuidadores de plantas*

<table cellpadding="8" cellspacing="0">
  <tbody>
    <tr>
      <td>Entrevista 6</td>
      <td><img src="Images/interviews/entrevista_6.png" alt="interview 6" width="400"/></td>
    </tr>
    <tr>
      <td>Nombre Entrevistado</td>
      <td>Genaro Ledesma</td>
    </tr>
    <tr>
      <td>Edad</td>
      <td>23 </td>
    </tr>
    <tr>
      <td>Distrito</td>
      <td>Lima Cercado</td>
    </tr>
    <tr>
      <td>Ocupacion</td>
      <td>Estudiante</td>
    </tr>
    <tr>
      <td>Duración Entrevista</td>
      <td>06:41</td>
    </tr>
    <tr>
      <td>Minuto de Inicio</td>
      <td>31:56</td>
    </tr>
        <tr>
      <td><strong>Resumen:</strong></td>
      <td>Genaro Ledesma (23), estudiante de ingeniería Civil en la UNMSM, con 7 años de experiencia, vive en Lima y busca profesionalizar el cuidado de sus plantas mediante tecnología. Aunque domina la inspección visual, enfrenta retos con las plagas, el clima inestable y el seguimiento de la fertilización. Le interesa integrar detección de hongos por IA y sistemas IoT para automatizar la humedad y luz, estando dispuesto a pagar por diagnósticos de alta precisión y contacto con especialistas para llevar su hobby al siguiente nivel.</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








<br>

<div style="break-after: page;"></div>

### 2.2.3. Análisis de entrevistas


**Segmento 1: Principiantes cuidadores de plantas**

Los entrevistados Marcelo Barrientos Quispe, Marcelo Barrientos y Marcia Melgarejo Gómez presentan poca experiencia en el cuidado de plantas y recurren principalmente a información externa para resolver sus dudas. Entre las principales dificultades identificadas se encuentran la falta de conocimientos específicos, la dificultad para reconocer qué problema presenta una planta y, en algunos casos, la falta de tiempo o los olvidos relacionados con el cuidado diario. Esta situación puede generar inseguridad al momento de decidir cuándo regar, cómo tratar una enfermedad o qué acción realizar cuando una planta comienza a deteriorarse.

Los entrevistados muestran interés por herramientas tecnológicas que simplifiquen estas tareas. Destacan principalmente el uso de inteligencia artificial para identificar plantas o diagnosticar problemas mediante fotografías, así como la posibilidad de recibir recomendaciones claras sin tener que buscar información en distintas fuentes. También existe interés en funciones relacionadas con sensores, automatización del riego y control remoto. En algunos casos, la gamificación mediante recompensas digitales podría ayudar a crear mayor constancia y convertir el cuidado de las plantas en una actividad más entretenida.




**Tabla N°9**
*Análisis de entrevistas*

| **Característica** | **Frecuencia (n/3)** | **Porcentaje** | **Entrevistas relacionadas** |
| --- | :---: | :---: | --- |
| Necesidad de orientación para el cuidado de plantas | 3/3 | **100%** | 1(Marcelo Barrientos Quispe), 2(Marcelo Barrientos), 3(Marcia Melgarejo) |
| Interés en soluciones digitales para facilitar el cuidado | 3/3 | **100%** | 1, 2, 3 |
| Interés en diagnóstico o reconocimiento mediante imágenes e IA | 2/3 | 67% | 2, 3 |
| Interés en automatización mediante sensores o control de riego | 2/3 | 67% | 2, 3 |
| Uso o consulta de fuentes externas para resolver dudas | 2/3 | 67% | 1, 3 |
| Problemas relacionados con falta de tiempo u olvidos | 1/3 | 33% | 3 |
| Interés en gamificación o recompensas digitales | 1/3 | 33% | 3 |
| Disposición a adquirir hardware o pagar por el servicio | 1/3 | 33% | 3 |

**Nota.** Elaboración propia.








**Segmento 2: Expertos cuidadores de plantas**

Los entrevistados Henry Díaz Gutiérrez, Marllely Arias Segil y Dione Ostos Guillén cuentan con mayor experiencia en el cuidado de plantas y poseen conocimientos adquiridos mediante la práctica. Sin embargo, todavía enfrentan dificultades para identificar correctamente enfermedades, plagas, hongos o deficiencias, debido a que distintos problemas pueden presentar síntomas similares. Además, algunos realizan el seguimiento de sus plantas de manera manual, mediante observación directa de las hojas, la humedad del suelo o recordando cuándo realizaron determinadas actividades.

En este segmento existe un interés considerable por utilizar inteligencia artificial como apoyo para reconocer especies, diagnosticar enfermedades mediante fotografías y recibir recomendaciones más precisas. También valoran funciones relacionadas con el clima, alertas de riego, fertilización y automatización mediante IoT. Aunque existe disposición a delegar algunas tareas al sistema, Henry y Marllely prefieren mantener cierto nivel de supervisión antes de permitir que la aplicación tome decisiones completamente autónomas. Asimismo, los tres entrevistados muestran disposición a pagar si la solución ofrece beneficios reales y mantiene un precio accesible.




**Tabla N°10**
*Análisis de entrevistas*

| **Característica** | **Frecuencia (n/3)** | **Porcentaje** | **Entrevistas relacionadas** |
| --- | :---: | :---: | --- |
| Interés en identificación o diagnóstico mediante IA y fotografías | 3/3 | **100%** | 4(Henry), 5(Marllely), 6(Dione) |
| Interés en recomendaciones relacionadas con clima y cuidado | 3/3 | **100%** | 4, 5, 6 |
| Interés en automatización del cuidado mediante tecnología o IoT | 3/3 | **100%** | 4, 5, 6 |
| Disposición a pagar si la solución proporciona beneficios reales | 3/3 | **100%** | 4, 5, 6 |
| Seguimiento manual o poco estructurado del cuidado | 2/3 | 67% | 4, 5 |
| Dificultad para identificar la causa exacta de problemas en las plantas | 2/3 | 67% | 4, 5 |
| Preferencia por supervisar las decisiones automáticas del sistema | 2/3 | 67% | 4, 5 |
| Interés en gamificación, medallas o Eco-Tokens | 2/3 | 67% | 4, 5 |

**Nota.** Elaboración propia.








Ambos segmentos muestran interés en utilizar tecnología para facilitar el cuidado de plantas, especialmente mediante inteligencia artificial, reconocimiento mediante fotografías y automatización. Sin embargo, sus necesidades presentan algunas diferencias. Los principiantes requieren principalmente orientación, simplicidad y apoyo para saber qué hacer ante un problema, mientras que los usuarios con mayor experiencia buscan herramientas que complementen sus conocimientos, automaticen tareas repetitivas y les proporcionen información más precisa.

Por ello, NaturaTech podría priorizar un núcleo funcional compuesto por reconocimiento de plantas mediante fotografías, diagnóstico asistido por inteligencia artificial, recomendaciones personalizadas, alertas de cuidado y monitoreo mediante sensores IoT. Posteriormente, podrían incorporarse funciones complementarias como automatización avanzada, control remoto, historial de cuidados y gamificación mediante Eco-Tokens o medallas digitales. De esta manera, la solución podría atender tanto a usuarios principiantes que necesitan acompañamiento como a usuarios experimentados que buscan mayor eficiencia y control en el cuidado de sus plantas.

## 2.3. Needfinding

Después de realizar las entrevistas y detectar los problemas, necesidades y expectativas del público objetivo, se procede a construir los User Persona y otros elementos relacionados con la experiencia del usuario antes de interactuar con la solución propuesta.

### 2.3.1. User Personas

Para desarrollar estos artefactos se consideraron factores como edad, ocupación, ubicación, intereses y frustraciones de los entrevistados. Estos perfiles reflejan usuarios reales que desean incorporar plantas en su rutina diaria, pero requieren orientación clara y soluciones acordes a su estilo de vida. A continuación, se presentan los User Persona definidos.

#### User Persona: Interesados en comenzar a cuidar plantas


**Figura N°2**
*user persona1*

<p align="center">

  <img src="Images/cap2/user-persona1.jpg" alt="user-persona1" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






#### User Persona: Personas con experiencia en el cuidado de plantas


**Figura N°3**
*user persona2*

<p align="center">

  <img src="Images/cap2/user-persona2.jpg" alt="user-persona2" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






### 2.3.2. User Task Matrix

En esta sección se construye la User Task Matrix considerando los dos segmentos definidos y vinculados a los User Persona. Se analizan perfiles como estudiantes universitarios que buscan adquirir experiencia y gerentes interesados en incorporar talento joven para sus proyectos.




**Tabla N°11**
*User Task Matrix: Tarea*

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; text-align: center; width: 100%;">
  <thead>
    <tr>
      <th rowspan="2">Tarea</th>
      <th colspan="2">Experto</th>
      <th colspan="2">Persona sin experiencia</th>
    </tr>
    <tr>
      <th>Frecuencia</th>
      <th>Importancia</th>
      <th>Frecuencia</th>
      <th>Importancia</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Adquirir nuevas plantas</td>
      <td>Sometimes</td>
      <td>Medium</td>
      <td>Rarely</td>
      <td>Low</td>
    </tr>
    <tr>
      <td>Ajustar los cuidados de acuerdo al clima</td>
      <td>Sometimes</td>
      <td>Medium</td>
      <td>Never</td>
      <td>Low</td>
    </tr>
    <tr>
      <td>Registrar todas las actividades de cuidado</td>
      <td>Sometimes</td>
      <td>High</td>
      <td>Never</td>
      <td>Low</td>
    </tr>
    <tr>
      <td>Evaluar el estado de salud de sus plantas</td>
      <td>Often</td>
      <td>High</td>
      <td>Rarely</td>
      <td>Medium</td>
    </tr>
    <tr>
      <td>Comprar los insumos para el cuidado</td>
      <td>Sometimes</td>
      <td>Medium</td>
      <td>Rarely</td>
      <td>Low</td>
    </tr>
    <tr>
      <td>Consultar guías o videos sobre plantas</td>
      <td>Rarely</td>
      <td>Medium</td>
      <td>Often</td>
      <td>High</td>
    </tr>
    <tr>
      <td>Decorar su habitación con plantas</td>
      <td>Rarely</td>
      <td>Low</td>
      <td>Medium</td>
      <td>High</td>
    </tr>
    <tr>
      <td>Preguntar por consejos a sus conocidos</td>
      <td>Rarely</td>
      <td>Low</td>
      <td>Sometimes</td>
      <td>Medium</td>
    </tr>
    <tr>
      <td>Buscar soluciones digitales de apoyo</td>
      <td>Sometimes</td>
      <td>Medium</td>
      <td>Sometimes</td>
      <td>High</td>
    </tr>
    <tr>
      <td>Tomar fotos para seguimiento del crecimiento</td>
      <td>Sometimes</td>
      <td>Low</td>
      <td>Sometimes</td>
      <td>Medium</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.








A partir de esta matriz se pueden extraer las siguientes conclusiones sobre las actividades de los User Persona:

- Para el usuario con experiencia, las tareas más relevantes son evaluar la salud de sus plantas y llevar un registro de los cuidados. En contraste, el usuario principiante se enfoca más en aprender y en encontrar herramientas digitales de apoyo.

- Ambos perfiles coinciden en su interés por documentar el crecimiento mediante fotografías y en la búsqueda de soluciones tecnológicas que faciliten el cuidado.

- Las diferencias se evidencian en el nivel de experiencia: el usuario experto dedica más tiempo a monitorear y mantener un plan estructurado, mientras que el principiante prioriza el aprendizaje y valora más el aspecto estético de las plantas.

### 2.3.3. Empathy Mapping

<h4>Segmento 1 — Principiante cuidador de plantas</h4>

A continuación se presenta el mapa de empatía correspondiente al segmento de principiantes, representado por Alejandro Flores, joven de 20 años de Chorrillos, Lima, quien se inició en el cuidado de plantas en 2025 sin conocimientos previos ni herramientas de apoyo.


**Figura N°4**
*Empathy Mapping 1*

<p align="center">

  <img src="https://i.imgur.com/w0RteIM.png" alt="Empathy Mapping 1" width="800" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Segmento 2 — Experto cuidador de plantas</h4>
A continuación se presenta el mapa de empatía correspondiente al segmento de expertos, representado por Leonor Gonzales, cuidadora de 60 años de San Miguel, Lima, con más de 6 años de experiencia en jardinería doméstica y una amplia colección de plantas que gestiona sin ningún sistema de registro formal.


**Figura N°5**
*Empathy Mapping 2*

<p align="center">

  <img src="https://i.imgur.com/xSP5NY3.png" alt="Empathy Mapping 2" width="800" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<div style="page-break-before: always;"></div>


#### 2.3.4. As-is Scenario Mapping

Segmento 1: José Avedaño



**Figura N°6**
*AS IS SEGMENTO 1*

![AS IS SEGMENTO 1](https://imgur.com/6FZnUb2.jpg)

**Nota.** Imagen incorporada como evidencia visual del proyecto.








Segmento 2: Mariana Mendoza



**Figura N°7**
*AS IS SEGMENTO 2*

![AS IS SEGMENTO 2](https://imgur.com/Uqkp5xK.jpg)

**Nota.** Imagen incorporada como evidencia visual del proyecto.









## 2.4. Ubiquitous Language

El glosario fija el significado de los conceptos de cuidado utilizados en requisitos e implementación. Las denominaciones se presentan en inglés y español para facilitar su relación con el código.




**Tabla N°12**
*Ubiquitous Language*

| Término | Definición en PlantSync | Ejemplo |
|---|---|---|
| Plant profile — ficha de planta | Registro de nombre, especie, fechas y parámetros de una planta de un propietario | Consultar la próxima fecha de riego de una planta |
| Care task — tarea de cuidado | Actividad programada con acción, fecha y notas, que puede registrarse como completada | Programar fertilización y conservar su cumplimiento |
| Care history — historial de cuidados | Registro de actividades realizadas sobre una planta | Revisar cuándo se completó un riego |
| Sensor node — nodo sensor | Dispositivo registrado y vinculado a una planta; en el alcance técnico revisado puede ser representado por el simulador | Asociar un código de nodo con una planta propia |
| Reading — lectura | Conjunto fechado de valores recibidos de un nodo | Revisar humedad, temperatura y fecha de la última lectura |
| Care threshold — umbral de cuidado | Límite configurado que sirve para evaluar condiciones o validar acciones | Rechazar un riego cuando la humedad no lo requiere |
| Image analysis — análisis de imagen | Trabajo que produce observaciones y orientación sobre una fotografía; puede ser inconcluso | Consultar el resultado de una imagen enviada |
| Action proposal — propuesta de acción | Sugerencia acotada que requiere confirmación antes de convertirse en comando | Confirmar o cancelar una propuesta de riego |
| Actuator command — comando de actuador | Solicitud con seguimiento de estado dirigida a un dispositivo | Diferenciar un comando recibido de uno ejecutado |
| Care challenge — reto de cuidado | Período de evaluación de telemetría según reglas aprobadas | Consultar los días elegibles de un reto de 30 días |
| Green badge — medalla verde | Reconocimiento digital representado por GreenBadge en la red de pruebas Sepolia cuando la emisión está habilitada | Consultar la confirmación de una medalla |
| Verified wallet — billetera verificada | Dirección vinculada a la cuenta después de un desafío de firma | Verificar la dirección desde la web con Rabby |

**Nota.** Elaboración propia.








La expresión Eco-Token aparece en artefactos iniciales y preguntas de entrevista como idea de gamificación. La implementación final revisada utiliza medallas GreenBadge; no existe una economía de tokens fungibles ni un canje comercial acreditado.

# Capítulo III: Requirements Specification

## 3.1. To-Be Scenario Mapping

El escenario To-Be organiza la experiencia habilitada por los clientes implementados. Se compara con la gestión manual descrita en el As-Is: dispersión de información, dificultad para recordar cuidados y dependencia de búsquedas externas. Las filas de pensamiento y sentimiento expresan objetivos de experiencia del diseño, no citas ni emociones medidas en las entrevistas.

**Segmento principiante — primera planta y primer cuidado**




**Tabla N°13**
*To Be Scenario Mapping*

| Fila / fase | Conocer el producto | Crear la cuenta y la planta | Organizar un cuidado | Consultar orientación | Revisar el progreso |
|---|---|---|---|---|---|
| Doing | Recorre producto, funciones y video de la landing | Se registra, inicia sesión y completa los datos de una planta | Crea una tarea con acción, fecha y notas | Selecciona una foto o consulta al asistente con contexto de planta | Consulta tareas y registra la finalización de un cuidado |
| Thinking — objetivo de diseño | Entender para qué sirve PlantSync | Reconocer qué datos necesita registrar | Identificar el próximo cuidado | Comprender la respuesta y sus límites | Reconocer qué se hizo y qué sigue pendiente |
| Feeling — objetivo de diseño | Interés y claridad sobre la propuesta | Confianza al conservar los datos | Sensación de orden | Acompañamiento sin promesas de diagnóstico exacto | Continuidad en su rutina |
| Cambio frente al As-Is | Presentación unificada | Ficha persistida en una cuenta | Fecha y tarea explícitas | Orientación dentro del flujo de gestión | Historial consultable |
| Soporte implementado | Landing HTML y acceso web | IAM, Profiles y PlantProfiles | Task y clientes web/Flutter | intelligence, análisis y conversación | Consultas de tareas e historial |

**Nota.** Elaboración propia.








**Segmento experimentado — colección, datos y acciones supervisadas**




**Tabla N°14**
*To Be Scenario Mapping*

| Fila / fase | Localizar una planta | Asociar un dispositivo | Consultar condiciones | Decidir un cuidado | Revisar trazabilidad |
|---|---|---|---|---|---|
| Doing | Consulta su jardín y abre la ficha | Registra o vincula un nodo propio | Revisa lecturas y su fecha | Registra una tarea o revisa una propuesta del asistente; confirma o cancela | Consulta el comando y, si está habilitado, el progreso del reto |
| Thinking — objetivo de diseño | Encontrar la información de una planta concreta | Reconocer a qué planta corresponde el nodo | Distinguir dato reciente de ausencia de mediciones | Conservar control sobre la acción | Diferenciar solicitud, recibo y ejecución |
| Feeling — objetivo de diseño | Orden en la colección | Confianza en la asociación | Claridad para decidir | Control de la intervención | Confianza sustentada en estados visibles |
| Cambio frente al As-Is | Información agrupada por planta | Identidad del nodo persistida | Lecturas consultables | Confirmación y reglas del servidor | Seguimiento de tareas, comandos y retos |
| Soporte implementado | Clientes web y móvil | iot y ResourceAccess | SensorReading y consultas | AgentService y Task | Propuestas, recibos y rewards |

**Nota.** Elaboración propia.








Los recorridos de IA, actuadores y recompensas dependen de las capacidades habilitadas por la API. El simulador representa el dispositivo en el alcance revisado. La experiencia no presupone hardware físico, suscripciones de correo ni firma nativa de billetera en Flutter.

```mermaid
flowchart LR
 A[Landing] --> B[Cuenta]
 B --> C[Planta]
 C --> D[Tarea e historial]
 C --> E[Foto o consulta]
 C --> F[Nodo y lecturas]
 E --> G[Propuesta supervisada]
 G --> H{Confirmacion}
 H -->|Aceptar| I[Validacion y comando]
 H -->|Cancelar| J[Conservar conversacion]
 F --> I
```

## 3.2. User Stories




**Tabla N°15**
*User Stories*

<table border="1">
  <tbody>
    <tr>
      <td><strong>Epic / Story ID</strong></td>
      <td><strong>Título</strong></td>
      <td><strong>Descripción</strong></td>
      <td><strong>Criterios de Aceptación</strong></td>
      <td><strong>Relación con Epic</strong></td>
    </tr>
    <tr>
      <td>EP01</td>
      <td>Presencia Digital y Conversión</td>
      <td>
        <strong>Como</strong> visitante o cliente potencial, <strong>quiero</strong> explorar una página de aterrizaje informativa y confiable, <strong>para</strong> entender los beneficios del sistema y registrarme fácilmente en la plataforma.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>EP02</td>
      <td>Gestión de Identidad y Perfil de Usuario</td>
      <td>
        <strong>Como</strong> usuario de la plataforma, <strong>quiero</strong> gestionar mi identidad, seguridad y personalizar la interfaz, <strong>para</strong> tener una experiencia de uso cómoda y visualizar mis estadísticas personales.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>EP03</td>
      <td>Gestión del Inventario Botánico</td>
      <td>
        <strong>Como</strong> cuidador de plantas, <strong>quiero</strong> registrar, editar y documentar visualmente el ciclo de vida de mis plantas, <strong>para</strong> mantener un inventario botánico digital organizado.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>EP04</td>
      <td>Integración IoT y Monitoreo de Variables</td>
      <td>
        <strong>Como</strong> usuario con hardware IoT, <strong>quiero</strong> vincular mis sensores y actuadores a la aplicación, <strong>para</strong> monitorear las métricas ambientales y automatizar el entorno físico de mis plantas.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>EP05</td>
      <td>Planificación y Registro de Cuidados</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> programar recordatorios automáticos y registrar el historial de mis acciones manuales, <strong>para</strong> planificar adecuadamente los cuidados y no olvidar ninguna tarea.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>EP06</td>
      <td>Inteligencia Botánica y Análisis Externo</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> recibir asesoría de un asistente inteligente y consultar datos climáticos locales, <strong>para</strong> obtener recomendaciones expertas y personalizadas según cada especie.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
        <tr>
      <td>EP07</td>
      <td>Gamificación y Recompensas Web3</td>
      <td>
        <strong>Como</strong> usuario constante, <strong>quiero</strong> ser recompensado mediante tecnología blockchain descentralizada, <strong>para</strong> mantener la motivación a largo plazo en el cuidado de mis plantas.
      </td>
      <td>No corresponde</td>
      <td>No corresponde</td>
    </tr>
    <tr>
      <td>US01</td>
      <td>Visualización de beneficios botánicos en el Landing Page</td>
      <td>
        <strong>Como</strong> visitante, <strong>quiero</strong> visualizar una sección informativa sobre los beneficios psicológicos del cuidado de plantas, <strong>para</strong> motivarme a adquirir la solución.
      </td>
      <td>
        <strong>Escenario 1: Acceso a información de bienestar.</strong><br>
        <strong>Dado que</strong> el visitante se encuentra en la página de inicio, <strong>cuando</strong> navega hacia la sección de beneficios, <strong>entonces</strong> el sistema muestra los datos de salud mental y reducción de estrés vinculados a la horticultura.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US02</td>
      <td>Vinculación de dispositivo IoT con la cuenta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> vincular mi dispositivo físico con mi cuenta en la aplicación móvil, <strong>para</strong> visualizar los datos capturados de forma privada y exclusiva.
      </td>
      <td>
        <strong>Escenario 1: Asociación exitosa de hardware.</strong><br>
        <strong>Dado que</strong> el usuario ha iniciado sesión en la aplicación, <strong>cuando</strong> ingresa el identificador único de su kit IoT, <strong>entonces</strong> el sistema vincula el dispositivo a su perfil y confirma la conexión.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US03</td>
      <td>Metricas de Sensor de Gas (Calidad de aire)</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> quiero poder ver las metricas del sensor de gas del dispositivo IoT, <strong>para</strong> estar informado de la calidad del aire y cuidar mejor mi planta.
      </td>
      <td>
        <strong>Escenario 1: Ver metrica de sensor de gas</strong><br>
        <strong>Dado que</strong> miro el dashboard de mi planta, <strong>cuando</strong> verifico el sensor de gas, <strong>entonces</strong> debo poder ver la data de ese sensor
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US04</td>
      <td>Redirección a plataformas desde el Landing Page</td>
      <td>
        <strong>Como</strong> visitante, <strong>quiero</strong> encontrar enlaces directos a la aplicación web y a las tiendas de descarga móvil, <strong>para</strong> acceder a las herramientas de gestión botánica.
      </td>
      <td>
        <strong>Escenario 1: Uso de Call-to-Action (CTA).</strong><br>
        <strong>Dado que</strong> el visitante se encuentra en el Landing Page, <strong>cuando</strong> selecciona el botón de "Acceder a la plataforma" o "Descargar App", <strong>entonces</strong> el sistema le redirige al punto de acceso correspondiente.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US05</td>
      <td>Sistema de Alarma por Extremos</td>
      <td>
        <strong>Como</strong> Usuario, <strong>quiero</strong> que el dispositivo emita una alerta sonora (Buzzer), <strong>para</strong> reaccionar a tiempo si la temperatura sale del rango (10°C - 35°C) o la humedad supera el 50%, <strong>para</strong> asegurar la persistencia de la información.
      </td>
      <td>
        <strong>Escenario 1: Activación de alarma.</strong><br>
        <strong>Dado que</strong> el buzzer está habilitado, <strong>cuando</strong> la temperatura cae a 9°C, <strong>entonces</strong> el componente físico emite un sonido de alerta de forma inmediata.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US06</td>
      <td>Registro de nueva planta y asignación de especie</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> registrar una nueva planta seleccionando su especie específica (ej. Portulacaria afra), <strong>para</strong> que el sistema asigne automáticamente los umbrales ideales de temperatura, humedad y luz al dispositivo IoT.
      </td>
      <td>
        <strong>Escenario 1: Carga de umbrales automáticos.</strong><br>
        <strong>Dado que</strong> el usuario registra una nueva planta, <strong>cuando</strong> selecciona la especie "Portulacaria afra", <strong>entonces</strong> el sistema configura sus límites biológicos (ej. 10°C - 35°C) y la muestra en el dashboard.<br><br>
        <strong>Escenario 2: Registro de planta desde mobile.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de registro de planta de la aplicación móvil, <strong>cuando</strong> completa los campos de nombre, especie, descripción, fecha de adquisición (máximo el día actual), nivel de humedad (alta/riego cada 2 días, media/riego cada 4 días, baja/riego cada 7 días), foto mediante URL y umbrales de alerta IoT (temperatura, humedad, luz mínima), <strong>entonces</strong> el sistema guarda la planta con todos los parámetros y la muestra en el listado de plantas.
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US07</td>
      <td>Visualización del historial de cuidados</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> consultar el historial de acciones realizadas sobre cada una de mis plantas, <strong>para</strong> identificar patrones y mejorar mis rutinas de cuidado.
      </td>
      <td>
        <strong>Escenario 1: Acceso al historial.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en el detalle de una planta, <strong>cuando</strong> selecciona la opción "Ver historial", <strong>entonces</strong> el sistema muestra una lista cronológica de las acciones registradas.<br><br>
        <strong>Escenario 2: Historial vacío.</strong><br>
        <strong>Dado que</strong> el usuario accede al historial de una planta recién registrada, <strong>cuando</strong> no existe ninguna acción previa, <strong>entonces</strong> el sistema muestra un mensaje indicando que aún no hay cuidados registrados.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US08</td>
      <td>Monitoreo de Humedad de Tierra</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> ver el porcentaje de humedad del suelo, <strong>para</strong> saber si la tierra está seca.
      </td>
      <td>
        <strong>Escenario 1: Visualización de humedad.</strong><br>
        <strong>Dado que</strong> el sensor de humedad envía datos, <strong>cuando</strong> el usuario abre la app, <strong>entonces</strong> visualiza el porcentaje real de agua en el sustrato.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US09</td>
      <td>Registro manual de cuidados complementarios</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> registrar manualmente acciones que el sistema IoT no realiza (como poda, cambio de sustrato o fertilización), <strong>para</strong> mantener un inventario botánico digital 100% completo.
      </td>
      <td>
        <strong>Escenario 1: Adición de cuidado físico.</strong><br>
        <strong>Dado que</strong> el usuario realizó una tarea de mantenimiento, <strong>cuando</strong> selecciona "Registrar cuidado", elige "Fertilización" y confirma, <strong>entonces</strong> el sistema lo agrega a la línea de tiempo cronológica de la planta.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US10</td>
      <td>Integración de IA mediante el backend</td>
      <td><strong>Como</strong> Developer, <strong>quiero</strong> consumir las capacidades de IA mediante la API del servidor, <strong>para</strong> centralizar credenciales, autorización y tratamiento de errores.</td>
      <td><strong>Dado que</strong> un cliente autenticado realiza una consulta autorizada, <strong>cuando</strong> el backend utiliza el proveedor configurado, <strong>entonces</strong> devuelve el resultado o un error seguro sin exponer sus credenciales. <br><br><strong>Dado que</strong> el proveedor no está configurado, <strong>cuando</strong> se consulta la capacidad, <strong>entonces</strong> se informa su indisponibilidad.</td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US11</td>
      <td>Subir fotos de una planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> subir una imagen de una planta a lo largo del tiempo, <strong>para</strong> saber qué planta es.
      </td>
      <td>
        <strong>Escenario 1: Foto añadida desde web.</strong><br>
        <strong>Dado que</strong> el usuario selecciona una foto desde su dispositivo, <strong>cuando</strong> se procesa el archivo, <strong>entonces</strong> el sistema la carga y muestra la imagen de la planta.<br><br>
        <strong>Escenario 2: Foto mediante URL desde mobile.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de registro o edición de planta en la aplicación móvil, <strong>cuando</strong> ingresa una URL de imagen válida, <strong>entonces</strong> el sistema muestra la vista previa y guarda la referencia de la imagen.
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US12</td>
      <td>Eliminación de planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> eliminar una planta de mi lista, <strong>para</strong> quitar aquellas que ya no tengo o que se han perdido.
      </td>
      <td>
        <strong>Escenario 1: Eliminación confirmada.</strong><br>
        <strong>Dado que</strong> el usuario solicitó eliminar la planta, <strong>cuando</strong> confirma la acción, <strong>entonces</strong> el sistema elimina la planta y muestra: "Planta eliminada correctamente".<br><br>
        <strong>Escenario 2: Cancelación de eliminación.</strong><br>
        <strong>Dado que</strong> el usuario es consultado sobre la eliminación, <strong>cuando</strong> cancela la acción, <strong>entonces</strong> el sistema no realiza cambios.
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US13</td>
      <td>Inicio sesión de usuario</td>
      <td>
        <strong>Como</strong> usuario registrado, <strong>quiero</strong> iniciar sesión con mi correo y contraseña, <strong>para</strong> acceder a mi cuenta y mis plantas monitoreadas.
      </td>
      <td>
        <strong>Escenario 1: Inicio de sesión exitoso.</strong><br>
        <strong>Dado que</strong> el usuario ingresó credenciales correctas, <strong>cuando</strong> presiona "Iniciar sesión", <strong>entonces</strong> el sistema lo redirige a su panel principal.<br><br>
        <strong>Escenario 2: Credenciales incorrectas.</strong><br>
        <strong>Dado que</strong> el usuario ingresó mal sus datos, <strong>cuando</strong> presiona "Iniciar sesión", <strong>entonces</strong> el sistema muestra: "Correo o contraseña incorrectos".<br><br>
        <strong>Escenario 3: Campos vacíos.</strong><br>
        <strong>Dado que</strong> el usuario dejó campos vacíos, <strong>cuando</strong> intenta iniciar sesión, <strong>entonces</strong> el sistema muestra: "Por favor, completa todos los campos".
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US14</td>
      <td>Registrarse en la app</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> registrarme en la app, <strong>para</strong> crear mi cuenta y acceder a sus funcionalidades.
      </td>
      <td>
        <strong>Escenario 1: Registro exitoso.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la pantalla de registro, <strong>cuando</strong> completa los datos requeridos y pulsa "Registrarse", <strong>entonces</strong> el sistema debe crear una cuenta nueva y mostrarle la pantalla principal.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US15</td>
      <td>Edición de datos personales</td>
      <td>
        <strong>Como</strong> usuario registrado, <strong>quiero</strong> poder actualizar mis datos personales, <strong>para</strong> mantener mi perfil al día con mi información actual.
      </td>
      <td>
        <strong>Escenario 1: Visualización de datos.</strong><br>
        <strong>Dado que</strong> el usuario ha iniciado sesión, <strong>cuando</strong> accede a la sección de perfil, <strong>entonces</strong> el sistema debe mostrar los datos actuales en campos editables.<br><br>
        <strong>Escenario 2: Actualización exitosa desde web.</strong><br>
        <strong>Dado que</strong> el usuario ha editado su información en la web, <strong>cuando</strong> hace clic en "Guardar cambios", <strong>entonces</strong> el sistema valida los campos y actualiza la base de datos.<br><br>
        <strong>Escenario 3: Edición de nombre desde mobile.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de edición de perfil de la aplicación móvil, <strong>cuando</strong> modifica únicamente el nombre y presiona guardar, <strong>entonces</strong> el sistema actualiza el nombre en la base de datos y muestra la confirmación.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US16</td>
      <td>Edición de datos de planta</td>
      <td>
        <strong>Como</strong> usuario que cuida plantas, <strong>quiero</strong> editar la información de una planta registrada, <strong>para</strong> actualizar datos como su nombre, tipo o imagen.
      </td>
      <td>
        <strong>Escenario 1: Edición exitosa.</strong><br>
        <strong>Dado que</strong> el usuario accedió a los datos de la planta, <strong>cuando</strong> cambió los datos y guardó, <strong>entonces</strong> el sistema muestra: "Datos de la planta actualizados correctamente".
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US17</td>
      <td>Modo oscuro en la interfaz</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> activar el modo oscuro, <strong>para</strong> usar la aplicación en ambientes con poca luz.
      </td>
      <td>
        <strong>Escenario 1: Tema aplicado.</strong><br>
        <strong>Dado que</strong> la opción está disponible en configuración, <strong>cuando</strong> el usuario activa el modo oscuro, <strong>entonces</strong> el sistema cambia la interfaz a colores oscuros inmediatamente.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US18</td>
      <td>Comparar planes de suscripción</td>
      <td>
        <strong>Como</strong> visitante de la landing page, <strong>quiero</strong> comparar fácilmente los planes de suscripción, <strong>para</strong> elegir el que mejor se ajuste a mis necesidades.
      </td>
      <td>
        <strong>Escenario 1: Comparación de planes.</strong><br>
        <strong>Dado que</strong> el visitante se encuentra en la landing page, <strong>cuando</strong> se desplaza hasta la sección de planes, <strong>entonces</strong> debe visualizar claramente los distintos planes de suscripción con sus características.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US19</td>
      <td>Cambio de correo electrónico asociado</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> cambiar el correo electrónico asociado a mi cuenta, <strong>para</strong> asegurar que las notificaciones lleguen a la dirección correcta.
      </td>
      <td>
        <strong>Escenario 1: Cambio exitoso.</strong><br>
        <strong>Dado que</strong> el usuario ha ingresado un nuevo correo válido, <strong>cuando</strong> hace clic en "Guardar cambios", <strong>entonces</strong> el sistema verifica el formato y actualiza el correo en la base de datos.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US20</td>
      <td>Selección de idioma</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> elegir el idioma de la página web, <strong>para</strong> usarla cómodamente.
      </td>
      <td>
        <strong>Escenario 1: Selección de idioma.</strong><br>
        <strong>Dado que</strong> se muestra un selector de idioma, <strong>cuando</strong> el usuario selecciona "Español", <strong>entonces</strong> todo el contenido visible cambia a ese idioma y se mantiene al navegar.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US21</td>
      <td>Preguntas Frecuentes - FAQ</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> visualizar una sección de dudas comunes sobre el cuidado de plantas, <strong>para</strong> entender rápido cómo me ayudará la plataforma.
      </td>
      <td>
        <strong>Escenario 1: Despliegue de respuestas.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la sección de FAQ, <strong>cuando</strong> hace clic sobre una pregunta específica, <strong>entonces</strong> el sistema despliega el texto con la respuesta detallada de forma fluida.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US22</td>
      <td>Visualización de Testimonios de Usuarios</td>
      <td>
        <strong>Como</strong> visitante, <strong>quiero</strong> leer experiencias breves de otros usuarios, <strong>para</strong> tener mayor confianza en el producto antes de registrarme.
      </td>
      <td>
        <strong>Escenario 1: Lectura de reseñas.</strong><br>
        <strong>Dado que</strong> el visitante se desplaza por el Landing Page, <strong>cuando</strong> visualiza la sección de testimonios, <strong>entonces</strong> el sistema le muestra un carrusel o cuadrícula estática con reseñas.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US23</td>
      <td>Botones de llamado a la acción para Registro</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> encontrar botones llamativos de "Empieza ahora", <strong>para</strong> ser redirigido de inmediato al formulario de registro.
      </td>
      <td>
        <strong>Escenario 1: Redirección exitosa a la Web App.</strong><br>
        <strong>Dado que</strong> el usuario lee una sección del Landing Page, <strong>cuando</strong> hace clic en "Empieza ahora" o "Únete", <strong>entonces</strong> el sistema lo redirige a la vista de sign-up.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US24</td>
      <td>Acceso a Redes Sociales y Contacto en Footer</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> encontrar enlaces a las redes sociales del proyecto en el pie de página, <strong>para</strong> comunicarme con el equipo de soporte.
      </td>
      <td>
        <strong>Escenario 1: Redirección a redes sociales.</strong><br>
        <strong>Dado que</strong> el visitante se encuentra en el footer, <strong>cuando</strong> hace clic en uno de los íconos de redes sociales, <strong>entonces</strong> el sistema abre una nueva pestaña al perfil oficial.<br><br>
        <strong>Escenario 2: Enlace de contacto por correo.</strong><br>
        <strong>Dado que</strong> el visitante está en el footer, <strong>cuando</strong> hace clic en el correo de soporte, <strong>entonces</strong> se abre la aplicación de correo predeterminada.
      </td>
      <td>EP01</td>
    </tr>
    <tr>
      <td>US25</td>
      <td>Visualización de perfil de usuario</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> ver mi perfil, <strong>para</strong> tener una visión general de mis actividades de cuidado.
      </td>
      <td>
        <strong>Escenario 1: Perfil con datos.</strong><br>
        <strong>Dado que</strong> el usuario tiene plantas y tareas, <strong>cuando</strong> ingresa al perfil, <strong>entonces</strong> el perfil muestra estadísticas como cantidad de plantas y tareas realizadas.<br><br>
        <strong>Escenario 2: Perfil sin datos.</strong><br>
        <strong>Dado que</strong> el usuario es nuevo, <strong>cuando</strong> ingresa al perfil, <strong>entonces</strong> el sistema muestra: "Aún no has registrado plantas ni actividades".<br><br>
        <strong>Escenario 3: Perfil desde mobile.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de perfil de la aplicación móvil, <strong>cuando</strong> accede a la sección, <strong>entonces</strong> el sistema muestra el nombre, el correo registrado, el plan de suscripción actual (Basic, Premium o Pro), un toggle para activar o desactivar notificaciones y un botón para cerrar sesión.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US26</td>
      <td>Visualización de tareas con fechas</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> ver mis tareas del día por fechas, <strong>para</strong> poder organizarme mejor en el cuidado de las plantas.
      </td>
      <td>
        <strong>Escenario 1: Tareas con fechas.</strong><br>
        <strong>Dado que</strong> el usuario tiene tareas, <strong>cuando</strong> accede a Tareas, <strong>entonces</strong> el sistema muestra las tareas con sus respectivas fechas.<br><br>
        <strong>Escenario 2: No hay tareas.</strong><br>
        <strong>Dado que</strong> no hay tareas programadas, <strong>cuando</strong> ingresa, <strong>entonces</strong> el sistema no muestra tareas ni fechas.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US27</td>
      <td>Visualización de tareas de cuidado</td>
      <td>
        <strong>Como</strong> usuario con plantas registradas, <strong>quiero</strong> ver las tareas pendientes de cuidado, <strong>para</strong> saber qué debo hacer cada día.
      </td>
      <td>
        <strong>Escenario 1: Tareas del día visibles.</strong><br>
        <strong>Dado que</strong> el usuario tiene tareas programadas, <strong>cuando</strong> entra al panel principal o calendario, <strong>entonces</strong> se muestra la lista de tareas del día.<br><br>
        <strong>Escenario 2: Sin tareas pendientes.</strong><br>
        <strong>Dado que</strong> no hay tareas para hoy, <strong>cuando</strong> entra al panel, <strong>entonces</strong> se muestra: "No hay tareas para hoy".
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US28</td>
      <td>Configuración de tareas</td>
      <td>
        <strong>Como</strong> usuario que cuida plantas, <strong>quiero</strong> configurar tareas para regar o fertilizar, <strong>para</strong> no olvidar sus cuidados.
      </td>
      <td>
        <strong>Escenario 1: Tarea creada.</strong><br>
        <strong>Dado que</strong> el usuario eligió la tarea, hora y frecuencia, <strong>cuando</strong> guarda la tarea, <strong>entonces</strong> el sistema confirma: "Tarea creada correctamente".<br><br>
        <strong>Escenario 2: Notificación enviada.</strong><br>
        <strong>Dado que</strong> el usuario tiene una tarea activa, <strong>cuando</strong> llega la hora de la tarea, <strong>entonces</strong> el sistema muestra una notificación de recordatorio.<br><br>
        <strong>Escenario 3: Creación de tarea desde mobile.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de nueva tarea de la aplicación móvil, <strong>cuando</strong> ingresa el nombre de la tarea, selecciona una planta de su listado, escoge una fecha y agrega notas opcionales, <strong>entonces</strong> el sistema crea la tarea y la muestra en la vista de tareas programadas.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US29</td>
      <td>Acceder a perfil de planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> acceder a los perfiles de las plantas que poseo, <strong>para</strong> ver su información actual.
      </td>
      <td>
        <strong>Escenario 1: Usuario accede al perfil de una planta.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la pantalla principal donde se listan sus plantas, <strong>cuando</strong> selecciona una planta de la lista, <strong>entonces</strong> debe visualizar el perfil detallado de la planta con su información actual.
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US30</td>
      <td>Vinculación con datos climáticos locales</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> que el sistema tenga en cuenta el clima local al recomendar cuidados, <strong>para</strong> evitar regar cuando ya ha llovido.
      </td>
      <td>
        <strong>Escenario 1: Clima disponible.</strong><br>
        <strong>Dado que</strong> el usuario ha autorizado su ubicación, <strong>cuando</strong> consulta las recomendaciones de cuidado, <strong>entonces</strong> el sistema informa si ha llovido y sugiere evitar el riego.<br><br>
        <strong>Escenario 2: Clima no disponible.</strong><br>
        <strong>Dado que</strong> no es posible obtener el clima, <strong>cuando</strong> consulta, <strong>entonces</strong> el sistema muestra el mensaje de error verificando la conexión.
      </td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US31</td>
      <td>Telemetría de Temperatura Ambiental</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> visualizar la temperatura ambiental de mi planta, <strong>para</strong> evitar que se queme o se congele.
      </td>
      <td>
        <strong>Escenario 1: Visualización de temperatura.</strong><br>
        <strong>Dado que</strong> el sensor de temperatura está activo, <strong>cuando</strong> el usuario revisa el perfil de la planta, <strong>entonces</strong> ve la temperatura en grados Celsius actualizada.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US32</td>
      <td>Control Manual de Riego</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> activar la bomba de agua desde mi celular, <strong>para</strong> regar mi planta a distancia.
      </td>
      <td>
        <strong>Escenario 1: Solicitud de regado exitoso.</strong><br>
        <strong>Dado que</strong> el dispositivo IoT está vinculado, <strong>cuando</strong> el usuario presiona "Regar ahora", <strong>entonces</strong> la señal llega al kit, el actuador se activa y confirma el éxito en la app.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US33</td>
      <td>Control Manual y Automático de Luz UV</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> gestionar el foco UV en modos ON, OFF o AUTO, <strong>para</strong> asegurar que mi planta reciba luz cuando el sensor LDR detecte niveles inferiores a los umbrales establecidos.
      </td>
      <td>
        <strong>Escenario 1: Activación automática por baja luz.</strong><br>
        <strong>Dado que</strong> el sistema está en modo AUTO, <strong>cuando</strong> el LDR registra luz, <strong>entonces</strong> el Relay enciende el foco UV y actualiza el estado en la interfaz.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US34</td>
      <td>Visualización y Control Físico (LCD y Botones)</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> usar botones físicos y pantallas LCD, <strong>para</strong> alternar los modos de los actuadores y ver las métricas sin necesidad de abrir la aplicación.
      </td>
      <td>
        <strong>Escenario 1: Cambio de modo mediante botón.</strong><br>
        <strong>Dado que</strong> eel usuario presiona el botón físico correspondiente al Servo, <strong>cuando</strong> el sistema registra el evento, <strong>entonces</strong> el LCD 2 actualiza el texto de estado alternando entre ON, OFF y AUTO.<br><br>
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US35</td>
      <td>Consulta a Agente Autónomo Botánico</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> interactuar con el Agente Inteligente, <strong>para</strong> recibir diagnósticos personalizados y delegar acciones sobre mis plantas.
      </td>
      <td>
        <strong>Escenario 1: Asistencia mediante Chat Inteligente.</strong><br>
        <strong>Dado que</strong> el Agente está disponible, <strong>cuando</strong> el usuario hace una consulta botánica, <strong>entonces</strong> el Agente procesa el contexto mediante LLM y responde con consejos precisos.
      </td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US36</td>
      <td>Monitoreo de Luminosidad (Sensor LDR)</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> visualizar el porcentaje de luz que recibe mi planta en tiempo real, <strong>para</strong> garantizar que mantenga su color y salud óptima.
      </td>
      <td>
        <strong>Escenario 1: Recepción de datos de luz.</strong><br>
        <strong>Dado que</strong> el fotorresistor está activo, <strong>cuando</strong> ocurren cambios significativos en la iluminación, <strong>entonces</strong> el sistema mapea el valor de 0 a 100% y lo muestra en el dashboard.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US37</td>
      <td>Monitoreo climático local desde mobile</td>
      <td>
        <strong>Como</strong> usuario mobile, <strong>quiero</strong> ver la temperatura y humedad de mi zona geográfica detectada por el teléfono, <strong>para</strong> cuidar mejor mis plantas.
      </td>
      <td>
        <strong>Escenario 1: Clima disponible.</strong><br>
        <strong>Dado que</strong> el usuario ha autorizado el permiso de ubicación, <strong>cuando</strong> abre la vista plantas en la aplicación móvil, <strong>entonces</strong> el sistema muestra la temperatura ambiental y humedad de su zona geográfica actual.<br><br>
        <strong>Escenario 2: Permiso de ubicación no concedido.</strong><br>
        <strong>Dado que</strong> el usuario no ha concedido el permiso de ubicación, <strong>cuando</strong> abre la vista plantas, <strong>entonces</strong> el sistema muestra un mensaje indicando que no se puede obtener el clima local.
      </td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US38</td>
      <td>Configurar nivel de humedad en registro de planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> seleccionar nivel de humedad (alta/riego cada 2 días, media/riego cada 4 días, baja/riego cada 7 días) al registrar una planta desde mobile, <strong>para</strong> que el sistema calcule automáticamente la frecuencia de riego.
      </td>
      <td>
        <strong>Escenario 1: Selección exitosa de nivel.</strong><br>
        <strong>Dado que</strong> el usuario está registrando una nueva planta en la aplicación móvil, <strong>cuando</strong> selecciona un nivel de humedad (alta, media o baja), <strong>entonces</strong> el sistema asigna automáticamente la frecuencia de riego correspondiente y la guarda junto con los datos de la planta.
      </td>
      <td>EP03</td>
    </tr>
    <tr>
      <td>US39</td>
      <td>Configurar umbrales de alerta IoT al registrar planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> definir umbrales de temperatura, humedad y luz mínima al registrar mi planta, <strong>para</strong> recibir alertas personalizadas según las necesidades de mi especie.
      </td>
      <td>
        <strong>Escenario 1: Umbrales configurados.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en el registro de planta, <strong>cuando</strong> completa los campos de umbral de temperatura mínima, temperatura máxima, humedad mínima, humedad máxima y luz mínima, <strong>entonces</strong> el sistema guarda los umbrales y los asocia al perfil de la planta.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US40</td>
      <td>Vincular dispositivo IoT desde perfil de planta</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> acceder a la vista de vinculación IoT desde el detalle de mi planta, <strong>para</strong> conectar el hardware a la planta registrada.
      </td>
      <td>
        <strong>Escenario 1: Redirección a vinculación.</strong><br>
        <strong>Dado que</strong> el usuario ha abierto el card de una planta en la aplicación móvil, <strong>cuando</strong> presiona el botón de vincular dispositivo IoT, <strong>entonces</strong> el sistema redirige a la vista de emparejamiento IoT para asociar el hardware.
      </td>
      <td>EP04</td>
    </tr>
    <tr>
      <td>US41</td>
      <td>Marcar tarea como completada</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> marcar una tarea como completada, <strong>para</strong> llevar un registro de las actividades realizadas.
      </td>
      <td>
        <strong>Escenario 1: Tarea marcada como completada.</strong><br>
        <strong>Dado que</strong> el usuario tiene una tarea pendiente en la vista de tareas, <strong>cuando</strong> presiona el botón de completar, <strong>entonces</strong> el sistema actualiza el estado de la tarea a "completada" y la muestra visualmente como realizada.<br><br>
        <strong>Escenario 2: Tarea ya completada.</strong><br>
        <strong>Dado que</strong> la tarea ya fue marcada como completada previamente, <strong>cuando</strong> el usuario intenta marcarla nuevamente, <strong>entonces</strong> el botón de completar ya no está disponible.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US42</td>
      <td>Eliminar tarea programada</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> borrar una tarea programada, <strong>para</strong> eliminar las que ya no necesito.
      </td>
      <td>
        <strong>Escenario 1: Eliminación confirmada.</strong><br>
        <strong>Dado que</strong> el usuario solicitó eliminar una tarea, <strong>cuando</strong> confirma la acción en el modal de confirmación, <strong>entonces</strong> el sistema elimina la tarea y la remueve de la lista.<br><br>
        <strong>Escenario 2: Cancelación de eliminación.</strong><br>
        <strong>Dado que</strong> el usuario es consultado sobre la eliminación, <strong>cuando</strong> cancela la acción, <strong>entonces</strong> el sistema no realiza cambios en la lista de tareas.
      </td>
      <td>EP05</td>
    </tr>
    <tr>
      <td>US43</td>
      <td>Visualizar datos de cuenta en perfil mobile</td>
      <td>
        <strong>Como</strong> usuario mobile, <strong>quiero</strong> ver mi nombre, correo y plan de suscripción en el perfil, <strong>para</strong> conocer el estado de mi cuenta.
      </td>
      <td>
        <strong>Escenario 1: Datos visibles en perfil.</strong><br>
        <strong>Dado que</strong> el usuario ha iniciado sesión en la aplicación móvil, <strong>cuando</strong> accede a la vista de perfil, <strong>entonces</strong> el sistema muestra su nombre, correo electrónico registrado y plan de suscripción actual.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US44</td>
      <td>Cambiar plan de suscripción desde mobile</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> alternar entre Basic, Premium y Pro desde el perfil, <strong>para</strong> ajustar mi plan según mis necesidades.
      </td>
      <td>
        <strong>Escenario 1: Cambio de plan exitoso.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de perfil de la aplicación móvil, <strong>cuando</strong> selecciona un nuevo plan de suscripción (Basic, Premium o Pro), <strong>entonces</strong> el sistema actualiza el plan y muestra la confirmación del cambio.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US45</td>
      <td>Gestionar notificaciones locales en móvil</td>
      <td><strong>Como</strong> usuario, <strong>quiero</strong> activar o desactivar los avisos locales de cuidados, <strong>para</strong> controlar los recordatorios del teléfono.</td>
      <td><strong>Dado que</strong> el usuario habilita los avisos y concede el permiso necesario, <strong>cuando</strong> se programa un recordatorio, <strong>entonces</strong> el servicio local puede mostrarlo. <br><br><strong>Dado que</strong> los avisos están habilitados, <strong>cuando</strong> el usuario los desactiva, <strong>entonces</strong> se conserva la preferencia y se cancelan los avisos locales. No se declara un servicio push remoto implementado.</td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US46</td>
      <td>Cerrar sesión desde mobile</td>
      <td>
        <strong>Como</strong> usuario, <strong>quiero</strong> un botón para cerrar sesión desde el perfil, <strong>para</strong> salir de mi cuenta de forma segura.
      </td>
      <td>
        <strong>Escenario 1: Cierre de sesión exitoso.</strong><br>
        <strong>Dado que</strong> el usuario se encuentra en la vista de perfil de la aplicación móvil, <strong>cuando</strong> presiona el botón "Cerrar sesión", <strong>entonces</strong> el sistema cierra la sesión y redirige a la pantalla de inicio de sesión.
      </td>
      <td>EP02</td>
    </tr>
    <tr>
      <td>US47</td>
      <td>Análisis orientativo de fotografías</td>
      <td><strong>Como</strong> usuario, <strong>quiero</strong> analizar una fotografía de mi planta mediante IA, <strong>para</strong> consultar observaciones y orientación de cuidado.</td>
      <td><strong>Dado que</strong> se envía una imagen válida con una clave de solicitud, <strong>cuando</strong> el servidor la acepta, <strong>entonces</strong> entrega un trabajo identificable cuyo estado puede consultarse. <br><br><strong>Dado que</strong> el trabajo termina, <strong>cuando</strong> el usuario consulta su resultado, <strong>entonces</strong> obtiene observaciones y recomendaciones, un resultado inconcluso o un error seguro. No se garantiza precisión diagnóstica.</td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US48</td>
      <td>Acciones supervisadas desde el asistente</td>
      <td><strong>Como</strong> usuario, <strong>quiero</strong> revisar y confirmar propuestas de acciones de cuidado desde el asistente, <strong>para</strong> conservar el control sobre mis dispositivos.</td>
      <td><strong>Dado que</strong> existe una propuesta vigente sobre una planta propia, <strong>cuando</strong> su propietario confirma, <strong>entonces</strong> el servidor valida nodo, lecturas y límites antes de crear el comando. <br><br><strong>Dado que</strong> la propuesta caducó o las condiciones no permiten la acción, <strong>cuando</strong> se confirma, <strong>entonces</strong> la API rechaza la operación sin ejecutar un nuevo comando. Una propuesta puede cancelarse antes de confirmarse.</td>
      <td>EP06</td>
    </tr>
    <tr>
      <td>US49</td>
      <td>Emisión de medallas GreenBadge en Sepolia</td>
      <td><strong>Como</strong> usuario constante, <strong>quiero</strong> reclamar una medalla para mi billetera verificada cuando mi reto sea elegible, <strong>para</strong> conservar un reconocimiento digital de cuidado.</td>
      <td><strong>Dado que</strong> un reto cumple las reglas de telemetría y existe una billetera verificada, <strong>cuando</strong> se reclama y la integración está habilitada, <strong>entonces</strong> el servidor tramita la emisión y permite consultar su estado. <br><br><strong>Dado que</strong> no se cumple la elegibilidad o falta configuración, <strong>cuando</strong> se solicita la emisión, <strong>entonces</strong> no se comunica una medalla como confirmada. El reto representa reglas de datos, no certificación de salud vegetal.</td>
      <td>EP07</td>
    </tr>
    <tr>
      <td>US50</td>
      <td>Consulta de billetera y medallas</td>
      <td><strong>Como</strong> usuario, <strong>quiero</strong> consultar mi billetera vinculada y el estado de mis retos y medallas, <strong>para</strong> seguir mis logros.</td>
      <td><strong>Dado que</strong> el propietario consulta recompensas, <strong>cuando</strong> existen retos, <strong>entonces</strong> se muestran sus estados sin reenviar una reclamación. <br><br><strong>Dado que</strong> la billetera aún no está verificada, <strong>cuando</strong> se accede desde móvil, <strong>entonces</strong> se ofrece continuar en la web para completar la firma con la misma cuenta.</td>
      <td>EP07</td>
    </tr>
  </tbody>
</table>

**Nota.** Elaboración propia.







<div style="page-break-before: always;"></div>

### 3.2.1. Technical Stories del contrato implementado

Estas historias documentan responsabilidades del backend que no dependen de una pantalla específica. Sus identificadores organizan el contrato de cierre y no se presentan como tickets históricos ni incorporan estimaciones retrospectivas.




**Tabla N°16**
*Technical Stories del contrato implementado*

| ID | Título | Descripción | Criterios de aceptación | Relación |
|---|---|---|---|---|
| TS01 | Autorización por recurso | Como Developer, quiero comprobar propiedad en servidor para proteger datos entre cuentas | Given una cuenta válida y una planta ajena, When se consulta el recurso protegido, Then la respuesta no expone sus datos | US06, US29, US02 |
| TS02 | Idempotencia de análisis | Como Developer, quiero identificar reenvíos para evitar trabajos duplicados | Given propietario, clave e imagen iguales, When se repite el envío, Then se recupera el mismo trabajo; con contenido distinto se rechaza el conflicto | US11, US47 |
| TS03 | Comando supervisado | Como Developer, quiero validar propuestas antes de convertirlas en comandos | Given una propuesta vencida o sin condiciones válidas, When se confirma, Then la API no crea una nueva acción | US48 |
| TS04 | Sincronización de dispositivo | Como Developer, quiero recibir lecturas y recibos autorizados para mantener trazabilidad | Given un nodo autorizado, When se recibe telemetría o un recibo, Then se actualiza el registro correspondiente sin atribuir ejecución a una simple entrega | US02, US31, US48 |
| TS05 | Verificación de billetera | Como Developer, quiero verificar un desafío de firma para asociar una dirección con su propietario | Given un desafío vencido o consumido, When se intenta verificar, Then se rechaza su reutilización | US49, US50 |
| TS06 | Migraciones reproducibles | Como Developer, quiero versionar el esquema para separar cambios de datos y despliegue | Given una base compatible con la versión, When inicia el perfil MySQL, Then Flyway aplica sus migraciones y Hibernate valida el esquema según configuración | Persistencia transversal |

**Nota.** Elaboración propia.








## 3.3. Impact Mapping



**Figura N°8**
*impact mapping*

<p align="center">

  <img src="Images/cap3/Impact-Mapping_Novato.png" alt="impact mapping" width="80%">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<p align="center">
  Impact Mapping 1 - Elaboración propia
</p>

<br>




**Figura N°9**
*impact mapping*

<p align="center">

  <img src="Images/cap3/Impact-Mapping_Experto.png" alt="impact mapping" width="80%">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<p align="center">
  Impact Mapping 2 - Elaboración propia
</p>


<div style="page-break-before: always;"></div>

## 3.4. Product Backlog




**Tabla N°17**
*Product Backlog*

| # Orden | User Story Id | Título | Descripción | Story Points (1 / 2 / 3 / 5 / 8) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | US01 | Visualización de beneficios botánicos en el Landing Page | Como visitante, quiero visualizar una sección informativa sobre los beneficios psicológicos del cuidado de plantas para motivarme a adquirir la solución. | 2 |
| 2 | US18 | Comparar planes de suscripción | Como visitante de la landing page, quiero comparar fácilmente los planes de suscripción para elegir el que mejor se ajuste a mis necesidades. | 2 |
| 3 | US21 | Preguntas Frecuentes - FAQ | Como usuario, quiero visualizar una sección de dudas comunes sobre el cuidado de plantas, para entender rápido cómo me ayudará la plataforma. | 2 |
| 4 | US22 | Visualización de Testimonios de Usuarios | Como usuario, quiero leer experiencias breves de otros usuarios que han utilizado la aplicación, para tener mayor confianza en el producto antes de tomar la decisión de registrarme. | 2 |
| 5 | US04 | Redirección a plataformas desde el Landing Page | Como visitante, quiero encontrar enlaces directos a la aplicación web y a las tiendas de descarga móvil para acceder a las herramientas de gestión botánica. | 1 |
| 6 | US23 | Botones de llamado a la acción para Registro | Como usuario, quiero encontrar botones llamativos de "Empieza ahora" en puntos estratégicos de la página, para ser redirigido de inmediato y sin fricciones al formulario de registro. | 1 |
| 7 | US24 | Acceso a Redes Sociales y Contacto en Footer | Como usuario, quiero encontrar enlaces a las redes sociales del proyecto y medios de contacto en el pie de página, para seguir sus actualizaciones o comunicarme con el equipo de soporte. | 1 |
| 8 | US20 | Selección de idioma | Como usuario, quiero elegir el idioma de la pagina web para usarla cómodamente. | 3 |
| 9 | US14 | Registrarse en la app | Como usuario quiero registrarme en la app para crear mi cuenta y acceder a sus funcionalidades. | 5 |
| 10 | US13 | Inicio sesión de usuario | Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a mi cuenta y mis plantas monitoreadas. | 3 |
| 11 | US25 | Visualización de perfil de usuario | Como usuario, quiero ver mi perfil, para tener una visión general de mis actividades de cuidado. | 2 |
| 12 | US15 | Edición de datos personales | Como usuario registrado, quiero poder actualizar mis datos personales, para mantener mi perfil al día con mi información actual. | 3 |
| 13 | US19 | Cambio de correo electrónico asociado | Como usuario, quiero cambiar el correo electrónico asociado a mi cuenta, para asegurar que las notificaciones y comunicaciones lleguen a la dirección correcta. | 2 |
| 14 | US17 | Modo oscuro en la interfaz | Como usuario, quiero activar el modo oscuro, para usar la aplicación en ambientes con poca luz. | 3 |
| 15 | US06 | Registro de nueva planta y asignación de especie | Como usuario, quiero registrar una nueva planta seleccionando su especie específica, para que el sistema asigne automáticamente los umbrales ideales al dispositivo IoT. | 5 |
| 16 | US11 | Subir fotos de una planta | Como usuario, quiero subir una imagen de una planta a lo largo del tiempo, para saber que planta es. | 3 |
| 17 | US29 | Acceder a perfil de planta | Como usuario, quiero acceder a los perfiles de las plantas que poseo para ver su información actual. | 2 |
| 18 | US16 | Edición de datos de planta | Como usuario que cuida plantas, quiero editar la información de una planta registrada, para actualizar datos como su nombre, tipo o imagen. | 3 |
| 19 | US12 | Eliminación de planta | Como usuario, quiero eliminar una planta de mi lista, para quitar aquellas que ya no tengo o que se han perdido. | 2 |
| 20 | US28 | Configuración de tareas | Como usuario que cuida plantas, quiero configurar tareas para regar o fertilizar, para no olvidar sus cuidados. | 5 |
| 21 | US27 | Visualización de tareas de cuidado | Como usuario con plantas registradas, quiero ver las tareas pendientes de cuidado, para saber qué debo hacer cada día. | 2 |
| 22 | US26 | Visualización de tareas con fechas | Como usuario, quiero ver mis tareas del día por fechas para poder organizarme mejor en el cuidado de las mismas. | 3 |
| 23 | US09 | Registro manual de cuidados complementarios | Como usuario, quiero registrar manualmente acciones que el sistema IoT no realiza, para mantener un inventario botánico digital 100% completo. | 3 |
| 24 | US07 | Visualización del historial de cuidados | Como usuario, quiero consultar el historial de acciones realizadas sobre cada una de mis plantas para identificar patrones y mejorar mis rutinas de cuidado. | 3 |
| 25 | US34 | Visualización y Control Físico (LCD y Botones) | Como usuario frente al dispositivo, quiero usar botones físicos y pantallas LCD, para alternar los modos de los actuadores y ver las métricas sin necesidad de abrir la aplicación móvil. | 5 |
| 26 | US02 | Vinculación de dispositivo IoT con la cuenta | Como usuario, quiero vincular mi dispositivo físico con mi cuenta en la aplicación móvil para visualizar los datos capturados de forma privada y exclusiva. | 5 |
| 27 | US05 | Sistema de Alarma por Extremos (Buzzer) | Como usuario, quiero que el dispositivo emita una alerta sonora (Buzzer), para reaccionar a tiempo si la temperatura sale del rango o la humedad supera el límite. | 5 |
| 28 | US08 | Monitoreo de Humedad Ambiental | Como usuario, quiero ver el porcentaje de humedad relativa del ambiente capturado por el sensor, para saber si el entorno es demasiado seco o húmedo. | 3 |
| 29 | US31 | Telemetría de Temperatura Ambiental | Como usuario, quiero visualizar la temperatura ambiental de mi planta para evitar que se queme o se congele. | 3 |
| 30 | US32 | Control Manual de Riego | Como usuario, quiero activar la bomba de agua desde mi celular para regar mi planta a distancia. | 5 |
| 31 | US33 | Control Manual y Automático de Luz UV | Como usuario, quiero gestionar el foco UV en modos ON, OFF o AUTO, para asegurar que mi planta reciba luz cuando el sensor LDR detecte niveles bajos. | 3 |
| 32 | US03 | Metricas de Sensor de Gas (Calidad de aire) | Como usuario, quiero poder ver las metricas del sensor de gas del dispositivo IoT, para estar informado de la calidad del aire y cuidar mejor mi planta. | 5 |
| 33 | US30 | Vinculación con datos climáticos locales | Como usuario, quiero que el sistema tenga en cuenta el clima local al recomendar cuidados, para evitar regar cuando ya ha llovido. | 5 |
| 34 | US10 | Integración de IA mediante el backend | Como Developer, quiero consumir las capacidades de IA mediante la API del servidor, para centralizar credenciales, autorización y tratamiento de errores. | 8 |
| 35 | US35 | Consulta a Agente Autónomo Botánico | Como usuario, quiero interactuar con el Agente Inteligente, para recibir diagnósticos personalizados y delegar acciones sobre mis plantas. | 5 |
| 36 | US36 | Monitoreo de Luminosidad (Sensor LDR) | Como usuario, quiero visualizar el porcentaje de luz que recibe mi planta en tiempo real, para garantizar que mantenga su color y salud óptima. | 8 |
| 37 | US37 | Monitoreo climático local desde mobile | Como usuario mobile, quiero ver la temperatura y humedad de mi zona geográfica detectada por el teléfono, para cuidar mejor mis plantas. | 5 |
| 38 | US38 | Configurar nivel de humedad en registro de planta | Como usuario, quiero seleccionar nivel de humedad al registrar una planta, para que el sistema calcule automáticamente la frecuencia de riego. | 3 |
| 39 | US39 | Configurar umbrales de alerta IoT al registrar planta | Como usuario, quiero definir umbrales de temperatura, humedad y luz mínima al registrar mi planta, para recibir alertas personalizadas según las necesidades de mi especie. | 5 |
| 40 | US40 | Vincular dispositivo IoT desde perfil de planta | Como usuario, quiero acceder a la vista de vinculación IoT desde el detalle de mi planta, para conectar el hardware a la planta registrada. | 3 |
| 41 | US41 | Marcar tarea como completada | Como usuario, quiero marcar una tarea como completada, para llevar un registro de las actividades realizadas. | 2 |
| 42 | US42 | Eliminar tarea programada | Como usuario, quiero borrar una tarea programada, para eliminar las que ya no necesito. | 2 |
| 43 | US43 | Visualizar datos de cuenta en perfil mobile | Como usuario mobile, quiero ver mi nombre, correo y plan de suscripción en el perfil, para conocer el estado de mi cuenta. | 2 |
| 44 | US44 | Cambiar plan de suscripción desde mobile | Como usuario, quiero alternar entre Basic, Premium y Pro desde el perfil, para ajustar mi plan según mis necesidades. | 3 |
| 45 | US45 | Gestionar notificaciones locales en móvil | Como usuario, quiero activar o desactivar los avisos locales de cuidados, para controlar los recordatorios del teléfono. | 2 |
| 46 | US46 | Cerrar sesión desde mobile | Como usuario, quiero un botón para cerrar sesión desde el perfil, para salir de mi cuenta de forma segura. | 1 |
| 47 | US47 | Análisis orientativo de fotografías | Como usuario, quiero analizar una fotografía de mi planta mediante IA, para consultar observaciones y orientación de cuidado. | 5 |
| 48 | US48 | Acciones supervisadas desde el asistente | Como usuario, quiero revisar y confirmar propuestas de acciones de cuidado desde el asistente, para conservar el control sobre mis dispositivos. | 8 |
| 49 | US49 | Emisión de medallas GreenBadge en Sepolia | Como usuario constante, quiero reclamar una medalla para mi billetera verificada cuando mi reto sea elegible, para conservar un reconocimiento digital de cuidado. | 8 |
| 50 | US50 | Consulta de billetera y medallas | Como usuario, quiero consultar mi billetera vinculada y el estado de mis retos y medallas, para seguir mis logros. | 3 |

**Nota.** Elaboración propia.









**Trazabilidad del backlog al cierre.** Las estimaciones anteriores pertenecen al backlog del informe y no miden trabajo terminado. Las historias US10, US45 y US47–US50 se ajustan al contrato final: IA en servidor, avisos locales, análisis orientativo, acciones supervisadas y medallas reclamables. No se convierten en resultados las ideas de tienda móvil, cobro, asignación automática por especie o hardware que no estén acreditadas.




**Tabla N°18**
*Product Backlog*

| Grupo de historias | Evidencia en productos | Delimitación de cumplimiento |
|---|---|---|
| Landing: US01, US04, US18, US20–US24 | Sitio HTML, selector de idioma, funciones, reseñas, equipo, formularios y enlace web | No hay descarga de tienda ni alta persistida en lista de correos; comparar planes y FAQ debe contrastarse con las secciones efectivas de esta versión |
| Cuenta: US13–US15, US19, US25, US43, US44, US46 | IAM, Profiles, perfil web y móvil | Los valores de plan no acreditan facturación ni pago; el cierre de sesión pertenece al cliente |
| Jardín: US06, US11, US12, US16, US29, US38–US40 | Plant, parámetros configurables, clientes y asociación IoT | No se atribuye asignación automática de todos los umbrales o frecuencias por especie sin regla implementada |
| Cuidados: US07, US09, US26–US28, US41, US42, US45 | Task, servicios de tareas, calendario y avisos locales | Recordatorios externos n8n son propuesta; no existe servicio push remoto acreditado |
| IoT: US02, US03, US05, US08, US31–US34, US36 | Nodos, lecturas, estados, comandos y simulador | Firmware, botones y LCD se conservan como diseño antecedente; no se valida instalación física en los cuatro proyectos |
| Clima: US30, US37 | Consulta por ciudad e interfaz de clima | No se concluye que lluvia modifique automáticamente tareas o que exista geolocalización efectiva en todos los entornos |
| IA: US10, US35, US47, US48 | intelligence y clientes web/Flutter | Respuestas reales dependen del proveedor; confirmación y ejecución son estados distintos |
| Recompensas: US49, US50 | rewards, GreenBadge, firma web y consulta móvil | Sepolia es testnet; las pruebas locales no acreditan treinta días ni una emisión pública |
| Tema visual: US17 | Store de tema web y AppTheme Flutter | Se acredita código y pruebas concretas, no una auditoría visual de todos los componentes |

**Nota.** Elaboración propia.









<br>




**Figura N°10**
*Product Backlog*

<img src="Images/cap3/Product_Backlog.png" alt = "impact-mapping" width="100%">

**Nota.** Imagen incorporada como evidencia visual del proyecto.








<p align="center">
  Product Backlog - Elaboración propia
</p>

<div style="page-break-before: always;"></div>


# Capítulo IV: Strategic-Level Software Design

## 4.1. Strategic-Level Attribute-Driven Design

### 4.1.1. Design Purpose

El propósito del Attribute-Driven Design (ADD) es traducir los requisitos funcionales, los atributos de calidad y las restricciones del sistema en decisiones arquitectónicas verificables. En NaturaTech, este proceso orienta el diseño hacia una solución modular, segura, observable y capaz de integrar dispositivos IoT con los servicios de gestión y orientación para el cuidado de plantas.

En PlantSync, este propósito se materializa en un backend REST desarrollado con Java y Spring Boot, una aplicación web con Vue y TypeScript, una aplicación móvil con Flutter y una landing page con HTML, CSS y JavaScript. Los clientes comparten las reglas de negocio del servidor: la identidad del propietario, la autorización sobre plantas y dispositivos y la validación de acciones se resuelven en la API. El backend se despliega como una aplicación modular; la separación de responsabilidades por dominio no implica que cada contexto sea un microservicio independiente.

**Papel de las tecnologías emergentes en la solución implementada**

Las tecnologías se incorporan a procesos concretos del cuidado de plantas. Su aporte se explica a continuación junto con el alcance que puede sustentarse en los repositorios revisados al 29/11/2026.




**Tabla N°19**
*Design Purpose*

| Tecnología / capacidad | Aplicación en PlantSync | Aporte al problema y decisión de diseño | Evidencia y alcance |
|---|---|---|---|
| Inteligencia artificial generativa y análisis de imágenes | El módulo `intelligence` recibe fotografías para análisis asíncrono y gestiona conversaciones contextualizadas por planta. La web y Flutter permiten enviar imágenes, consultar estados e historial e interactuar con el asistente. | Convierte una fotografía o consulta en orientación de cuidado. Separar la integración del proveedor permite validar formatos, limitar solicitudes y comunicar resultados inconclusos o errores sin bloquear la gestión del jardín. | `AnalysisController`, `AnalysisService`, `AgentService` y `WorkspaceApi` móvil. Existe integración con Gemini en código; su disponibilidad y calidad de respuesta deben comprobarse con el proveedor real. Una recomendación no acredita un diagnóstico botánico exacto. |
| Internet de las cosas (IoT) | La API administra nodos vinculados a plantas, lecturas y comandos. El repositorio backend contiene un simulador Python con diario SQLite para el seguimiento de comandos. | Relaciona el cuidado con datos del entorno y permite seguir una acción desde su solicitud hasta su recibo. Las validaciones de propiedad, vigencia y límites permanecen en el servidor. | Módulo `iot`, controladores Edge y `simulator/`. El simulador permite representar un dispositivo; no acredita una instalación física ni mediciones reales del ambiente. Registrar un nodo no inicia el envío de lecturas. |
| Agente de IA con acciones supervisadas | El asistente puede producir propuestas que el usuario confirma o cancela antes de tramitar un comando de actuador. | Reduce la distancia entre la consulta y una acción de cuidado, conservando el control del usuario. Una propuesta del modelo no sustituye las validaciones de telemetría reciente, dispositivo y duración. | `AgentService`, endpoints de propuestas y pantallas del asistente. La confirmación, el envío y la ejecución son estados diferentes; la interfaz no debe equipararlos. |
| Web3 y contratos inteligentes | El módulo `rewards` vincula billeteras mediante desafíos de firma, gestiona retos y se integra con el contrato Solidity `GreenBadge` en Ethereum Sepolia. La web incorpora conexión con Rabby; Flutter consulta el estado y abre la web para verificar la billetera. | Representa un logro de cuidado mediante una medalla verificable. Las reglas de elegibilidad se evalúan en el backend; blockchain registra la emisión, no certifica por sí misma el estado biológico de la planta. | `WalletService`, `RewardService`, contrato y prueba EVM local. Sepolia es una red de pruebas. El código y la prueba local no demuestran una emisión pública ni treinta días de cuidado cumplidos. |
| Servicios cloud como soporte de integración | Los proyectos contienen configuración para Netlify, Render y MySQL en Aiven. | Permiten que web y móvil consuman una API común y separan la distribución de los clientes de la persistencia y los proveedores. | Archivos de configuración y URLs de referencia. Cloud es el soporte de ejecución de las capacidades emergentes; una URL configurada no prueba la publicación del último commit. |

**Nota.** Elaboración propia.








El valor arquitectónico de esta combinación está en conectar información, orientación y seguimiento de cuidados con responsabilidades explícitas. La landing comunica la propuesta; los clientes presentan los recorridos; el backend autoriza y conserva el estado; los adaptadores conectan proveedores y dispositivos. No se atribuyen al producto ahorros de agua, mejoras de supervivencia o cambios de hábitos que no hayan sido medidos.

**Apartado obligatorio: uso propuesto de n8n y justificación**

Se propone utilizar **n8n para orquestar recordatorios de tareas de cuidado pendientes**. Este apartado describe cómo se incorporaría al proyecto; **n8n no está implementado ni desplegado en los repositorios revisados**. La propuesta satisface el requerimiento docente de identificar y justificar un proceso sin exigir su implementación.

El proceso parte de una capacidad existente: PlantSync registra tareas asociadas a plantas y ofrece `GET /api/v1/tasks/pending?plantId={id}`. Este endpoint comprueba el acceso a la planta. n8n actuaría como consumidor de la API y coordinador de la comunicación; las tareas y su cumplimiento continuarían bajo la responsabilidad del backend. Su finalidad sería acercar al usuario los cuidados que requieren atención sin exigirle abrir continuamente la aplicación.




**Tabla N°20**
*Design Purpose*

| Paso propuesto | Nodo / responsabilidad | Aplicación al proceso |
|---|---|---|
| 1. Iniciar la revisión | `Schedule Trigger` | Ejecutar una revisión diaria con zona horaria `America/Lima`; la hora se definiría según la preferencia del usuario. |
| 2. Obtener tareas autorizadas | `HTTP Request` | Consultar la API con credenciales de integración y obtener únicamente tareas y destinatarios autorizados para recordatorios. |
| 3. Seleccionar cuidados | Condición y transformación de datos | Seleccionar tareas pendientes correspondientes al período y agruparlas por destinatario; si no hay tareas, finalizar sin enviar mensajes. |
| 4. Evitar duplicados | Registro persistente de notificaciones, por incorporar | Comprobar una clave compuesta por tarea, destinatario y fecha del recordatorio antes de solicitar el envío. |
| 5. Notificar | Conector de correo configurado para el proyecto | Enviar un resumen de cuidados y un enlace a PlantSync únicamente a usuarios que hayan aceptado ese canal. El recordatorio no marcaría la tarea como completada. |
| 6. Conservar trazabilidad | Registro de estado de entrega, por incorporar | Guardar identificador del envío, tarea y resultado para revisar fallos y resolver reintentos sin repetir comunicaciones ya confirmadas. |
| 7. Tratar errores | Flujo de error con `Error Trigger` | Registrar fallos de ejecución y avisar al responsable operativo mediante el canal que se configure. |

**Nota.** Elaboración propia.








```mermaid
flowchart LR
  A[Horario diario propuesto] --> B[n8n consulta API autorizada]
  B --> C{Tareas para recordar}
  C -->|No| D[Finalizar]
  C -->|Si| E[Comprobar duplicados y consentimiento]
  E --> F[Enviar resumen de cuidados]
  F --> G[Registrar resultado]
  B -. fallo .-> H[Flujo de error]
  F -. fallo .-> H
```

**Adaptaciones necesarias.** La API actual no expone un contrato específico de recordatorios para una cuenta de servicio con acceso delimitado a varios destinatarios. Antes de implementar el flujo se requeriría definir ese contrato y su autorización, incorporar preferencias y consentimiento del canal, configurar el proveedor de correo y persistir el control de envíos. No se reutilizarían credenciales de un administrador para recorrer plantas ajenas ni se daría a n8n acceso directo a MySQL. Los formularios de la landing actualmente validan el correo y muestran acceso a la web; no existe allí una suscripción persistida que pueda utilizarse como lista de destinatarios.

**Justificación arquitectónica.** n8n permitiría visualizar la secuencia de consulta, selección y comunicación, y modificar horario o canal sin trasladar esas decisiones a las pantallas web y móvil. Las reglas de cuidado, autorización y cumplimiento permanecerían en Spring Boot para evitar duplicarlas. La automatización sería complementaria al servicio de notificaciones locales existente en Flutter: un recordatorio externo requeriría su propio consentimiento y control de duplicados. n8n no intervendría en el ciclo de control de actuadores, la confirmación de propuestas de IA ni la emisión de medallas.

**Criterios de validación de la propuesta.** Si se implementa, una tarea elegible debería producir un único recordatorio por período; una tarea completada debería quedar excluida; un usuario sin consentimiento no debería recibir mensajes; un fallo de red debería conservar un estado revisable; y una credencial sin autorización debería recibir rechazo de la API. Son criterios para una implementación futura, no pruebas ejecutadas. La programación, las consultas REST y los flujos de error se sustentan en la documentación oficial de [Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/), [HTTP Request](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/) y [manejo de errores de n8n](https://docs.n8n.io/flow-logic/error-handling/).

### 4.1.2. Attribute-Driven Design Inputs

Los insumos reúnen funcionalidades relevantes, atributos de calidad y restricciones derivadas del producto y de la implementación disponible. Las métricas siguientes se expresan como criterios verificables del diseño; solo se consideran resultados cuando una prueba registrada los respalda.

#### 4.1.2.1. Primary Functionality (Primary User Stories)




**Tabla N°21**
*Primary Functionality (Primary User Stories)*

| User Story ID | Título | Descripción / impacto arquitectónico | Criterios relevantes | Agrupación funcional |
|---|---|---|---|---|
| US14 / US13 | Registro e inicio de sesión | Establecen identidad común para web y móvil | Dada una cuenta válida, cuando se autentica, entonces accede a sus recursos; una solicitud sin sesión no accede a recursos privados | Identidad |
| US06 / US29 | Registro y perfil de planta | Definen la propiedad y el recurso central de cuidados | Dada una planta propia, cuando se consulta, entonces la API entrega su información; un tercero no obtiene acceso | Jardín |
| US28 / US27 / US07 | Tareas e historial | Relacionan planificación y cumplimiento con la planta | Dada una tarea pendiente, cuando se completa, entonces se registra su finalización y se conserva el historial | Cuidados |
| US02 / US31 / US08 | Dispositivo y lecturas | Introducen identidad del nodo y telemetría | Dado un nodo vinculado, cuando se reciben lecturas autorizadas, entonces pueden consultarse para esa planta | Monitoreo |
| US11 / US10 | Fotografías e integración de IA | Requieren proveedor externo y procesamiento con estados | Dada una imagen válida, cuando se acepta, entonces se crea un trabajo consultable; un fallo del proveedor se comunica sin exponer sus credenciales | Orientación |
| US32 / US33 | Riego y luz | Requieren validaciones y seguimiento de acciones | Dada una propuesta vigente, cuando el propietario confirma, entonces el servidor valida las condiciones antes de crear el comando | Acciones supervisadas |
| US04 | Acceso desde landing | Conecta presentación pública con productos digitales | Dado el acceso habilitado, cuando el visitante sigue el enlace, entonces llega a PlantSync web | Descubrimiento |

**Nota.** Elaboración propia.








La selección reutiliza identificadores del capítulo III. La asignación automática de umbrales por especie incluida en US06 no se deduce del alta de una planta: el código actual conserva umbrales configurables. Las historias US49 y US50 corresponden a recompensas y su alcance se detalla en 5.8.

#### 4.1.2.2. Quality Attribute Scenarios




**Tabla N°22**
*Quality Attribute Scenarios*

| ID / atributo | Fuente | Estímulo | Artefacto | Entorno | Respuesta | Medida de aceptación |
|---|---|---|---|---|---|---|
| QA01 Seguridad | Usuario autenticado | Solicita una planta ajena | ResourceAccess y API | Sesión válida con propietario distinto | Rechazar acceso sin entregar el recurso | Cero recursos ajenos expuestos en casos de autorización |
| QA02 Consistencia | Cliente web/móvil | Repite una solicitud de análisis | AnalysisService | Misma cuenta y clave | Recuperar trabajo existente o rechazar contenido incompatible | Un trabajo por par propietario/clave; conflicto si cambia la huella |
| QA03 Disponibilidad funcional | Proveedor IA | Falla una consulta | GeminiClient y cliente | Proveedor sin respuesta o cuota | Comunicar error y conservar acceso al resto del jardín | Cero comandos originados por el fallo; estado de análisis consultable |
| QA04 Seguridad operativa | Usuario | Confirma una propuesta de riego | AgentService | Planta y nodo vinculados | Revisar vigencia, humedad y límites | Máximo tres confirmaciones por nodo/hora; rechazo si riego no es necesario |
| QA05 Procesamiento asíncrono | Usuario | Envía fotografía válida | AnalysisService / Worker | Worker habilitado | Encolar y procesar sin mantener la carga HTTP abierta | Trabajo identificable; polling del worker de 5000 ms por defecto, sin prometer latencia del proveedor |
| QA06 Modificabilidad | Equipo | Ajusta modelo Gemini | Configuración / GeminiClient | Cambio de proveedor configurado | Encapsular parámetros fuera de las vistas | Sin claves de proveedor en los clientes; configuración del modelo en backend |
| QA07 Trazabilidad | Nodo/simulador | Reporta recibo de comando | AgentDeviceController | Comando vigente | Actualizar su estado y permitir consulta | Identificador correlacionable; no equiparar entrega con ejecución |

**Nota.** Elaboración propia.








#### 4.1.2.3. Constraints




**Tabla N°23**
*Constraints*

| Technical Story ID | Restricción | Descripción | Criterio de aceptación | Ámbito |
|---|---|---|---|---|
| C01 | API común | Web y Flutter consumen REST/JSON del mismo backend | La autorización y propiedad se validan en servidor | Todos los productos |
| C02 | Stack implementado | Java 21/Spring Boot, Vue/TypeScript, Flutter/Dart y landing estática | El informe utiliza las tecnologías declaradas en sus manifiestos | Construcción |
| C03 | Persistencia relacional | MySQL y migraciones Flyway; H2 en pruebas/local según perfil | Esquema y migraciones distinguen entorno local de MySQL | Datos |
| C04 | Secretos en servidor | Claves IA, base de datos y cuenta emisora no se incorporan a clientes | Configuración por entorno; el informe no publica valores secretos | Integraciones |
| C05 | Simulación explícita | El backend incluye simulador HTTP de IoT | Las lecturas simuladas se identifican como tales | Monitoreo |
| C06 | Alcance Web3 | Medallas en Sepolia y firma Rabby desde web | No describir tokens de valor económico ni firma nativa Flutter inexistente | Recompensas |
| C07 | n8n documental | El docente exige identificar un uso, sin implementarlo | Justificación obligatoria en 4.1.1 con proceso, integración y límites | Informe |

**Nota.** Elaboración propia.








Los identificadores QA y C organizan este análisis documental; no se presentan como tickets históricos del equipo.

### 4.1.3. Architectural Drivers Backlog

La prioridad se deriva del impacto sobre datos, acciones y continuidad de uso. No se afirma una sesión de Quality Attribute Workshop que no tenga acta disponible.




**Tabla N°24**
*Architectural Drivers Backlog*

| Driver ID | Driver | Descripción | Importancia para stakeholders | Complejidad técnica |
|---|---|---|---|---|
| AD01 | QA01 + C01 | Identidad y propiedad comunes | High | High |
| AD02 | QA04 + QA07 | Confirmación y seguimiento seguro de comandos | High | High |
| AD03 | US06/US28 y C03 | Jardín y cuidados persistentes | High | Medium |
| AD04 | QA02/QA05 | Trabajos de fotografía con idempotencia | High | High |
| AD05 | QA03/QA06 y C04 | Aislamiento de proveedores y errores | High | Medium |
| AD06 | C05 | Fuente IoT representada por simulador | Medium | Medium |
| AD07 | C06 | Vinculación de billetera y medallas verificables | Medium | High |
| AD08 | C07 | Automatización de recordatorios justificada con n8n | High | Low para documentación; implementación fuera del alcance |

**Nota.** Elaboración propia.








### 4.1.4. Architectural Design Decisions

La implementación se apoya en un monolito modular y clientes separados. La evaluación siguiente explica las decisiones observables frente a alternativas; no convierte las alternativas en implementaciones del proyecto.




**Tabla N°25**
*Architectural Design Decisions*

| Driver | Alternativa evaluada | Ventaja | Costo / limitación | Decisión observada |
|---|---|---|---|---|
| AD01/AD03 | Monolito modular | Centraliza autorización y transacciones; mantiene paquetes por dominio | Comparte despliegue y base de datos | Adoptado en Spring Boot |
| AD01/AD03 | Microservicios por contexto | Despliegue independiente | Requiere coordinación distribuida y operación adicional | No implementado |
| AD04 | Análisis síncrono | Flujo HTTP simple | La carga queda ligada a la latencia externa | No es el contrato de análisis adoptado |
| AD04 | Trabajo persistido y worker | Estado consultable e idempotencia | Requiere procesamiento y recuperación de trabajos | Adoptado con PlantAnalysis y AnalysisWorker |
| AD02 | Acción directa del modelo | Menos pasos | Omite confirmación y reglas deterministas | Descartada por el flujo implementado |
| AD02 | Propuesta y confirmación | Separa orientación, consentimiento y ejecución | Más estados que seguir | Adoptada en AgentService |
| AD05 | Proveedor invocado desde cliente | Reduce intermediación | Expone credenciales y duplica validación | No utilizado para Gemini |
| AD05 | Adaptador en servidor | Centraliza cuotas, formato y manejo de errores | El backend coordina la integración | Adoptado con GeminiClient |
| AD07 | Registro exclusivamente local | Menor complejidad de operación | No produce medalla verificable en cadena | Se usa para progreso; emisión adicional en Sepolia |
| AD08 | Orquestación externa n8n | Permite coordinar consultas y notificaciones | Requiere contrato de servicio y control de envíos | Propuesta documentada, sin implementación |

**Nota.** Elaboración propia.








### 4.1.5. Quality Attribute Scenario Refinements

**Escenario refinado QA01 — acceso a datos propios.** El objetivo de negocio es conservar la privacidad del jardín. La fuente es una cuenta autenticada; el estímulo es una consulta sobre el identificador de otra cuenta; el artefacto es el endpoint protegido y ResourceAccess; el entorno es una API activa. La respuesta es rechazar la operación sin incluir datos ajenos. La medida es cero lecturas o escrituras no autorizadas en los casos probados. La principal cuestión de revisión es comprobar propiedad además de rol en cada ruta.

**Escenario refinado QA02 — reenvío de fotografía.** El cliente puede repetir una solicitud después de un problema de conexión. AnalysisService combina propietario, clave y huella de la imagen saneada y planta. La respuesta es devolver el trabajo existente si coincide el contenido o rechazar el conflicto. La medida es una fila por propietario/clave, apoyada por una restricción única. El caso pendiente de evaluación operativa es la recuperación de un cliente que pierde el identificador de su trabajo; no se presupone que el timeout implique ausencia de escritura.

**Escenario refinado QA04 — confirmación de riego.** La fuente es el propietario; el estímulo es confirmar una propuesta vigente; los artefactos son AgentService, la planta y el nodo bloqueados durante validación. Se revisa que la humedad requiera riego, no exista un comando activo y no se superen tres confirmaciones en una hora. El comando recibe vencimiento de 60 segundos. Las medidas verificables son rechazo de propuestas incompatibles y ausencia de comandos duplicados por reconfirmación. La ejecución física requiere el recibo correspondiente y no se deduce de la confirmación.

**Escenario refinado QA03 — indisponibilidad de IA.** La fuente es el proveedor externo; el estímulo es una respuesta fallida o ausencia de configuración; los artefactos son GeminiClient, análisis y conversación. La respuesta es un código de error seguro y un estado comprensible para el cliente. La medida es que el fallo no cree acciones de actuadores ni exponga credenciales; los flujos de jardín y tareas mantienen su independencia funcional. No se fija un porcentaje de disponibilidad sin mediciones de operación.

## 4.2. Strategic-Level Domain-Driven Design

### 4.2.1. EventStorming
El EventStorming documentado modela el cuidado de plantas en PlantSync: registro, programación de cuidados, recepción de lecturas y consulta de orientación. Las capturas siguientes conservan los pasos del modelado aportado por el equipo. Se describen sus artefactos y resultados sin atribuir una duración de sesión ni participantes que no estén respaldados por un acta.

A lo largo de la sesión, utilizamos una herramienta colaborativa para estructurar y visualizar los elementos, lo que nos permitió conversar, llegar a un acuerdo y definir los primeros contextos delimitados del sistema. El resultado es un mapa preliminar del ámbito que servirá como fundamento para el análisis y diseño más detallado en las etapas siguientes.

__Paleta de colores aplicados a los post-its utilizados:__

+ 🟧 Naranja: Domain Event (Evento que ya ocurrió, siempre en pasado. Ej: Luz Registrada).
+ 🟦 Azul: Command (Acción o intención. Ej: Registrar Luz).
+ 🟨 Amarillo Claro (pequeño): Actor (El usuario).
+ 🟪 Rosado: External System (Sensores, Actuadores, APIs externas).
+ 🟩 Verde: Read Model (Lo que el usuario ve: Dashboards, Notificaciones).
+ 🟨 Amarillo Oscuro (grande): Aggregate / System (El componente de software que procesa la lógica).
+ 🟪 Lila: Policy (Regla de negocio: "Si pasa X, entonces haz Y").

__Primer paso:__


**Figura N°11**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso1.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 1 - Elaboración propia
</p>

__Segundo paso:__


**Figura N°12**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso2.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 2 - Elaboración propia
</p>

__Tercer paso:__


**Figura N°13**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso3.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 3 - Elaboración propia
</p>

__Cuarto paso:__


**Figura N°14**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso4_1.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 4.1 - Elaboración propia
</p>


**Figura N°15**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso4_2.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 4.2 - Elaboración propia
</p>

__Quinto paso:__


**Figura N°16**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso5_1.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 5.1 - Elaboración propia
</p>


**Figura N°17**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso5_2.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 5.2 - Elaboración propia
</p>


**Figura N°18**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso5_3.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 5.3 - Elaboración propia
</p><p align="center">



**Figura N°19**
*EventStorming*

  <img src="Images/cap4/Miro/EventStorming-Paso5_4.jpeg">

**Nota.** Imagen incorporada como evidencia visual del proyecto.







</p>
<p align="center">
  Event Storming 5.4 - Elaboración propia
</p><p align="center">



**Figura N°20**
*EventStorming*

  <img src="Images/cap4/Miro/EventStorming-Paso5_5.jpeg">

**Nota.** Imagen incorporada como evidencia visual del proyecto.







</p>
<p align="center">
  Event Storming 5.5 - Elaboración propia
</p>

__Sexto paso:__


**Figura N°21**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso6_1.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 6.1 - Elaboración propia
</p>


**Figura N°22**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso6_2.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 6.2 - Elaboración propia
</p>


**Figura N°23**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso6_3.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 6.3 - Elaboración propia
</p>


**Figura N°24**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso6_4.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 6.4 - Elaboración propia
</p>


**Figura N°25**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso6_5.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 6.5 - Elaboración propia
</p>

__Séptimo paso:__


**Figura N°26**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso7_1.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 7.1 - Elaboración propia
</p>


**Figura N°27**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso7_2.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 7.2 - Elaboración propia
</p>


**Figura N°28**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso7_3.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 7.3 - Elaboración propia
</p>


**Figura N°29**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso7_4.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 7.4 - Elaboración propia
</p>


**Figura N°30**
*EventStorming*

<p align="center">

  <img src="Images/cap4/Miro/EventStorming-Paso7_5.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Event Storming 7.5 - Elaboración propia
</p>

### 4.2.2. Candidate Context Discovery

Después de completar la sesión de tormenta de eventos, se realizó un análisis detallado de los eventos detectados con la herramienta Miro para identificar los contextos candidatos más relevantes para el dominio. Este trabajo implicó reconocer patrones y relaciones entre eventos y crear flujos a partir de ellos. Como resultado, se organizaron una serie de eventos que correspondían a un mismo proceso dentro de la aplicación.

__IoT Management context:__


**Figura N°31**
*Candidate Context Discovery*

<p align="center">

  <img src="Images/cap4/Miro/Candidate_IoT Management.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  IoT Management - Elaboración propia
</p>

__Profiles context:__


**Figura N°32**
*Candidate Context Discovery*

<p align="center">

  <img src="Images/cap4/Miro/Candidate_Profiles.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  Profiles - Elaboración propia
</p>

__PlantGuidance context:__


**Figura N°33**
*Candidate Context Discovery*

<p align="center">

  <img src="Images/cap4/Miro/Candidate_PlantGuidance.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  PlantGuidance - Elaboración propia
</p>

__PlantProfiles context:__


**Figura N°34**
*Candidate Context Discovery*

<p align="center">

  <img src="Images/cap4/Miro/Candidate_PlantProfiles.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  PlantProfiles - Elaboración propia
</p>

__IAM context:__


**Figura N°35**
*Candidate Context Discovery*

<p align="center">

  <img src="Images/cap4/Miro/Candidate_IAM.jpeg">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





<p align="center">
  IAM - Elaboración propia
</p>

Después de identificar los flujos de eventos dentro de la aplicación, se determinaron los pivotal points (eventos que cambian el curso del sistema), los cuales representan momentos clave en la interacción del usuario con la plataforma y el comportamiento del sistema IoT:

+ El registro y autenticación de un usuario en la plataforma
+ La creación y gestión de una planta por parte del usuario
+ La recepción de datos de sensores (temperatura y humedad) desde dispositivos IoT
+ La detección de condiciones críticas en el entorno de la planta
+ La activación o desactivación automática de actuadores
+ El envío de consultas del usuario al sistema de inteligencia artificial
+ La generación de respuestas, diagnósticos y recomendaciones de cuidado

Al identificar estos pivotal points, se puede observar cómo los eventos se agrupan naturalmente en distintos contextos del dominio, permitiendo definir los siguientes bounded contexts:

+ __IAM:__ Encargado de la gestión de identidad y acceso, incluyendo el registro, autenticación y control de sesiones de los usuarios.
+ __Profiles:__ Responsable de la administración de la información personal del usuario, como datos personales, suscripción y configuración del perfil.
+ __PlantProfiles:__ Gestiona el ciclo de vida de las plantas registradas por el usuario, incluyendo su creación, actualización, asociación, eliminación y almacenamiento de información relevante como fotos y características.
+ __IoT Management:__ Maneja la interacción con los dispositivos IoT, incluyendo la conexión, recepción de datos de sensores, detección de condiciones críticas y ejecución de acciones sobre actuadores.
+ __PlantGuidance:__ Encargado de procesar las consultas del usuario mediante inteligencia artificial, generando respuestas, diagnósticos y recomendaciones para el cuidado de las plantas.

Finalmente, utilizando la herramienta Miro, se realizó la división de estos bounded contexts, representando de manera visual los flujos de eventos dentro de cada uno y facilitando la comprensión de las responsabilidades y límites de cada contexto dentro del sistema.

### 4.2.3. Domain Message Flows Modeling

En esta sección se desarrollan los Domain Message Flow Models para representar cómo fluyen los mensajes entre usuarios, sistemas externos y bounded contexts en los escenarios principales del sistema. Estos diagramas permiten visualizar la secuencia de commands, events y queries que ocurren durante cada proceso, facilitando la comprensión de las interacciones del dominio y validando que las responsabilidades de cada contexto estén correctamente definidas.

<h4>Scenario: User Registration</h4>


**Figura N°36**
*user registration scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario1.png" alt="user registration scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: User Login</h4>


**Figura N°37**
*user login scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario2.png" alt="user login scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Registering a New Plant</h4>


**Figura N°38**
*registering a new plant scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario3.png" alt="registering a new plant scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Linking an IoT Device to a Plant</h4>


**Figura N°39**
*linking an iot device to a plant scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario4.png" alt="linking an iot device to a plant scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Receiving Temperature and Humidity Sensor Data</h4>


**Figura N°40**
*receiving temperature and humidity sensor data scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario5.png" alt="receiving temperature and humidity sensor data scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Generating Plant Alerts From Sensor Data</h4>


**Figura N°41**
*generating plant alerts from sensor data scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario6.png" alt="generating plant alerts from sensor data scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Activating an IoT Actuator Automatically</h4>


**Figura N°42**
*activating an iot actuator automatically scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario7.png" alt="activating an iot actuator automatically scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Viewing Plant Health Status</h4>


**Figura N°43**
*viewing plant health status scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario8.png" alt="viewing plant health status scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Scheduling a Plant Care Task</h4>


**Figura N°44**
*scheduling a plant care task scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario9.png" alt="scheduling a plant care task scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Getting Plant Care Guidance From RootBot (bot temporal name)</h4>


**Figura N°45**
*getting plant care guidance from rootbot scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario10.png" alt="getting plant care guidance from rootbot scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Viewing Plant Care History</h4>


**Figura N°46**
*viewing plant care history scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario11.png" alt="viewing plant care history scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Scenario: Viewing Sensor History and Insights</h4>


**Figura N°47**
*viewing sensor history and insights scenario*

<p align="center">

  <img src="Images/cap4/message_modeling/Scenario12.png" alt="viewing sensor history and insights scenario" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






### 4.2.4. Bounded Context Canvases

En esta sección se desarrollan los Bounded Context Canvases correspondientes a los contextos identificados en la arquitectura del dominio. Cada canvas permite describir el propósito, responsabilidades, comunicaciones, lenguaje ubicuo, decisiones de negocio, supuestos, métricas y preguntas abiertas de un bounded context específico. De esta manera, se documenta con mayor detalle el rol que cumple cada contexto dentro del sistema y se facilita la validación de su diseño.

<h4>IOT Management</h4>


**Figura N°48**
*iot management canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva1.png" alt="iot management canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Plant Profile</h4>


**Figura N°49**
*plant profile canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva2.png" alt="plant profile canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Care Scheduling</h4>


**Figura N°50**
*care scheduling canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva3.png" alt="care scheduling canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Analytics</h4>


**Figura N°51**
*analytics canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva4.png" alt="analytics canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>Plant Guidance</h4>


**Figura N°52**
*plant guidance canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva5.png" alt="plant guidance canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4>IAM</h4>


**Figura N°53**
*iam canvas*

<p align="center">

  <img src="Images/cap4/canvas-context/bounded-context-canva6.png" alt="iam canvas" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






**Síntesis de canvases alineada con la implementación final**




**Tabla N°26**
*IAM*

| Contexto | Capacidades y modelo propios | Entradas / salidas | Dependencias y límite |
|---|---|---|---|
| IAM | Cuenta, credenciales y roles; User y Role | Registro, autenticación, consulta de sesión | No administra la firma de billetera; esa capacidad está en rewards |
| Profiles | Nombre, imagen y plan; Profile | Alta y edición del perfil, búsqueda por usuario | Referencia a IAM por UserId; un plan no prueba pago |
| PlantProfiles | Planta y parámetros; Plant | Datos de planta, fechas y umbrales | Propiedad por perfil; no conserva telemetría |
| CareScheduling | Programación y cumplimiento; Task | Alta, finalización, pendientes e historial | Referencias a planta y perfil; no confirma ejecución física |
| IoT Management | Nodo, lectura y comando; IoTNode, SensorReading y ActuatorCommand | Vinculación, telemetría y sincronización HTTP | Fuente simulada disponible; no depende de MQTT en el flujo revisado |
| Inteligencia Botánica | Trabajo fotográfico; PlantAnalysis | Imagen saneada y estado/resultado | Comparte intelligence; GeminiClient integra proveedor |
| PlantGuidance | Conversation, ActionProposal y AiQuota | Mensaje, propuesta, confirmación y recibos | Comparte intelligence; consulta planta/nodo y valida reglas |
| EcoRewards | Reward, WalletBinding y WalletChallenge | Firma, inscripción, progreso y reclamación | Reglas del backend y SepoliaClient; no certifica salud botánica |

**Nota.** Elaboración propia.








### 4.2.5. Context Mapping

En esta sección se desarrolló un conjunto de context maps con el propósito de representar y analizar las relaciones existentes entre los bounded contexts que conforman el sistema. Con base en la información recopilada, se estudiaron diferentes alternativas de diseño, considerando los posibles cambios en la estructura del sistema al reorganizar, agrupar, dividir o mantener aisladas determinadas capabilities. Para este análisis se tomaron en cuenta distintos patrones de Domain-Driven Design, entre ellos Customer/Supplier, Conformist, Anti-corruption Layer y Shared Kernel. La evaluación de estas alternativas permitió determinar el enfoque más adecuado para organizar la arquitectura del dominio. A continuación, se detallan las opciones consideradas para Tavolo y se presenta la propuesta finalmente seleccionada.

<h4> Opción 1: </h4>

En esta alternativa se mantienen los seis bounded contexts separados, con relaciones claramente definidas entre ellos. Esta opción permite una mejor separación de responsabilidades, ya que cada contexto se concentra en una funcionalidad específica del sistema, facilitando su comprensión y evolución. Como desventaja, implica una mayor cantidad de dependencias e interacciones entre contextos, lo que incrementa la complejidad de integración y sincronización.



**Figura N°54**
*1st option context mapping*

<p align="center">

  <img src="Images/cap4/contex-mapping/context-mapping1.png" alt="1st option context mapping" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4> Opción 2: </h4>

En esta alternativa se agrupan los bounded contexts PlantProfile y Care Scheduling en un solo contexto denominado Plant Management, debido a que ambos trabajan directamente sobre la gestión de plantas y sus cuidados programados. Esta opción reduce la cantidad de relaciones entre contextos y simplifica la coordinación entre el perfil de la planta y sus tareas de mantenimiento. Sin embargo, como desventaja, el nuevo contexto concentra más responsabilidades, mezclando la administración de información de la planta con la planificación de tareas, lo que podría dificultar su evolución independiente si el sistema crece.



**Figura N°55**
*1st option context mapping*

<p align="center">

  <img src="Images/cap4/contex-mapping/context-mapping2.png" alt="1st option context mapping" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<h4> Opción 3: </h4>

En esta alternativa se agrupan los bounded contexts IoT Management y Analytics en un solo contexto denominado IoT Operations, debido a que ambos trabajan directamente con la captura, procesamiento e interpretación de datos provenientes de sensores. Esta opción simplifica la comunicación entre el hardware y el análisis de datos, reduciendo dependencias internas del flujo IoT. Sin embargo, como desventaja, mezcla la gestión técnica de dispositivos con la generación de insights y alertas, lo que podría dificultar la evolución independiente de ambas capacidades si el sistema crece.



**Figura N°56**
*1st option context mapping*

<p align="center">

  <img src="Images/cap4/contex-mapping/context-mapping3.png" alt="1st option context mapping" width="100%" />


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






La opción de separación funcional se conserva como base del diseño. En la implementación final, IAM, Profiles, PlantProfiles, CareScheduling e IoT se reconocen en paquetes propios; análisis y orientación se implementan conjuntamente en intelligence y las recompensas en rewards. Las capturas anteriores muestran alternativas del modelado estratégico, mientras que el siguiente mapa describe las dependencias observables en el backend actual. La separación es lógica dentro de una aplicación; no supone despliegues independientes.

```mermaid
flowchart LR
 IAM["IAM"] --> Profiles["Profiles"]
 Profiles --> Plants["PlantProfiles"]
 Plants --> Tasks["CareScheduling / tasks"]
 Plants --> IoT["IoT Management"]
 AI["Analisis y PlantGuidance / intelligence"] --> Plants
 AI --> IoT
 Rewards["EcoRewards / rewards"] --> Plants
 Rewards --> IoT
 AI --> Gemini["Gemini API"]
 Rewards --> Chain["Sepolia RPC"]
```

Las consultas entre módulos se resuelven mediante servicios, repositorios y comprobaciones de acceso en el mismo proceso. GeminiClient y SepoliaClient actúan como fronteras frente a servicios externos. No se declara una publicación distribuida de eventos ni una infraestructura de mensajería que no esté presente en estos proyectos.

## 4.3. Software Architecture

Las siguientes vistas describen los productos y dependencias identificados en los cuatro repositorios. Separan usuarios, sistema, contenedores ejecutables y destinos de despliegue. Representan estructura y configuración; el estado operativo se documenta en el capítulo VII.

### 4.3.1. Software Architecture System Landscape Diagram

La landing introduce el producto; web y móvil ofrecen acceso personal. Los administradores utilizan funciones reservadas de la web. Los servicios externos apoyan análisis, clima y emisión de medallas; el simulador representa una fuente de telemetría y recibos.

```mermaid
flowchart TB
 U["Cuidador principiante o experimentado"] --> L["Landing PlantSync"]
 U --> PS["Sistema PlantSync: web, movil y API"]
 A["Administrador"] --> PS
 L --> PS
 PS --> G["Gemini API"]
 PS --> W["Servicio meteorologico OpenWeather"]
 PS --> E["Ethereum Sepolia"]
 R["Rabby Wallet del usuario"] --> PS
 S["Simulador IoT Python"] <--> PS
```

### 4.3.2. Software Architecture Context Level Diagrams

PlantSync administra cuentas, plantas y cuidados. Las fronteras externas son explícitas: Gemini recibe solicitudes del servidor, OpenWeather responde consultas climáticas, Sepolia recibe solicitudes de la integración blockchain y Rabby firma desde el navegador. n8n pertenece al diseño de automatización propuesto y no al contexto implementado.

```mermaid
flowchart LR
 U["Usuario: organiza plantas y cuidados"] --> P["PlantSync"]
 ADM["Administrador: usuarios y analitica"] --> P
 P --> AI["Gemini: analisis y conversacion"]
 P --> WEATHER["OpenWeather: clima por ciudad"]
 P --> CHAIN["Sepolia: medallas"]
 WALLET["Rabby: autorizacion de firma"] <--> P
 SIM["Simulador: lecturas y recibos"] <--> P
```

### 4.3.3. Software Architecture Container Level Diagrams

El backend Spring Boot constituye un único contenedor de aplicación con módulos de negocio y adaptadores. MySQL conserva los datos; los clientes no consultan directamente la base. Flutter comparte la API y abre la web para la verificación de billetera. La landing es un producto estático y sus formularios no tienen persistencia de suscripción.

```mermaid
flowchart TB
 L["Landing: HTML, CSS, JavaScript"] --> WEB["Web SPA: Vue 3 y TypeScript"]
 WEB -->|REST JSON y JWT| API["Backend API: Java 21 y Spring Boot"]
 MOB["App movil: Flutter y Dart"] -->|REST JSON y JWT| API
 MOB -->|Abrir verificacion de billetera| WEB
 WEB <--> R["Rabby Wallet"]
 API --> DB[("MySQL / Flyway")]
 API --> G["Gemini API"]
 API --> W["OpenWeather"]
 API --> S["Sepolia RPC / GreenBadge"]
 SIM["Simulador IoT Python"] <--> API
 SIM --> J[("Diario SQLite local")]
```

### 4.3.4. Software Architecture Deployment Diagrams

La configuración del backend utiliza Render y MySQL en Aiven; el frontend contiene configuración Netlify. La landing declara una URL Netlify en su README. El móvil dispone de un APK Android de desarrollo. Estas referencias reemplazan la descripción anterior de Azure, que no corresponde a los archivos de despliegue revisados.

```mermaid
flowchart TB
 subgraph Cliente["Dispositivos cliente"]
  Browser["Navegador / Vue / Rabby"]
  Phone["Android / Flutter"]
 end
 subgraph Netlify["Netlify"]
  Landing["Landing estatica"]
  Static["Build web Vite"]
 end
 subgraph Render["Render"]
  API["Contenedor Java / Spring Boot"]
 end
 subgraph Aiven["Aiven"]
  DB[("MySQL")]
 end
 Browser --> Landing
 Browser --> Static
 Browser -->|HTTPS| API
 Phone -->|HTTPS| API
 API -->|Conexion MySQL configurada| DB
 API --> Providers["Gemini / OpenWeather / Sepolia RPC"]
 Sim["Proceso simulador Python"] <--> API
```

El capítulo VII identifica los archivos de configuración, resultados locales y límites de la evidencia publicada. La existencia de estos destinos no permite deducir qué commit está activo en cada servicio.

# Capítulo V: Tactical-Level Software Design

Este capítulo documenta las clases y persistencia presentes en el backend al 29/11/2026. Se conserva la descomposición funcional del diseño estratégico y se la relaciona con los paquetes reales. IAM, Profiles, PlantProfiles, IoT y CareScheduling tienen paquetes por capas. Inteligencia Botánica y PlantGuidance comparten el paquete `intelligence`; EcoRewards se implementa en `rewards`. En estos dos paquetes las responsabilidades están separadas por clases, sin subpaquetes físicos para cada capa. No se atribuyen al código agregados ni adaptadores inexistentes.

Los diagramas siguientes son vistas documentales del código y de las migraciones Flyway, expresadas en Mermaid. Las asociaciones entre contextos representan referencias por identificador y autorización de aplicación, salvo las claves foráneas expresamente declaradas en SQL. Los getters y setters generados con Lombok se omiten del dibujo para mantener legibilidad; los métodos de negocio explícitos y campos propios se incluyen. Los agregados auditables heredan identificador y fechas de auditoría.

## 5.1. Bounded Context: IAM

Paquete de implementación: `com.plantsync.platform.iam`.

### 5.1.1. Domain Layer

Gestiona el registro, la autenticación y los roles. La billetera se administra en el módulo rewards y no forma parte del agregado User.




**Tabla N°27**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `User` | Identidad con correo, contraseña protegida y roles. | `String email`; `String password`; `Set<Role> roles` | `addRole()`, `addRoles()`, `updateInformation()` |
| `Role` | Rol del catálogo de autorización. | `Long id`; `Roles name` | `getStringName()` |

**Nota.** Elaboración propia.








Tipos de valor y enumeraciones del paquete: `Roles`.

### 5.1.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°28**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `AuthenticationController` | BASE `/api/v1/authentication`; POST `/sign-in`; POST `/sign-up` |
| `MeController` | BASE `/api/v1/me`; GET sobre ruta base |
| `RolesController` | BASE `/api/v1/roles`; GET sobre ruta base |
| `UsersController` | BASE `/api/v1/users`; GET `/{userId}`; PUT `/{id}`; GET sobre ruta base |

**Nota.** Elaboración propia.








### 5.1.3. Application Layer

UserCommandServiceImpl y UserQueryServiceImpl coordinan comandos y consultas. Los servicios de roles resuelven el catálogo de permisos. La sesión se comprueba con el endpoint /me.

### 5.1.4. Infrastructure Layer

Spring Security aplica autenticación y autorización; BCryptHashingService protege contraseñas y el servicio de tokens produce y valida JWT. UserRepository y RoleRepository utilizan Spring Data JPA.

### 5.1.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: AuthenticationController, MeController"] --> A["Servicios de IAM"]
  A --> D["Modelo: User, Role"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
```

### 5.1.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.1.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class User {
    -String email
    -String password
    -Set roles
    +addRole()
    +addRoles()
    +updateInformation()
  }
  class Role {
    -Long id
    -Roles name
    +getStringName()
  }
  User "*" --> "*" Role : roles
```

#### 5.1.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  users {
    datetime created_at
    bigint id PK
    datetime updated_at
    varchar password
    varchar email
  }
  roles {
    bigint id PK
    enum name
  }
  user_roles {
    bigint role_id PK
    bigint user_id PK
  }
  users ||--o{ user_roles : user_id
  roles ||--o{ user_roles : role_id
```

Restricciones SQL adicionales: `unique (email)`; `foreign key (role_id) references roles (id)`; `foreign key (user_id) references users (id)`.


## 5.2. Bounded Context: Profiles

Paquete de implementación: `com.plantsync.platform.profiles`.

### 5.2.1. Domain Layer

Mantiene el perfil personal asociado al usuario: nombre, imagen y valores de plan y estado de pago. Estos campos no acreditan una pasarela de cobro implementada.




**Tabla N°29**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `Profile` | Datos personales y preferencias comerciales del perfil. | `PersonName personName`; `String profilePictureBase64`; `SubscriptionPlan subscriptionPlan`; `UserId userId`; `PaymentStatus paymentStatus` | `updateInformation()` |

**Nota.** Elaboración propia.








Tipos de valor y enumeraciones del paquete: `PaymentStatus`, `PersonName`, `SubscriptionPlan`, `UserId`.

### 5.2.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°30**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `ProfilesCommandController` | BASE `/api/v1/profiles`; PUT `/{id}`; POST sobre ruta base |
| `ProfilesQueryController` | BASE `/api/v1/profiles`; GET `/{profileId}`; GET `/by-user-id`; GET sobre ruta base |

**Nota.** Elaboración propia.








### 5.2.3. Application Layer

ProfileCommandServiceImpl y ProfileQueryServiceImpl coordinan alta, actualización y consulta del perfil, incluyendo su búsqueda por usuario.

### 5.2.4. Infrastructure Layer

ProfileRepository persiste el agregado mediante JPA. PersonName y UserId se incorporan al modelo sin convertir al perfil en autoridad de autenticación.

### 5.2.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: ProfilesCommandController, ProfilesQueryController"] --> A["Servicios de Profiles"]
  A --> D["Modelo: Profile"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
```

### 5.2.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.2.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class Profile {
    -PersonName personName
    -String profilePictureBase64
    -SubscriptionPlan subscriptionPlan
    -UserId userId
    -PaymentStatus paymentStatus
    +updateInformation()
  }
```

#### 5.2.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  profiles {
    datetime created_at
    bigint id PK
    datetime updated_at
    bigint user_id
    varchar name
    enum payment_status
    TEXT profile_picture_base64
    enum subscription_plan
  }
```


## 5.3. Bounded Context: PlantProfiles

Paquete de implementación: `com.plantsync.platform.plantprofiles`.

### 5.3.1. Domain Layer

Mantiene el registro de cada planta, su especie, descripción, fechas y parámetros de cuidado. La propiedad se expresa mediante ProfileId; los datos de sensores pertenecen a IoT.




**Tabla N°31**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `Plant` | Planta y parámetros configurados para su cuidado. | `PlantName name`; `String species`; `String description`; `LocalDate acquisitionDate`; `HumidityLevel humidity`; `LocalDate nextWateringDate`; `String imageUrl`; `Boolean notificationsEnabled`; `Float temperatureThresholdMin`; `Float temperatureThresholdMax`; `Float lightThresholdMin`; `Float humidityThresholdMin`; `Float humidityThresholdMax`; `ProfileId profileId` | `updateInformation()` |

**Nota.** Elaboración propia.








Tipos de valor y enumeraciones del paquete: `HumidityLevel`, `PlantName`.

### 5.3.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°32**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `PlantCommandController` | BASE `/api/v1/plants`; DELETE `/{plantId}`; PUT `/{plantId}`; POST sobre ruta base |
| `PlantQueryController` | BASE `/api/v1/plants`; GET `/by-profile/{profileId}`; GET `/{plantId}`; GET sobre ruta base |
| `WeatherQueryController` | BASE `/api/v1/weather`; GET `/city` |

**Nota.** Elaboración propia.








### 5.3.3. Application Layer

PlantCommandServiceImpl y PlantQueryServiceImpl coordinan creación, edición, eliminación y consulta. WeatherQueryController ofrece una consulta climática por ciudad mediante la integración externa disponible en el backend.

### 5.3.4. Infrastructure Layer

PlantRepository utiliza JPA. Los datos de umbrales y próximas fechas se conservan en plants; la API valida el acceso mediante ResourceAccess.

### 5.3.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: PlantCommandController, PlantQueryController"] --> A["Servicios de PlantProfiles"]
  A --> D["Modelo: Plant"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
```

### 5.3.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.3.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class Plant {
    -PlantName name
    -String species
    -String description
    -LocalDate acquisitionDate
    -HumidityLevel humidity
    -LocalDate nextWateringDate
    -String imageUrl
    -Boolean notificationsEnabled
    -Float temperatureThresholdMin
    -Float temperatureThresholdMax
    -Float lightThresholdMin
    -Float humidityThresholdMin
    -Float humidityThresholdMax
    -ProfileId profileId
    +updateInformation()
  }
```

#### 5.3.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  plants {
    date acquisition_date
    float humidity_threshold_max
    float humidity_threshold_min
    float light_threshold_min
    date next_watering_date
    bit notifications_enabled
    float temperature_threshold_max
    float temperature_threshold_min
    datetime created_at
    bigint id PK
    bigint profile_id
    datetime updated_at
    varchar description
    LONGTEXT image_url
    varchar plant_name
    varchar species
    enum humidity
  }
```


## 5.4. Bounded Context: IoT Management

Paquete de implementación: `com.plantsync.platform.iot`.

### 5.4.1. Domain Layer

Registra nodos asociados a perfiles y plantas, lecturas de sensores y comandos de actuadores. Se conservan los estados deseados y reportados del nodo y el instante de vinculación.




**Tabla N°33**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `IoTNode` | Nodo registrado, propietario lógico y estados de actuadores. | `java.time.Instant linkedAt`; `String nodeCode`; `NodeStatus status`; `PlantId plantId`; `ProfileId profileId`; `DesiredActuatorState desiredState`; `ReportedActuatorState reportedState` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `SensorReading` | Medición fechada producida por un nodo. | `Long id`; `Long nodeId`; `Integer lightPercent`; `Integer gasPercent`; `Float airTemperature`; `Integer humidityPercent`; `LocalDateTime timestamp` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `ActuatorCommand` | Registro de comando del módulo IoT y su estado. | `Long id`; `Long nodeId`; `ActuatorType actuatorType`; `ActuatorAction action`; `CommandStatus status`; `LocalDateTime issuedAt` | `markAsExecuted()` |

**Nota.** Elaboración propia.








Tipos de valor y enumeraciones del paquete: `ActuatorAction`, `ActuatorType`, `BuzzerMode`, `CommandStatus`, `DesiredActuatorState`, `LedMode`, `NodeStatus`, `ReportedActuatorState`, `ServoMode`.

### 5.4.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°34**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `ActuatorCommandManualController` | BASE `/api/v1/iot/actuator-commands`; POST sobre ruta base |
| `EdgeActuatorCommandController` | BASE `/api/v1/iot/edge/nodes/{nodeCode}/actuator-commands`; GET `/pending`; PUT `/{commandId}/complete` |
| `EdgeSensorReadingController` | BASE `/api/v1/iot/edge/sensor-readings`; POST `/batch` |
| `EdgeThresholdsController` | BASE `/api/v1/iot/edge/nodes/{nodeCode}/thresholds`; GET sobre ruta base |
| `IoTNodeController` | BASE `/api/v1/iot/nodes`; GET `/by-profile/{profileId}`; POST sobre ruta base |
| `IoTNodeLinkController` | BASE `/api/v1/iot/nodes`; PATCH `/{nodeCode}/link-plant`; POST `/{nodeCode}/unlink` |
| `NodeActuatorSyncController` | BASE `/api/v1/iot/nodes`; PUT `/{nodeCode}/actuators/desired`; PUT `/{nodeCode}/actuators/reported`; GET `/{nodeCode}/sync/status`; GET `/{nodeCode}/sync/config` |
| `PlantLatestReadingController` | BASE `/api/v1/iot/plants/{plantId}/readings`; GET `/latest` |
| `SensorReadingController` | BASE `/api/v1/iot/readings`; POST sobre ruta base |

**Nota.** Elaboración propia.








### 5.4.3. Application Layer

IoTNodeCommandServiceImpl, IoTNodeQueryServiceImpl, SensorReadingCommandServiceImpl y los servicios de comandos coordinan persistencia y consultas. El flujo de propuestas del agente usa ActionProposal en intelligence; no debe confundirse con el registro ActuatorCommand del módulo IoT.

### 5.4.4. Infrastructure Layer

Los repositorios JPA almacenan nodos, lecturas y comandos. Los controladores Edge delimitan la entrada de telemetría y la sincronización HTTP. El simulador Python del backend constituye la fuente de dispositivo disponible en los cuatro proyectos revisados; su diario SQLite evita repetir comandos.

### 5.4.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: ActuatorCommandManualController, EdgeActuatorCommandController"] --> A["Servicios de IoT Management"]
  A --> D["Modelo: IoTNode, SensorReading, ActuatorCommand"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
```

### 5.4.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.4.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class IoTNode {
    -java.time.Instant linkedAt
    -String nodeCode
    -NodeStatus status
    -PlantId plantId
    -ProfileId profileId
    -DesiredActuatorState desiredState
    -ReportedActuatorState reportedState
  }
  class SensorReading {
    -Long id
    -Long nodeId
    -Integer lightPercent
    -Integer gasPercent
    -Float airTemperature
    -Integer humidityPercent
    -LocalDateTime timestamp
  }
  class ActuatorCommand {
    -Long id
    -Long nodeId
    -ActuatorType actuatorType
    -ActuatorAction action
    -CommandStatus status
    -LocalDateTime issuedAt
    +markAsExecuted()
  }
  IoTNode "1" --> "*" SensorReading : nodeId
  IoTNode "1" --> "*" ActuatorCommand : nodeId
```

#### 5.4.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  iot_nodes {
    datetime created_at
    bigint id PK
    datetime linked_at
    bigint plant_id
    bigint profile_id
    datetime reported_at
    datetime updated_at
    varchar node_code
    enum desired_buzzer_mode
    enum desired_led_mode
    enum desired_servo_mode
    enum reported_buzzer_mode
    enum reported_led_mode
    enum reported_servo_mode
    enum status
  }
  sensor_readings {
    float air_temperature
    integer gas_percent
    integer humidity_percent
    integer light_percent
    bigint id PK
    bigint node_id
    datetime timestamp
  }
  actuator_commands {
    bigint id PK
    datetime issued_at
    bigint node_id
    enum action
    enum actuator_type
    enum status
  }
  iot_nodes ||..o{ sensor_readings : node_id
  iot_nodes ||..o{ actuator_commands : node_id
```

Restricciones SQL adicionales: `unique (node_code)`.


## 5.5. Bounded Context: CareScheduling

Paquete de implementación: `com.plantsync.platform.tasks`.

### 5.5.1. Domain Layer

Organiza cuidados programados y su cumplimiento. Task vincula acción, fecha, planta, perfil, notas y humedad opcional. El registro manual de una tarea completada no demuestra la ejecución de un dispositivo.




**Tabla N°35**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `Task` | Actividad programada y registro de cumplimiento. | `LocalDate scheduledDate`; `String action`; `LocalDateTime completedAt`; `PlantId plantId`; `ProfileId profileId`; `Integer humidity`; `String notes` | `complete()`, `updateInformation()` |

**Nota.** Elaboración propia.








### 5.5.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°36**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `TaskCommandController` | BASE `/api/v1/tasks`; POST `/completed`; PATCH `/{taskId}/complete`; DELETE `/{taskId}`; POST sobre ruta base |
| `TaskQueryController` | BASE `/api/v1/tasks`; GET `/history`; GET `/pending`; GET sobre ruta base |

**Nota.** Elaboración propia.








### 5.5.3. Application Layer

TaskCommandServiceImpl coordina creación y actualización; TaskQueryServiceImpl entrega tareas, pendientes e historial por planta. Task.complete registra la finalización del cuidado.

### 5.5.4. Infrastructure Layer

TaskRepository persiste tareas con JPA. Flutter contiene NotificationService para avisos locales; el flujo n8n de recordatorios externos se documenta como propuesta en 4.1.1.

### 5.5.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: TaskCommandController, TaskQueryController"] --> A["Servicios de CareScheduling"]
  A --> D["Modelo: Task"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
```

### 5.5.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.5.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class Task {
    -LocalDate scheduledDate
    -String action
    -LocalDateTime completedAt
    -PlantId plantId
    -ProfileId profileId
    -Integer humidity
    -String notes
    +complete()
    +updateInformation()
  }
```

#### 5.5.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  tasks {
    integer humidity
    date scheduled_date
    datetime completed_at
    datetime created_at
    bigint id PK
    bigint plant_id
    bigint profile_id
    datetime updated_at
    varchar action
    varchar notes
  }
```


## 5.6. Bounded Context: Inteligencia Botánica y Análisis Externo

Paquete de implementación: `com.plantsync.platform.intelligence`.

### 5.6.1. Domain Layer

Representa trabajos de análisis fotográfico mediante PlantAnalysis. Un trabajo conserva propietario, planta opcional, clave de solicitud, huella del contenido, estado y resultado. No existe un agregado Recommendation independiente en el código actual.




**Tabla N°37**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `PlantAnalysis` | Trabajo asíncrono de análisis de una fotografía. | `String id`; `Long ownerId`; `Long plantId`; `String requestKey`; `String fingerprint`; `String status`; `byte[] image`; `String resultJson`; `String errorCode`; `Instant createdAt`; `Instant startedAt`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |

**Nota.** Elaboración propia.








### 5.6.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°38**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `AnalysisController` | BASE `/api/v1/plant-analyses`; GET `/{id}`; DELETE `/{id}`; GET sobre ruta base |
| `CapabilitiesController` | GET `/api/v1/capabilities` |

**Nota.** Elaboración propia.








### 5.6.3. Application Layer

AnalysisService valida propiedad, sanea imágenes y controla idempotencia y cuota. AnalysisWorker consulta trabajos cada 5000 ms por defecto, procesa uno y revisa trabajos abandonados. La respuesta puede finalizar sin un resultado concluyente o con error del proveedor.

### 5.6.4. Infrastructure Layer

PlantAnalysisRepository conserva trabajos con JPA; ImageSanitizer normaliza imágenes y GeminiClient encapsula la comunicación externa. La columna image es LONGBLOB: los bytes saneados sí se persisten temporalmente durante el procesamiento; el historial expone resultados, no la fotografía original.

### 5.6.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: AnalysisController, CapabilitiesController"] --> A["Servicios de Inteligencia Botánica y Análisis Externo"]
  A --> D["Modelo: PlantAnalysis"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
  A --> E["GeminiClient" ]
```

### 5.6.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.6.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class PlantAnalysis {
    -String id
    -Long ownerId
    -Long plantId
    -String requestKey
    -String fingerprint
    -String status
    -byteArray image
    -String resultJson
    -String errorCode
    -Instant createdAt
    -Instant startedAt
    -Long version
  }
```

#### 5.6.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  plant_analyses {
    datetime created_at
    bigint owner_id
    bigint plant_id
    datetime started_at
    bigint version
    varchar fingerprint
    varchar request_key
    varchar error_code
    varchar id PK
    varchar status
    LONGBLOB image
    LONGTEXT result_json
  }
```

Restricciones SQL adicionales: `unique (owner_id, request_key)`.


## 5.7. Bounded Context: PlantGuidance

Paquete de implementación: `com.plantsync.platform.intelligence`.

### 5.7.1. Domain Layer

Gestiona conversaciones y propuestas supervisadas. Conversation conserva mensajes JSON; ActionProposal mantiene planta, nodo, actuador, duración y estados de propuesta y comando. AiQuota limita consultas por propietario y día.




**Tabla N°39**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `Conversation` | Conversación persistida de un propietario. | `String id`; `Long ownerId`; `String messagesJson`; `Instant createdAt`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `ActionProposal` | Propuesta supervisada y seguimiento de su comando. | `String id`; `Long ownerId`; `String conversationId`; `Long plantId`; `Long nodeId`; `String nodeCode`; `String actuator`; `int durationSeconds`; `String status`; `String commandStatus`; `Instant createdAt`; `Instant expiresAt`; `Instant confirmedAt`; `Instant commandExpiresAt`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `AiQuota` | Contador diario de consultas del propietario. | `Long ownerId`; `LocalDate day`; `int requests` | Constructores y acceso al estado; reglas coordinadas por servicios |

**Nota.** Elaboración propia.








### 5.7.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°40**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `AgentController` | BASE `/api/v1`; POST `/agent/conversations`; GET `/agent/conversations/{id}`; POST `/agent/conversations/{id}/messages`; GET `/actuator-command-proposals/{id}`; POST `/actuator-command-proposals/{id}/confirm`; POST `/actuator-command-proposals/{id}/cancel`; GET `/actuator-commands/{id}` |
| `AgentDeviceController` | BASE `/api/v1/iot/edge/nodes/{nodeCode}/agent-commands`; POST `/{id}/receipt`; GET sobre ruta base |
| `ChatController` | POST `/api/v1/chat` |

**Nota.** Elaboración propia.








### 5.7.3. Application Layer

AgentService crea conversaciones, solicita respuestas y valida propuestas. confirm exige Idempotency-Key, propiedad, vigencia y condiciones del dispositivo; limita a tres confirmaciones por nodo durante una hora y asigna 60 segundos de vigencia al comando. cancel rechaza comandos ya confirmados.

### 5.7.4. Infrastructure Layer

ConversationRepository y ActionProposalRepository almacenan estado. GeminiClient y AiQuotaService son compartidos dentro de intelligence. AgentDeviceController entrega comandos al nodo y recibe sus recibos; no se utiliza un broker de mensajes para este recorrido.

### 5.7.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: AgentController, AgentDeviceController"] --> A["Servicios de PlantGuidance"]
  A --> D["Modelo: Conversation, ActionProposal, AiQuota"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
  A --> E["GeminiClient" ]
```

### 5.7.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.7.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class Conversation {
    -String id
    -Long ownerId
    -String messagesJson
    -Instant createdAt
    -Long version
  }
  class ActionProposal {
    -String id
    -Long ownerId
    -String conversationId
    -Long plantId
    -Long nodeId
    -String nodeCode
    -String actuator
    -int durationSeconds
    -String status
    -String commandStatus
    -Instant createdAt
    -Instant expiresAt
    -Instant confirmedAt
    -Instant commandExpiresAt
    -Long version
  }
  class AiQuota {
    -Long ownerId
    -LocalDate day
    -int requests
  }
  Conversation "1" --> "*" ActionProposal : conversationId
```

#### 5.7.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  agent_conversations {
    datetime created_at
    bigint owner_id
    bigint version
    varchar id PK
    LONGTEXT messages_json
  }
  agent_action_proposals {
    integer duration_seconds
    datetime command_expires_at
    datetime confirmed_at
    datetime created_at
    datetime expires_at
    bigint node_id
    bigint owner_id
    bigint plant_id
    bigint version
    varchar actuator
    varchar command_status
    varchar conversation_id
    varchar id PK
    varchar node_code
    varchar status
  }
  ai_quotas {
    date quota_date
    integer requests
    bigint owner_id PK
  }
  agent_conversations ||..o{ agent_action_proposals : conversation_id
```


## 5.8. Bounded Context: EcoRewards y Web3

Paquete de implementación: `com.plantsync.platform.rewards`.

### 5.8.1. Domain Layer

Gestiona desafíos de firma, vinculación de billetera y retos de cuidado. Reward conserva propietario, planta, nodo, inicio, umbrales, días elegibles y seguimiento de emisión. WalletChallenge tiene expiración y consumo; WalletBinding conserva la dirección verificada.




**Tabla N°41**
*Domain Layer*

| Clase | Propósito | Atributos propios | Operaciones explícitas |
|---|---|---|---|
| `Reward` | Reto y estado de emisión de una medalla. | `String id`; `Long ownerId`; `Long plantId`; `Long nodeId`; `Instant startedAt`; `Float humidityMin`; `Float humidityMax`; `Float lightMin`; `String status`; `int eligibleDays`; `String recipient`; `String transactionHash`; `String signedTransaction`; `String errorCode`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `WalletBinding` | Dirección de billetera verificada del usuario. | `Long ownerId`; `String address`; `Instant verifiedAt`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `WalletChallenge` | Desafío de firma con caducidad y control de consumo. | `String id`; `Long ownerId`; `String address`; `String message`; `Instant expiresAt`; `boolean consumed`; `Long version` | Constructores y acceso al estado; reglas coordinadas por servicios |
| `MintLock` | Registro de coordinación para emisión. | `Long id` | Constructores y acceso al estado; reglas coordinadas por servicios |

**Nota.** Elaboración propia.








### 5.8.2. Interface Layer

Los controladores exponen recursos JSON y delegan en servicios. La autorización final se ejecuta en backend; los filtros de interfaz no sustituyen la comprobación de propiedad.




**Tabla N°42**
*Interface Layer*

| Controlador real | Mapeos declarados |
|---|---|
| `RewardController` | BASE `/api/v1/rewards`; POST `/{id}/restart`; GET `/{id}`; POST `/{id}/claim`; POST sobre ruta base, GET sobre ruta base |
| `WalletController` | BASE `/api/v1/wallet`; POST `/challenges`; POST `/verify`; GET sobre ruta base, DELETE sobre ruta base |

**Nota.** Elaboración propia.








### 5.8.3. Application Layer

WalletService crea y verifica desafíos. RewardService inscribe retos con reglas aprobadas, consulta progreso y tramita reclamaciones. Los workers de recompensas y la integración SepoliaClient separan evaluación, envío y confirmaciones de la transacción.

### 5.8.4. Infrastructure Layer

Los repositorios JPA conservan vínculos, desafíos y recompensas. SepoliaClient utiliza Web3j; contracts contiene GreenBadge y sus pruebas EVM. La cuenta emisora pertenece al servidor y Rabby firma la vinculación del usuario desde la web. Flutter deriva esa verificación a la web.

### 5.8.5. Bounded Context Software Architecture Component Level Diagrams

La vista muestra responsabilidades dentro del mismo Backend API; MySQL es una dependencia de infraestructura.

```mermaid
flowchart LR
  C["Interfaces REST: RewardController, WalletController"] --> A["Servicios de EcoRewards y Web3"]
  A --> D["Modelo: Reward, WalletBinding, WalletChallenge, MintLock"]
  A --> R["Repositorios Spring Data JPA"]
  R --> DB[(MySQL)]
  A --> E["SepoliaClient / Web3j"]
```

### 5.8.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.8.6.1. Bounded Context Domain Layer Class Diagrams

```mermaid
classDiagram
  class Reward {
    -String id
    -Long ownerId
    -Long plantId
    -Long nodeId
    -Instant startedAt
    -Float humidityMin
    -Float humidityMax
    -Float lightMin
    -String status
    -int eligibleDays
    -String recipient
    -String transactionHash
    -String signedTransaction
    -String errorCode
    -Long version
  }
  class WalletBinding {
    -Long ownerId
    -String address
    -Instant verifiedAt
    -Long version
  }
  class WalletChallenge {
    -String id
    -Long ownerId
    -String address
    -String message
    -Instant expiresAt
    -boolean consumed
    -Long version
  }
  class MintLock {
    -Long id
  }
```

#### 5.8.6.2. Bounded Context Database Design Diagram

Fuente: `V1__initial_schema.sql`; `V2__query_indexes.sql` agrega índices de consulta. El diagrama reproduce columnas del esquema inicial. `PK` identifica claves primarias; las referencias entre módulos se documentan como relaciones lógicas y no como claves foráneas inexistentes.

```mermaid
erDiagram
  green_rewards {
    integer eligible_days
    float humidity_max
    float humidity_min
    float light_min
    bigint node_id
    bigint owner_id
    bigint plant_id
    datetime started_at
    bigint version
    varchar error_code
    varchar id PK
    varchar recipient
    varchar status
    varchar transaction_hash
    LONGTEXT signed_transaction
  }
  wallet_bindings {
    bigint owner_id PK
    datetime verified_at
    bigint version
    varchar address
  }
  wallet_challenges {
    bit consumed
    datetime expires_at
    bigint owner_id
    bigint version
    varchar message
    varchar address
    varchar id PK
  }
  mint_locks {
    bigint id PK
  }
```

Restricciones SQL adicionales: `unique (owner_id, plant_id)`; `unique (address)`.

# Capítulo VI: Solution UI/UX Design

## 6.1. Style Guidelines

La identidad de PlantSync utiliza tonos botánicos, superficies claras u oscuras y mensajes orientados al cuidado. Los valores siguientes se toman de los archivos actuales; los wireframes y mock-ups posteriores conservan su valor como antecedentes de diseño.

### 6.1.1. General Style Guidelines

**Marca y tono.** NaturaTech identifica al equipo y PlantSync al producto. El logotipo se reutiliza en landing, web y assets móviles. Los mensajes priorizan una acción comprensible: agregar una planta, crear un cuidado, seleccionar una fotografía o revisar una propuesta. La interfaz comunica estados de carga y error sin presentar una recomendación como certeza botánica.




**Tabla N°43**
*General Style Guidelines*

| Elemento | Web — workspace.css | Móvil — AppTheme | Landing |
|---|---|---|---|
| Verde principal | `#315D45` | `#315D45` | Identidad verde; theme-color `#173E30` |
| Verde secundario | `#718B63` | `#718B63` | Variaciones en CSS del sitio |
| Fondo claro | `#F7F8F5` | `#F7F8F5` | Superficies y recursos botánicos |
| Fondo oscuro | `#151D19` | `#151D19` | El sitio mantiene su propia composición |
| Superficie oscura | `#1E2922` | `#1E2922` | Tarjetas definidas en styles.css |
| Tipografía | Segoe UI y fuentes de sistema en workspace; style.css conserva reglas base | Roboto en títulos configurados por AppTheme | DM Sans y Manrope, cargadas en index.html |

**Nota.** Elaboración propia.








La web contiene una hoja base y otra del workspace; se documentan las variables actuales del workspace sin afirmar que todos los componentes heredados tengan idéntica implementación. La legibilidad se apoya en jerarquía de títulos, texto auxiliar y espacio entre controles; no se declara una certificación de accesibilidad a partir de la paleta.

### 6.1.2. Web, Mobile and IoT Style Guidelines




**Tabla N°44**
*Web, Mobile and IoT Style Guidelines*

| Producto / componente | Implementación de presentación | Motivo de uso |
|---|---|---|
| Web | Vue, componentes PrimeVue, tarjetas y vistas de lista o tabla | Organizar jardín, formularios, tareas y estados de integraciones |
| Móvil | Material 3, tarjetas, formularios con radio de 16 px y botones configurados con altura mínima de 48–50 px | Facilitar interacción táctil y conservar continuidad visual con la web |
| Temas | Variables CSS según data-theme y ThemeData claro/oscuro | Adaptar fondos, superficies y texto sin alterar las reglas de negocio |
| Estados vacíos | Accesos para agregar primera planta, dispositivo o cuidado | Ofrecer el siguiente paso al iniciar con una cuenta vacía |
| Confirmaciones | Diálogos y propuestas con aceptar/cancelar | Explicar acciones sensibles antes de ejecutarlas |
| Salud | Estado del trabajo, resultado, historial y mensajes de error | Evitar interpretar la carga de una foto como análisis ya completado |
| IoT | Lecturas, nodo asociado y estado del comando | Diferenciar vinculación, disponibilidad de datos y ejecución |
| Landing | Menú por secciones, recursos visuales, selector de idioma y adaptación a reduced motion | Comunicar el producto y permitir recorrer la información pública |

**Nota.** Elaboración propia.








Los colores no sustituyen las etiquetas de estado. La revisión de contraste, foco y teclado se documenta como alcance de evaluación en 7.3.3; las pruebas de widgets verifican casos concretos y no certifican todas las pantallas.

## 6.2. Information Architecture

La arquitectura de información de la solución establece la manera en que el contenido y las funcionalidades se estructuran, organizan, etiquetan y presentan dentro del ecosistema digital de NaturaTech y PlantSync. Su propósito es garantizar una experiencia fluida, comprensible y consistente en la landing page, la aplicación web, la aplicación móvil y los módulos asociados al monitoreo inteligente.

### 6.2.1. Organization Systems

La organización del contenido responde a un modelo combinado que integra estructuras jerárquicas, secuenciales y matriciales, permitiendo ordenar adecuadamente la información según la naturaleza de cada vista y según las tareas que el usuario necesita realizar dentro del sistema.

<h4>Organización jerárquica</h4>

La organización jerárquica se aplica principalmente en la landing page, el panel principal de la aplicación y las vistas de detalle. En estas pantallas, los elementos más importantes se ubican en zonas de mayor visibilidad y con mayor peso visual, como acciones principales, información resumida del estado de las plantas, métricas destacadas o accesos directos a funcionalidades clave.

Este enfoque permite que el usuario identifique rápidamente qué información requiere atención prioritaria y qué acciones puede ejecutar primero, reduciendo la carga cognitiva y facilitando la toma de decisiones.

<h4>Organización secuencial</h4>

La organización secuencial se utiliza en procesos que requieren una progresión ordenada, como el registro de usuarios, la incorporación de una nueva planta, la configuración de tareas o la vinculación de dispositivos. En estos casos, la interfaz guía al usuario paso a paso, mostrando únicamente la información necesaria en cada momento para favorecer la comprensión del flujo.

Este tipo de organización es especialmente útil en interacciones iniciales o en configuraciones técnicas, ya que reduce errores y mejora la percepción de control durante el proceso.

<h4>Organización matricial</h4>

La organización matricial se aplica en módulos donde el usuario necesita explorar información de manera flexible, comparar elementos o revisar múltiples registros. Esto ocurre, por ejemplo, en el inventario de plantas, en el historial de acciones, en el listado de tareas o en la visualización de métricas ambientales.

En estos casos, el contenido puede presentarse mediante tarjetas, listas o cuadrículas que permitan navegar libremente entre elementos, ordenar resultados y detectar patrones o diferencias entre registros.

<h4>Esquemas de categorización</h4>

La solución emplea distintos esquemas de categorización según el tipo de información presentada:

- **Por tópicos**, para organizar guías, recomendaciones y contenidos de ayuda según temas como riego, luz, temperatura, plagas o mantenimiento.
- **Alfabético**, para ordenar listados de plantas o búsquedas por nombre.
- **Cronológico**, para historiales de cuidado, tareas registradas, eventos recientes y datos de monitoreo.
- **Por estado**, para clasificar condiciones normales, alertas, advertencias o situaciones pendientes de atención.

### 6.2.2. Labeling Systems

El sistema de etiquetado ha sido definido para ser claro, directo y consistente en todos los puntos de interacción. El objetivo es que el usuario comprenda con rapidez el significado de cada sección, botón, estado o módulo, sin necesidad de interpretaciones complejas ni conocimientos técnicos previos.

<h4>Menú principal de la landing page</h4>

- Inicio
- ¿Cómo funciona?
- Planes
- ¿Quiénes somos?
- Acceder

<h4>Menú de navegación de la solución</h4>

- Mis plantas
- Tareas
- Chatbot
- Perfil
- Cerrar sesión

<h4>Tipos de etiquetas en la interfaz</h4>



**Figura N°57**
*Ejemplo de navegación*

<p align="center">

  <img src="https://i.imgur.com/hziWznJ.jpeg" alt="Ejemplo de navegación" width="90%">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.









**Tabla N°45**
*Tipos de etiquetas en la interfaz*

| Tipo de etiqueta | Ejemplo                  | Aparición                                        |
|------------------|--------------------------|--------------------------------------------------|
| Encabezado       | “Mis plantas”           | Parte superior de la pantalla principal          |
| Panel            | “Historial de cuidados” | Dentro de módulos informativos o tarjetas        |
| Botón            | “Agregar planta”        | Acción principal en formularios o vistas de gestión |
| Navegación       |  “Tareas”, “Chatbot” | Menú principal, barra lateral o navegación inferior |
| Estado           | “Último riego hace 3 días” | Dentro de tarjetas o secciones de seguimiento |

**Nota.** Elaboración propia.








Las etiquetas se mantendrán uniformes entre web, móvil y componentes vinculados al monitoreo inteligente, lo que permite conservar continuidad semántica y facilitar el aprendizaje del sistema.

### 6.2.3. SEO Tags, Meta Tags and ASO Elements

Las etiquetas se contrastaron con los archivos index.html de landing y web. Se distinguen los valores implementados de los elementos que el enunciado solicita documentar pero que no están declarados.




**Tabla N°46**
*SEO Tags, Meta Tags and ASO Elements*

| Elemento | Landing implementada | Web implementada |
|---|---|---|
| Title | `PlantSync — Intelligent care. Living rewards.` | `PlantSync · Cultiva el equilibrio` |
| Description | `Autonomous plant care powered by IoT, AI and Web3. Discover PlantSync.` | `PlantSync: conoce tus plantas, organiza sus cuidados y cultiva el equilibrio.` |
| Charset | UTF-8 | UTF-8 |
| Viewport | width=device-width, initial-scale=1 | width=device-width, initial-scale=1.0 |
| Idioma inicial | en | es |
| Icono | assets/logo.png | /logo.png |
| Theme color | #173e30 | No declarado en el index.html revisado |
| Keywords | No declaradas | No declaradas |
| Author | No declarado | No declarado |

**Nota.** Elaboración propia.








La frase promocional de la landing se transcribe como metadato; el comportamiento real de las acciones es supervisado según 4.1.1 y 5.7. El informe no presenta keywords o author ficticios como código existente.

**ASO móvil.** El proyecto se identifica como PlantSync y pubspec.yaml declara la descripción «PlantSync: tu jardín, conectado contigo.», versión `1.0.0+1` y paquete Dart `flutter_app_biodemeter`. Existe un APK debug, pero no una ficha de tienda acreditada. App title comercial: PlantSync; subtitle, keywords y descripción de tienda no están publicados en los artefactos revisados. El nombre del paquete Dart no se confunde con el applicationId Android ni con un identificador de publicación en App Store.

### 6.2.4. Searching Systems

La vista web de plantas incluye una búsqueda local sobre la colección cargada y ofrece representación por tarjetas o tabla. El filtro se resuelve en el cliente y no constituye un motor de búsqueda global del backend. Los servicios de plantas permiten recuperar la colección por perfil y la ficha por identificador.

Las tareas se consultan por planta, pendientes e historial; los análisis usan un listado paginado y acceso por identificador. Estos mecanismos delimitan el conjunto de datos que se presenta sin afirmar filtros por especie, tipo de guía o períodos que no estén implementados en cada pantalla. La landing se explora mediante secciones; no incorpora buscador de contenidos. Las consultas al asistente forman parte de la orientación conversacional y no reemplazan la búsqueda de registros persistidos.

### 6.2.5. Navigation Systems




**Tabla N°47**
*Navigation Systems*

| Producto | Navegación real | Control de acceso / continuidad |
|---|---|---|
| Landing | Secciones Home, Product, Features, Reviews, Team y Contact; menú y desplazamiento en la misma página | Sitio público; validación del correo y enlace a la web |
| Web personal | /my-space, /plants, /plants/:id, /tasks, /iot, /health, /assistant, /rewards y /profile | Router valida sesión mediante el store; backend autoriza cada recurso |
| Web administrativa | /dashboard y /users | Rutas reservadas al rol administrador |
| Web pública | /sign-in, /sign-up y /preview/* | Preview usa datos simulados y no valida una sesión real |
| Móvil | Barra inferior con Mi jardín, Cuidados, Salud, Asistente y Más | Más abre Dispositivos, Medallas verdes y Mi perfil |
| Billetera desde móvil | Apertura de /rewards en la web | El usuario inicia sesión con la misma cuenta y firma allí; no se envían tokens de sesión en la URL |

**Nota.** Elaboración propia.








Vue Router conserva vistas de acceso denegado y ruta inexistente y redirige /chatbot a /assistant. La app móvil utiliza Navigator para las pantallas complementarias. La continuidad entre clientes procede de la API común y de la identidad visual; no se presume una transferencia automática de sesión entre navegador y app.

## 6.3. Landing Page UI Design

Enlace del Figma para visualización de el Landing Page UI Design: [Enlace del figma](https://www.figma.com/design/5cSEKvg4XXUzsXTpOPJySb/PlantSync?node-id=0-1&t=y4kxXaWBUrJgtPEo-1)

### 6.3.1. Landing Page Wireframe

En esta sección se presenta una versión básica de nuestra landing page para navegador de escritorio. En ella se incluyen los elementos clave para generar una buena primera impresión en el usuario: una breve introducción sobre el proyecto, una explicación simplificada de su funcionamiento, el uso de herramientas IoT en el monitoreo de la planta, el uso de IA botánica para resolver dudas, la visualización de los distintos planes disponibles, el FAQ y, finalmente, una pequeña presentación de nuestra startup y nuestro grupo de trabajo.





**Figura N°58**
*Landing Page Wireframe*

<a href="https://ibb.co/xSL39dWw"><img src="https://i.ibb.co/Fb3nZC2c/wire1.png" alt="wire1" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°59**
*Landing Page Wireframe*

<a href="https://ibb.co/HpY5K1kP"><img src="https://i.ibb.co/vvm0cgKd/wire2.png" alt="wire2" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°60**
*Landing Page Wireframe*

<a href="https://ibb.co/gb6myw0r"><img src="https://i.ibb.co/xK3XhGn2/wire3.png" alt="wire3" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








### 6.3.2. Landing Page Mock-up

A partir de nuestro wireframe, que representa una versión básica de la landing page, se desarrolló la versión final. Esta mantiene los mismos apartados definidos previamente, incorporando además los colores seleccionados y un lenguaje pensado para ser claro y amigable para el usuario.




**Figura N°61**
*Landing Page Mock up*

<a href="https://ibb.co/WpHHM6HX"><img src="https://i.ibb.co/3YTTj7Tb/mock1.png" alt="mock1" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°62**
*Landing Page Mock up*

<a href="https://ibb.co/Zz7XBj7V"><img src="https://i.ibb.co/23Hhv9Hy/mock2.png" alt="mock2" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°63**
*Landing Page Mock up*

<a href="https://ibb.co/rW2g8cL"><img src="https://i.ibb.co/MXkbwGj/mock3.png" alt="mock3" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°64**
*Landing Page Mock up*

<a href="https://ibb.co/TMK9RXrF"><img src="https://i.ibb.co/s958QStM/mock4.png" alt="mock4" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.











**Figura N°65**
*Landing Page Mock up*

<a href="https://ibb.co/20FdTVRP"><img src="https://i.ibb.co/zWmZz9Cb/mock5.png" alt="mock5" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








## 6.4. Applications UX/UI Design

### 6.4.1. Applications Wireframes

#### 6.4.1.1. Web Applications Wireframes

Los wireframes desarrollados para la aplicación web de BioPafi reflejan una planificación enfocada en el usuario, incorporando principios de diseño como la claridad visual, la jerarquía de la información, la consistencia y la inclusividad. Cada pantalla presenta una estructura ordenada y limpia, con encabezados visibles, elementos organizados según su nivel de importancia y una navegación lateral constante que facilita la orientación.

Se prioriza el uso de etiquetas claras y botones con alto contraste para mejorar la accesibilidad. Asimismo, el diseño contempla usuarios con distintos niveles de experiencia, ofreciendo formularios guiados para principiantes y paneles informativos más detallados para usuarios avanzados. Por otro lado, se evidencia una adecuada arquitectura de la información mediante la organización en módulos como Plantas, Guías, Tareas, ChatBot y Configuración, lo que permite encontrar fácilmente cada funcionalidad. En conjunto, cada vista demuestra un equilibrio entre lo funcional y lo estético, respondiendo a las necesidades del público objetivo.

[Enlace del figma](https://www.figma.com/design/5cSEKvg4XXUzsXTpOPJySb/PlantSync?node-id=42-2&t=y4kxXaWBUrJgtPEo-1)

- Mis Planta:

Pantalla principal del usuario donde se muestra el listado de todas sus plantas registradas. Desde esta vista, puede consultar el estado general de cada planta, acceder a su información detallada, editar sus datos o agregar una nueva.




**Figura N°66**
*Mis Plantas*

<a href="https://ibb.co/svgK5zrV"><img src="https://i.ibb.co/tMHqZF5J/Mis-Plantas.png" alt="Mis-Plantas" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.









- Tareas:

Sección con formato de calendario que presenta los recordatorios programados para cada planta, como riegos, fertilización y otras tareas. Facilita la organización de la rutina de cuidado del usuario.




**Figura N°67**
*tareas*

<a href="https://ibb.co/v47YTWP0"><img src="https://i.ibb.co/DfxpvFC0/tareas.png" alt="tareas" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Chatbot:

Pantalla principal del asistente virtual (RootBot), desde la cual el usuario puede iniciar una conversación para resolver dudas rápidas relacionadas con el cuidado de plantas.




**Figura N°68**
*chatbot*

<a href="https://ibb.co/v6prJzqz"><img src="https://i.ibb.co/DHh67KWK/chatbot.png" alt="chatbot" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Configuración personal

Panel en el que el usuario puede actualizar su información personal, configurar las notificaciones y administrar su tipo de suscripción (básico, PRO o premium).




**Figura N°69**
*Configuracion Personal*

<a href="https://ibb.co/KchvWvv1"><img src="https://i.ibb.co/DPW2Q22q/Configuracion-Personal.png" alt="Configuracion-Personal" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Añadir Planta:

Interfaz de registro asistido para añadir una nueva planta. Contempla campos como nombre asignado, especie, fecha de adquisición y la opción de habilitar notificaciones.




**Figura N°70**
*A adir Planta*

<a href="https://ibb.co/ch4r4X1G"><img src="https://i.ibb.co/7ts1sNXw/A-adir-Planta.png" alt="A-adir-Planta" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Ver Guía:

Pantalla que presenta el contenido completo de una guía específica, con indicaciones paso a paso, recursos visuales ilustrativos y consejos prácticos para el usuario.




**Figura N°71**
*Ver Planta*

<a href="https://ibb.co/qYpdJ3nQ"><img src="https://i.ibb.co/wh4RcFLm/Ver-Planta.png" alt="Ver-Planta" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Chateando con ChatBot:

Vista de la conversación en curso con el bot, donde el usuario puede realizar consultas sobre el cuidado o la adquisición de plantas y recibir respuestas adaptadas al contexto.




**Figura N°72**
*Chat Chatbot*

<a href="https://ibb.co/4RHdr3RN"><img src="https://i.ibb.co/chjLnVhT/Chat-Chatbot.png" alt="Chat-Chatbot" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Ver Planta:

Pantalla que muestra la información completa de una planta específica, incluyendo su imagen, especie, historial de cuidados y recomendaciones según el clima.




**Figura N°73**
*Ver Planta*

<a href="https://ibb.co/qYpdJ3nQ"><img src="https://i.ibb.co/wh4RcFLm/Ver-Planta.png" alt="Ver-Planta" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Ver historial de planta:

Historial organizado de las acciones realizadas sobre una planta, como riego, fertilización o cambios de estado, complementado con gráficas sencillas que muestran la humedad y su evolución.




**Figura N°74**
*Historial Planta*

<a href="https://ibb.co/0VpKDycs"><img src="https://i.ibb.co/2Y0Sn3yZ/Historial-Planta.png" alt="Historial-Planta" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Mis dispositivos IoT:
Vista general que agrupa a las plantas que cuentan con dispositivos IoT conectados para su control, mostrando los resultados actualizados de la humedad del suelo, la temperatura y la humedad del aire. Puede hacerse clic en cada uno, para poder abrir el control personalizado por cada planta.




**Figura N°75**
*iotdevice drawio*

<a href="https://ibb.co/yJQxBy4"><img src="https://i.ibb.co/qwr2FsJ/iotdevice-drawio.png" alt="iotdevice-drawio" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Sensores y métricas de planta:
Pantalla de seguimiento que presenta las mediciones obtenidas por los sensores por la planta seleccionada, como humedad del suelo, temperatura y humedad ambiental, permitiendo interpretar de forma clara el estado actual de la planta. Además, se cuenta con un análisis general de los resultados obtenidos durante un periodo de tiempo (dashboard para análitica)




**Figura N°76**
*sensors drawio*

<a href="https://ibb.co/LD0QBVtK"><img src="https://i.ibb.co/spg5c8w7/sensors-drawio.png" alt="sensors-drawio" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Actuadores de planta:
Interfaz destinada al control de actuadores como bomba para riego y las luces, donde el usuario puede activar o desactivar cada componente y revisar su estado para automatizar acciones de cuidado.




**Figura N°77**
*actuators drawio*

<a href="https://ibb.co/zV1FjB6J"><img src="https://i.ibb.co/WvQ0qMVt/actuators-drawio.png" alt="actuators-drawio" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








#### 6.4.1.2. Mobile Applications Wireframes

- Login:
Pantalla de inicio de sesión que permite al usuario ingresar con correo (usuario) y contraseña; incluye logo, campos para credenciales, botón "Ingresar" y enlace para registrarse.




**Figura N°78**
*Login*

<a href="https://ibb.co/99SpTT6x"><img src="https://i.ibb.co/TBdw886Q/1.png" alt="1" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Registro:
Pantalla de creación de cuenta con campos para nombre, apellido, email y contraseña, junto a un botón "Registrarse" para completar el alta.




**Figura N°79**
*Registro*

<a href="https://ibb.co/4ZK2fzHL"><img src="https://i.ibb.co/xSXYsWNb/2.png" alt="2" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Navegación principal:
Interfaz con barra de navegación inferior que muestra las pestañas principales (Plantas, IoT, Tareas, Perfil) y un área de contenido central que cambia según la pestaña activa.




**Figura N°80**
*Navegación principal*

<a href="https://ibb.co/qMTGy3bs"><img src="https://i.ibb.co/VWfyjcXS/3.png" alt="3" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Mis Plantas (Dashboard):
Vista en cuadrícula de tarjetas de plantas que muestran imagen, nombre y especie; incluye un botón flotante para añadir una nueva planta.




**Figura N°81**
*Mis Plantas (Dashboard)*

<a href="https://ibb.co/d4j5Ykp9"><img src="https://i.ibb.co/hFLmz2d5/4.png" alt="4" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Detalle de Planta:
Pantalla de ficha individual con imagen, especie y un historial de cuidados (p. ej. regada, abonada) presentado como lista de acciones recientes.




**Figura N°82**
*Detalle de Planta*

<a href="https://ibb.co/GQ8Fvzxf"><img src="https://i.ibb.co/9H1G9Q8m/5.png" alt="5" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Añadir Planta:
Formulario sencillo para registrar una nueva planta con campos como nombre y especie y un botón "Guardar Planta" para confirmar el registro.




**Figura N°83**
*Añadir Planta*

<a href="https://ibb.co/WWq6wJvf"><img src="https://i.ibb.co/0j8cSbyr/6.png" alt="6" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Panel IoT:
Panel de telemetría con lecturas en vivo (por ejemplo humedad y temperatura) y controles manuales para actuadores (como bomba o lámpara) con toggles.




**Figura N°84**
*Panel IoT*

<a href="https://ibb.co/N6rVQ974"><img src="https://i.ibb.co/nsBgZ7RW/7.png" alt="7" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Tareas / Cuidados:
Lista de tareas de cuidado con casillas de verificación, título de la tarea y fecha programada, que permite marcar tareas como completadas.




**Figura N°85**
*Tareas / Cuidados*

<a href="https://ibb.co/b57tJRNH"><img src="https://i.ibb.co/3mkKzYSf/8.png" alt="8" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Perfil:
Resumen del usuario con avatar, nombre y plan de suscripción, más accesos a opciones como configuración de notificaciones y gestión de suscripción.




**Figura N°86**
*Perfil*

<a href="https://ibb.co/fYPfJm9g"><img src="https://i.ibb.co/hRtb0pc6/9.png" alt="9" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








- Editar Perfil:
Formulario para actualizar datos del usuario (nombre, plan de suscripción) y un botón para guardar los cambios.




**Figura N°87**
*Editar Perfil*

<a href="https://ibb.co/PG98rmD9"><img src="https://i.ibb.co/whw1d0cw/10.png" alt="10" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








<br><br>


### 6.4.2. Applications Wireflow Diagrams

#### 6.4.2.1. Web Applications Wireflow Diagrams

<br><br>

[Enlace del Lucid parte 1](https://lucid.app/lucidchart/84007aa3-229d-41c7-95be-36ba79ede3d5/edit?viewport_loc=-4889%2C-386%2C12110%2C5687%2C0_0&invitationId=inv_454cb49d-3128-4c42-8ea7-98ae9f14da50)
[Enlace del Lucid parte 2](https://lucid.app/lucidchart/705f0f0f-e376-4335-b188-bb234cde86a2/edit?viewport_loc=-7424%2C-5702%2C25532%2C11991%2C0_0&invitationId=inv_bc7d108f-b673-49da-9fd9-06710a5600a1)

<br><br>

- **Wireflow 1: Registrar una nueva planta**

**User Goal:** Como usuario principiante, quiero registrar mi nueva planta para empezar a cuidarla con ayuda de la aplicación.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Este flujo comienza cuando el usuario ingresa a la sección "Mis Plantas" y hace clic en el botón “Agregar Planta”. Se abre un formulario donde debe completar campos como nombre personalizado, especie, fecha de adquisición, subir una foto opcional, y seleccionar si desea recibir recordatorios. Además, puede indicar su nivel de experiencia y activar el monitoreo manual asistido. Una vez completado, pulsa “Añadir” y es redirigido al dashboard con la planta registrada y visible. Este flujo está pensado especialmente para usuarios principiantes que requieren orientación paso a paso.



**Figura N°88**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes1.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 2: Consultar guía de cuidado**

**User Goal:** Como usuario experto, quiero consultar una guía específica para verificar recomendaciones de cuidado avanzado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** El flujo inicia desde la sección “Guías”, donde el usuario visualiza un catálogo de recomendaciones. Filtra por categoría o especie y selecciona una guía específica. Al hacer clic en “Ver guía”, accede a una vista con información detallada, pasos visuales, imágenes y consejos según el tipo de planta. Desde ahí, el usuario puede regresar al catálogo o asociar la guía a una planta registrada. Este flujo está enfocado tanto en principiantes como en expertos que buscan información puntual.



**Figura N°89**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes2.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 3: Ver historial de cuidado**

**User Goal:** Como usuario frecuente, quiero revisar el historial de mi planta para entender cómo ha evolucionado su estado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde “Mis Plantas”, el usuario selecciona una planta específica y accede a su vista detallada. Allí, hace clic en “Ver Historial”, lo que lo dirige a una pantalla donde puede visualizar los registros de cuidado (riego, fertilización, observaciones) ordenados cronológicamente. También accede a un gráfico de humedad que le permite analizar el estado de la planta a lo largo del tiempo. Este flujo está pensado para usuarios que buscan tomar decisiones basadas en datos.



**Figura N°90**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes3.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 4: Consultar recomendaciones por clima**

**User Goal:** Como usuario con poco tiempo, quiero saber si hoy debo regar o proteger mis plantas, según el clima actual.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** En el apartado de "Mis Plantas", cuando el usuario desea consultar recomendaciones basadas en el clima, debe hacer clic sobre una de sus plantas previamente registradas. Luego, en la parte inferior izquierda de la pantalla, se mostrará la temperatura actual junto con sugerencias específicas según las condiciones climáticas del día.



**Figura N°91**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes4.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 5: Configurar mis preferencias y cuenta**

**User Goal:** Como usuario PRO, quiero actualizar mis datos y gestionar mi suscripción.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde el ícono de perfil o el menú lateral, el usuario accede a “Configuración personal”. Aquí puede modificar sus datos (nombre, email), activar o desactivar notificaciones, y gestionar su plan de suscripción. Si decide cambiar de plan, selecciona uno nuevo y confirma. Al guardar los cambios, recibe una notificación y es redirigido a su perfil actualizado. Este flujo aplica tanto a usuarios nuevos como recurrentes.



**Figura N°92**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes5.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 6: Chatear con el bot**


**User Goal:** Como usuario de PlantSync, quiero hacer preguntas rápidas sobre el cuidado o adquisición de mis plantas para obtener respuestas inmediatas sin tener que navegar por todo el sitio.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas


**Flujo:** Este flujo comienza cuando el usuario accede a la opción “Chatbot” desde el menú lateral o directamente desde una tarjeta destacada en el dashboard. Al ingresar, se presenta una interfaz de mensajería con un campo de texto inferior y mensajes de bienvenida del bot. El usuario escribe su consulta, por ejemplo: “¿Cada cuánto debo regar una lavanda?” o “¿Dónde puedo conseguir plantas para interior?”. El bot procesa la pregunta y responde con un mensaje textual y, si corresponde, con enlaces a guías, recomendaciones o catálogos. El usuario puede continuar haciendo más preguntas o cerrar el chat. En caso de ser un usuario PRO o Premium, también podrá acceder a respuestas más detalladas o enlaces externos. Este flujo está pensado para ofrecer una experiencia conversacional ágil que complemente la navegación tradicional, ideal para usuarios que prefieren resolver dudas en tiempo real.



**Figura N°93**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes6.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

#### 6.4.2.2. Mobile Applications Wireflow Diagrams

<br><br>
[Enlace del Miro](https://miro.com/app/board/uXjVHVl1p8U=/?share_link_id=982143810898)
<br><br>

- **Wireflow 1: Conectar o desconectar dispositivo IoT**

**User Goal:** Como usuario de la plataforma, quiero vincular o desvincular mi hardware de monitoreo para habilitar el control automatizado y la lectura de sensores de mi planta.

**User Persona:** Usuarios con interés en la automatización y control de hardware para el cuidado de plantas.

**Flujo:** Este flujo inicia en el panel de la planta seleccionada, donde el usuario accede a la sección de configuración de hardware. Al hacer clic en "Conectar Dispositivo", el sistema vincula el equipo y la interfaz transiciona para mostrar el tablero de telemetría. Esto habilita el acceso en tiempo real a las lecturas de los sensores (humedad, temperatura) y a los controles de los actuadores (sistemas de riego). Si el usuario selecciona "Desconectar", el flujo muestra una confirmación y posteriormente inactiva estos controles manuales y automáticos en la interfaz.



**Figura N°94**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes7.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 2: Ver los cuidados específicos que requiere cada planta**

**User Goal:** Como usuario, quiero consultar los requerimientos técnicos y recomendaciones específicas de mi planta guardada para brindarle el mantenimiento adecuado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas.

**Flujo:** El recorrido comienza en el catálogo principal "Mis Plantas". El usuario hace clic sobre la tarjeta de una especie particular y es redirigido a la vista de detalle. El sistema extrae de la base de datos y despliega en pantalla la información estructurada sobre la planta, mostrando indicadores visuales y de texto sobre la frecuencia ideal de riego, exposición solar necesaria, tipo de sustrato y humedad recomendada.



**Figura N°95**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes8.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 3: Ver mi perfil y editar mi información personal**

**User Goal:** Como usuario, quiero acceder a la configuración de mi cuenta para actualizar mis datos personales y credenciales dentro de la plataforma.

**User Persona:** Todo tipo de usuario registrado en la aplicación.

**Flujo:** La secuencia parte desde el menú principal o barra de navegación lateral, donde el usuario selecciona la opción "Mi Perfil". La interfaz muestra primero los datos en modo de solo lectura. Al pulsar el botón "Editar", se habilita un formulario que permite modificar el nombre, correo electrónico y preferencias. El recorrido finaliza cuando el usuario presiona "Guardar Cambios", momento en el que el sistema valida la información, muestra una alerta de éxito y retorna a la vista actualizada del perfil.



**Figura N°96**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes9.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 4: Registrarse en la plataforma**

**User Goal:** Como nuevo usuario, quiero crear una cuenta en BioPafi para acceder a las herramientas de monitoreo y gestión del cuidado de plantas.

**User Persona:** Personas interesadas en comenzar a utilizar la plataforma por primera vez.

**Flujo:** El proceso abarca desde la landing page o pantalla de inicio de sesión. El usuario selecciona "Registrarse" y es dirigido a un formulario en blanco. Aquí ingresa sus credenciales básicas (nombre, correo electrónico, contraseña y confirmación de contraseña). Tras completar los campos y pulsar "Crear Cuenta", el sistema ejecuta las validaciones de seguridad. Una vez aprobado, el flujo redirige automáticamente al usuario a su nuevo Dashboard principal, completando el onboarding.



**Figura N°97**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes10.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 5: Registrar una nueva planta**

**User Goal:** Como usuario principiante, quiero registrar mi nueva planta para empezar a cuidarla con ayuda de la aplicación.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas.

**Flujo:** Este flujo comienza cuando el usuario ingresa a la sección "Mis Plantas" y hace clic en el botón “Agregar Planta”. Se abre un formulario donde debe completar campos como nombre personalizado, especie, fecha de adquisición, subir una foto opcional, y seleccionar si desea recibir recordatorios. Además, puede indicar su nivel de experiencia y activar el monitoreo manual asistido. Una vez completado, pulsa “Añadir” y es redirigido al dashboard con la planta registrada y visible. Este flujo está pensado especialmente para usuarios principiantes que requieren orientación paso a paso.



**Figura N°98**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes11.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **Wireflow 6: Ver los datos y acceso al historial de cuidados**

**User Goal:** Como usuario, quiero revisar la bitácora de eventos y datos pasados de mi planta para realizar un seguimiento continuo de su salud y mantenimiento.

**User Persona:** Usuarios metódicos o aquellos que utilizan hardware IoT para auditoría de cuidados.

**Flujo:** Partiendo de la vista detallada de una planta, el usuario hace clic en la pestaña "Historial". El flujo ilustra cómo la interfaz cambia para desplegar una línea de tiempo cronológica. En esta pantalla, el usuario puede visualizar y filtrar eventos pasados, tales como registros de riego activados por los actuadores, alertas automáticas emitidas por los sensores ambientales y notas o cuidados manuales que el usuario haya registrado previamente.



**Figura N°99**
*Wireflow*

<p align="center">

  <img src="Images/wireframes/Wireframes12.png" alt="Wireflow" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>


### 6.4.3. Applications Mock-ups

**Criterio de numeración TB2:** se conservan los wireflows en 6.4.2; mock-ups pasa a 6.4.3 y user flows a 6.4.4 para evitar dos secciones 6.4.2. Se mantiene su correspondencia con los apartados exigidos por la rúbrica.

Los mock-ups existentes desarrollan el sistema visual de 6.1: jerarquía tipográfica, tonos botánicos, agrupación de información y acciones reconocibles. La implementación web utiliza **Vue 3 y PrimeVue 4**; el prototipo móvil es un artefacto de diseño y no acredita una app nativa publicada. Los nombres de frameworks alternativos de un enunciado no se incorporan como tecnologías usadas.

La navegación reúne plantas, cuidados, información y perfil; las capacidades emergentes amplían esa organización con salud, asistente y recompensas. La acción principal debe ser visible también sin datos, los formularios conservan entradas ante fallos y las acciones sensibles requieren confirmación. Los estados loading, empty, error y success forman parte del diseño de interacción.

**Criterios de aceptación inclusivos:** comprobar contraste WCAG AA —4,5:1 para texto normal y 3:1 para texto grande—, foco visible, recorrido por teclado, etiquetas de formularios y mensajes que no dependan únicamente del color. Las imágenes de diseño no certifican cumplimiento del DOM implementado. Para internacionalización se requiere cobertura `en_US` / `es_419`, formatos locales de fechas y números y ausencia de mensajes residuales en otro idioma; esa verificación sigue pendiente y no se declara implementada por mostrar dos etiquetas de idioma. Referencia: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

Los siguientes prototipos visuales se han desarrollado a partir de los wireframes documentados anteriormente, reflejando con precisión las interfaces y funcionalidades que los usuarios experimentarán al interactuar con la plataforma. Ambas versiones (web y móvil) se encuentran consolidadas en un único proyecto de Figma para facilitar la coherencia visual y la gestión unificada del diseño.

[Enlace del Figma](https://www.figma.com/design/5cSEKvg4XXUzsXTpOPJySb/PlantSync?node-id=44-4&t=txBRNOk6AKu7kNCJ-1)

<br><br>

<h4> Web Platform <h4>

- Mis Plantas

Vista principal del usuario con el listado de todas sus plantas registradas. Desde aquí puede visualizar el estado general de cada planta, acceder a sus detalles, editarla o añadir una nueva.



**Figura N°100**
*MisPlantas*

<p align="center">

  <img src="Images/mockups/DashBoard_Plantas.png" alt="MisPlantas" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Guías:

Catálogo de recomendaciones organizadas por tema (riego, luz, fertilizante, plagas). Permite a los usuarios consultar guías según sus necesidades o tipo de planta.



**Figura N°101**
*Guías*

<p align="center">

  <img src="Images/mockups/Guias Dashboard MockUp.png" alt="Guías" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Tareas:

Sección tipo calendario que muestra los recordatorios programados para cada planta, incluyendo riegos, fertilización u otras tareas. Ayuda al usuario a organizar su rutina de cuidado permitiendole informar que planta ya cuidó o no.



**Figura N°102**
*Tareas*

<p align="center">

  <img src="Images/mockups/Tareas.png" alt="Tareas" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








**Figura N°103**
*TareasRecordatorio*

<p align="center">

  <img src="Images/mockups/Tareas Recordatorio.png" alt="TareasRecordatorio" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Chatbot:

Vista principal del asistente virtual (RootBot), que permite al usuario iniciar una conversación para resolver dudas rápidas sobre el cuidado de plantas.



**Figura N°104**
*ChatBot*

<p align="center">

  <img src="Images/mockups/chatbot1.png" alt="ChatBot" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Configuración personal

Panel donde el usuario puede actualizar su información personal, configurar notificaciones y gestionar su tipo de suscripción (básico, PRO o premium).



**Figura N°105**
*Configuraciones*

<p align="center">

  <img src="Images/mockups/profile config.png" alt="Configuraciones" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.








**Figura N°106**
*ConfiguracionPLan*

<p align="center">

  <img src="Images/mockups/Eleccion de plan.png" alt="ConfiguracionPLan" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Añadir Planta:

Formulario guiado para registrar una nueva planta. Incluye campos como nombre personalizado, especie, fecha de adquisición y opción para activar notificaciones.



**Figura N°107**
*AddPlanta*

<p align="center">

  <img src="Images/mockups/añadirplanta.png" alt="AddPlanta" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Ver Guía:

Pantalla con el contenido detallado de una guía específica, incluyendo instrucciones paso a paso, imágenes ilustrativas y recomendaciones prácticas.



**Figura N°108**
*ViewGuide*

<p align="center">

  <img src="Images/mockups/guia.png" alt="ViewGuide" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Chateando con ChatBot:

Vista activa de la conversación con el bot. El usuario realiza preguntas relacionadas al cuidado o adquisición de plantas y recibe respuestas contextualizadas.



**Figura N°109**
*ChatBotConversation*

<p align="center">

  <img src="Images/mockups/chatbot2.png" alt="ChatBotConversation" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.





+ Ver Planta:

Pantalla detallada con toda la información de una planta específica, incluyendo foto, especie, historial de cuidado y recomendaciones por clima.



**Figura N°110**
*VerPlanta*

<p align="center">

  <img src="Images/mockups/perfilplanta.png" alt="VerPlanta" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- Ver historial de planta:

Registro cronológico de las acciones realizadas sobre una planta (riego, fertilización, cambios de estado), acompañado de gráficas simples de humedad y evolución.



**Figura N°111**
*Historial*

<p align="center">

  <img src="Images/mockups/historialPlanta.png" alt="Historial" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

<h4> Mobile Application <h4>

A continuación, se presentan los mock-ups diseñados para la aplicación móvil de PlantSync, detallando las interfaces clave con las que interactuará el usuario.


- **Iniciar Sesión:**
Interfaz para que los usuarios ya registrados ingresen a su cuenta utilizando su correo electrónico y contraseña.



**Figura N°112**
*Iniciar Sesión*

<p align="center">

  <img src="Images/mockups/mobile_login.png" alt="Iniciar Sesión" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- **Registro de Usuario:**
Formulario de creación de cuenta donde los nuevos usuarios pueden registrarse ingresando sus datos personales básicos y credenciales.



**Figura N°113**
*Registro de Usuario*

<p align="center">

  <img src="Images/mockups/mobile_registro.png" alt="Registro de Usuario" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- **Mis Plantas (Inicio):**
Pantalla principal (Dashboard) donde el usuario visualiza su colección de plantas registradas, su estado actual y accesos rápidos a las acciones de cuidado.



**Figura N°114**
*Mis Plantas*

<p align="center">

  <img src="Images/mockups/mobile_mis_plantas.png" alt="Mis Plantas" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- **Detalles y Cuidados de la Planta:**
Vista específica de una planta (ej. Monstera Deliciosa) que muestra indicadores vitales detallados como temperatura, humedad, luz requerida y consejos específicos de cuidado.



**Figura N°115**
*Detalles de la Planta*

<p align="center">

  <img src="Images/mockups/mobile_detalles_planta.png" alt="Detalles de la Planta" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.







- **Calendario de Tareas y Recordatorios:**
Vista en formato de agenda donde el usuario puede realizar el seguimiento diario de las actividades pendientes (riego, abono, limpieza) programadas para sus plantas y marcarlas como completadas.



**Figura N°116**
*Calendario de Tareas*

<p align="center">

  <img src="Images/mockups/mobile_calendario.png" alt="Calendario de Tareas" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






- **Búsqueda y Agregar Planta:**
Sección que permite al usuario buscar nuevas plantas en la base de datos mediante una barra de búsqueda para añadirlas a su colección personal.



**Figura N°117**
*Buscar Planta*

<p align="center">

  <img src="Images/mockups/mobile_agregar_planta.png" alt="Buscar Planta" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.







- **Perfil y Ajustes:**
Pantalla de gestión de la cuenta de usuario donde se pueden modificar datos personales, preferencias de notificaciones, seguridad y soporte de la aplicación.



**Figura N°118**
*Perfil y Ajustes*

<p align="center">

  <img src="Images/mockups/mobile_perfil.png" alt="Perfil y Ajustes" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.







<br><br>

### 6.4.4. Applications User Flow Diagrams




**Tabla N°48**
*Applications User Flow Diagrams*

| User Persona / aplicación | User Goal | Happy Path | Unhappy Paths y recuperación |
|---|---|---|---|
| José Avendaño — web | Comenzar el cuidado de su primera planta sin conocimiento previo | Landing → registro → primera planta → tarea → confirmación | Correo inválido: error en campo; lista vacía: CTA; fallo de guardado: conservar datos y revisar lista antes de repetir |
| José Avendaño — móvil, prototipo | Registrar y consultar una planta durante su rutina | Inicio → agregar planta → detalle → calendario | Sin datos: acceso a creación; permiso de cámara rechazado: alternativa de archivo cuando se implemente; campos incompletos: validación |
| Mariana Mendoza — web | Organizar su colección y decidir cuidados con información | Login → planta → historial → tarea → estado actualizado | Sesión vencida: reautenticar; dato antiguo: advertir antigüedad; falla de IA: informar y permitir reintento, sin inventar resultados |
| Mariana Mendoza — móvil, prototipo | Consultar condiciones y controlar cuidados de forma segura | Plantas → detalle → nodo → lectura → propuesta → confirmación | Nodo sin comunicación: no asumir telemetría; orden pendiente: esperar recibo; firma rechazada: permitir cancelar sin perder el resto del recorrido |

**Nota.** Elaboración propia.








Los diagramas existentes que siguen detallan los recorridos de plantas, tareas, perfil y dispositivos. La tabla extiende su lectura con rutas de error para el contrato actual. Las vistas móviles y sus rutas se consideran prototipos hasta contar con implementación y ejecución móvil verificables.

<h4>Web Platform</h4>

[Enlace para acceder al Overflow](https://overflow.io/s/YN9XV7BV)

- **User Flow Diagram 1: Registrar una nueva planta**

**User Goal:** Como usuario principiante, quiero registrar mi nueva planta para empezar a cuidarla con ayuda de la aplicación.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Este flujo comienza cuando el usuario ingresa a la sección "Mis Plantas" y hace clic en el botón “Agregar Planta”. Se abre un formulario donde debe completar campos como nombre personalizado, especie, fecha de adquisición, subir una foto opcional, y seleccionar si desea recibir recordatorios. Además, puede indicar su nivel de experiencia y activar el monitoreo manual asistido. Una vez completado, pulsa “Añadir” y es redirigido al dashboard con la planta registrada y visible. Este flujo está pensado especialmente para usuarios principiantes que requieren orientación paso a paso.



**Figura N°119**
*User Flow Diagram 1*

<p align="center">

  <img src="Images/mockups/addplant.png" alt="User Flow Diagram 1" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **User Flow Diagram 2: Consultar guía de cuidado**

**User Goal:** Como usuario experto, quiero consultar una guía específica para verificar recomendaciones de cuidado avanzado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** El flujo inicia desde la sección “Guías”, donde el usuario visualiza un catálogo de recomendaciones. Filtra por categoría o especie y selecciona una guía específica. Al hacer clic en “Ver guía”, accede a una vista con información detallada, pasos visuales, imágenes y consejos según el tipo de planta. Desde ahí, el usuario puede regresar al catálogo o asociar la guía a una planta registrada. Este flujo está enfocado tanto en principiantes como en expertos que buscan información puntual.



**Figura N°120**
*User Flow Diagram 2*

<p align="center">

  <img src="Images/mockups/consultarguias.png" alt="User Flow Diagram 2" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **User Flow Diagram 3: Ver historial de cuidado**

**User Goal:** Como usuario frecuente, quiero revisar el historial de mi planta para entender cómo ha evolucionado su estado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde “Mis Plantas”, el usuario selecciona una planta específica y accede a su vista detallada. Allí, hace clic en “Ver Historial”, lo que lo dirige a una pantalla donde puede visualizar los registros de cuidado (riego, fertilización, observaciones) ordenados cronológicamente. También accede a un gráfico de humedad que le permite analizar el estado de la planta a lo largo del tiempo. Este flujo está pensado para usuarios que buscan tomar decisiones basadas en datos.



**Figura N°121**
*User Flow Diagram 3*

<p align="center">

  <img src="Images/mockups/verhistorial.png" alt="User Flow Diagram 3" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **User Flow Diagram 4: Consultar recomendaciones por clima**

**User Goal:** Como usuario con poco tiempo, quiero saber si hoy debo regar o proteger mis plantas, según el clima actual.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** En el apartado de "Mis Plantas", cuando el usuario desea consultar recomendaciones basadas en el clima, debe hacer clic sobre una de sus plantas previamente registradas. Luego, en la parte inferior izquierda de la pantalla, se mostrará la temperatura actual junto con sugerencias específicas según las condiciones climáticas del día.



**Figura N°122**
*User Flow Diagram 4*

<p align="center">

  <img src="Images/mockups/consultarclima.png" alt="User Flow Diagram 4" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **User Flow Diagram 5: Configurar mis preferencias y cuenta**

**User Goal:** Como usuario PRO, quiero actualizar mis datos y gestionar mi suscripción.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde el ícono de perfil o el menú lateral, el usuario accede a “Configuración personal”. Aquí puede modificar sus datos (nombre, email), activar o desactivar notificaciones, y gestionar su plan de suscripción. Si decide cambiar de plan, selecciona uno nuevo y confirma. Al guardar los cambios, recibe una notificación y es redirigido a su perfil actualizado. Este flujo aplica tanto a usuarios nuevos como recurrentes.



**Figura N°123**
*User Flow Diagram 5*

<p align="center">

  <img src="Images/mockups/cambiarconfig.png" alt="User Flow Diagram 5" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






<br><br>

- **User Flow Diagram 6: Chatear con el bot**

**User Goal:** Como usuario de PlantSync, quiero hacer preguntas rápidas sobre el cuidado o adquisición de mis plantas para obtener respuestas inmediatas sin tener que navegar por todo el sitio.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Este flujo comienza cuando el usuario accede a la opción “Chatbot” desde el menú lateral o directamente desde una tarjeta destacada en el dashboard. Al ingresar, se presenta una interfaz de mensajería con un campo de texto inferior y mensajes de bienvenida del bot. El usuario escribe su consulta, por ejemplo: “¿Cada cuánto debo regar una lavanda?” o “¿Dónde puedo conseguir plantas para interior?”. El bot procesa la pregunta y responde con un mensaje textual y, si corresponde, con enlaces a guías, recomendaciones o catálogos. El usuario puede continuar haciendo más preguntas o cerrar el chat. En caso de ser un usuario PRO o Premium, también podrá acceder a respuestas más detalladas o enlaces externos. Este flujo está pensado para ofrecer una experiencia conversacional ágil que complemente la navegación tradicional, ideal para usuarios que prefieren resolver dudas en tiempo real.



**Figura N°124**
*User Flow Diagram 6*

<p align="center">

  <img src="Images/mockups/consultarchatbot.png" alt="User Flow Diagram 6" width="1000">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.







<br><br>

<h4>Mobile Application</h4>

[Enlace para acceder al Miro](https://miro.com/welcomeonboard/SjZhVmJpdE1MS09ocG83UnRZaUZCTFB5SHVDY2R3K0pjNjBHNUwzdGZFRUluZDFYV3hMcnRZODBNYkp5YVNMcTFPenNBdEk2M0lqMnZMYkpQTnVENlM2b2hLVHdjMUxrN0VLN3lVWFpacjNON2dMdGNYbFJ2MC8vMkRWejd5M0pzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=787034318997)

---

- **User Flow Diagram 1: Registrar una Nueva Planta**

**User Goal:** Como usuario principiante, quiero registrar mi nueva planta para empezar a cuidarla con ayuda de la aplicación.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Este flujo comienza cuando el usuario toca el botón flotante "+" en la esquina inferior derecha de la sección "Mis Plantas". Se abre un formulario secuencial optimizado para mobile donde ingresa el nombre personalizado de la planta, selecciona la especie de un dropdown, ingresa la fecha de adquisición en formato dd/mm/yyyy, activa o desactiva notificaciones con un toggle, y completa un campo URL para la foto de la planta. El usuario revisa los datos con un deslizamiento vertical y toca el botón verde "Añadir" para confirmar. Inmediatamente es redirigido a la pantalla "Mis Plantas" donde la nueva planta aparece en el grid de tarjetas con su imagen y nombre. Este flujo está optimizado para entrada rápida de datos en pantalla táctil.



**Figura N°125**
*User Flow Diagram 1 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/addplant.png" alt="User Flow Diagram 1 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 2: Ver Detalle de Planta**

**User Goal:** Como usuario, quiero ver la información completa de mi planta incluyendo especie, cuidados y opciones de notificaciones.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde la pantalla "Mis Plantas", el usuario toca una tarjeta de planta específica. Se abre la vista detallada de esa planta mostrando una imagen grande en la parte superior, el nombre de la planta (ej: "Mi Monstera"), la especie científica (ej: "Monstera Deliciosa"), y un ícono de notificaciones activas. Debajo aparece la sección "Sobre esta planta" con descripción general y características. En la sección "Cuidados" se muestran requisitos específicos como luz indirecta, riego cada 1-2 semanas, temperatura de 18-25°C, y humedad alta. Al final hay dos botones: "Notificaciones" (verde) para configurar alertas y "Conectar IoT" (naranja) para vincular un sensor. El usuario puede deslizar hacia atrás para regresar al listado de plantas. Este flujo proporciona información contextual rápida sobre cada planta.



**Figura N°126**
*User Flow Diagram 2 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/plant_detail.png" alt="User Flow Diagram 2 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 3: Consultar Tareas y Notificaciones**

**User Goal:** Como usuario, quiero ver todas mis tareas pendientes de cuidado organizadas por prioridad.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** El usuario toca la pestaña "Tareas" en el menú inferior de la app. Se abre una lista vertical de tarjetas de tareas pendientes, cada una mostrando un icono descriptivo (gota para riego, sol para luz, hoja para fertilización), el tipo de tarea, la planta afectada, cuándo debe realizarse, y un checkbox a la derecha. Las tarjetas tienen fondo oscuro (gris oscuro) con texto claro. En la parte superior derecha aparece un ícono con el número "17" indicando el total de tareas pendientes. El usuario puede deslizar el listado verticalmente para ver todas las tareas, o tocar una tarjeta para ver detalles y confirmar la tarea. Este flujo centraliza todas las acciones de cuidado que el usuario debe realizar en sus plantas.



**Figura N°127**
*User Flow Diagram 3 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/tasks_list.png" alt="User Flow Diagram 3 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 4: Conectar Dispositivo IoT**

**User Goal:** Como usuario avanzado, quiero conectar un sensor IoT a mi planta para monitoreo automático.

**User Persona:** Personas con experiencia en el cuidado de plantas y tecnología

**Flujo:** Desde la vista detallada de una planta, el usuario toca el botón naranja "Conectar IoT". Se abre un modal que pregunta "¿Deseas conectar este dispositivo?" mostrando el tipo de dispositivo disponible: "Arduino Sensor Node". El usuario toca el toggle azul para confirmar la conexión. Una vez activado, el botón cambia de estado (toggle en posición ON) indicando que el dispositivo está siendo vinculado. El sistema comunica la conexión exitosa y el usuario cierra el modal regresando a la vista de detalle de la planta. Este flujo habilita funcionalidades avanzadas de monitoreo con IoT para usuarios tecnológicos.



**Figura N°128**
*User Flow Diagram 4 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/iot_connection.png" alt="User Flow Diagram 4 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 5: Ver Panel IoT y Telemetría en Vivo**

**User Goal:** Como usuario con sensor IoT, quiero ver datos en tiempo real de humedad, temperatura y luz de mi planta.

**User Persona:** Personas con experiencia en tecnología e interesadas en datos precisos

**Flujo:** Después de conectar un dispositivo IoT, el usuario toca el botón "Manejo IoT" (azul) en la vista de la planta. Se abre la pantalla "Panel IoT" con el título "Telemetría en Vivo" mostrando un listado de medidas en tiempo real: Humedad del Suelo (65.5%), Temperatura del Aire (24.3°C), Intensidad de Luz (450 lux), Radiación UVB (3.50 mW/cm²). Debajo aparece una sección "Nutrientes NPK" con valores de Nitrógeno (N), Fósforo (P) y Potasio (K). Al final hay una sección "Control Manual (Actuadores)" con toggles para activar/desactivar Bomba de Agua y Lámpara UV. El usuario puede deslizar verticalmente para ver todos los datos, o deslizar hacia atrás para regresar a la vista anterior. Este flujo proporciona monitoreo detallado para usuarios avanzados.



**Figura N°129**
*User Flow Diagram 5 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/iot_telemetry.png" alt="User Flow Diagram 5 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 6: Gestionar Tareas de Cuidado**

**User Goal:** Como usuario responsable, quiero visualizar y gestionar todas mis tareas de cuidado pendientes de forma centralizada.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** El usuario accede a la pestaña "Tareas" donde visualiza un listado completo de tarjetas de tareas agrupadas cronológicamente. Cada tarjeta muestra un icono de tarea (gota azul para riego, sol naranja para luz, hoja verde para fertilización), una descripción clara (ej: "Regada exitosamente - Hace 2 días-Mi Monstera"), el tiempo transcurrido desde que se generó la tarea, y un checkbox circular a la derecha sin marcar. Las tarjetas tienen fondo gris oscuro con texto blanco. El encabezado muestra "Cuidados" con un ícono de número "17" indicando la cantidad total de tareas. El usuario puede deslizar hacia abajo para ver más tareas, o tocar una tarjeta para abrirla y realizar la acción. Este flujo proporciona una vista unificada de todas las responsabilidades de cuidado.



**Figura N°130**
*User Flow Diagram 6 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/tasks_management.png" alt="User Flow Diagram 6 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 7: Completar y Confirmar Tareas**

**User Goal:** Como usuario, quiero marcar mis tareas como completadas para registrar que realicé el cuidado.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** Desde el listado de tareas, el usuario toca una tarjeta de tarea (ej: "Regada exitosamente"). Se abre un modal de confirmación preguntando "¿Completaste exitosamente regada en Mi Monstera?" con dos opciones: "Cancelar" y "Aceptar" (con toggle azul activado). El usuario toca "Aceptar" para confirmar que completó la acción. El sistema registra la tarea como completada, el modal se cierra, y el checkbox en la tarjeta se marca (pasa de vacío a marcado). Opcionalmente, la tarjeta puede cambiar a un estado visual diferente (atenuado o con check verde) indicando finalización. El usuario es automáticamente devuelto al listado de tareas donde puede confirmar otras acciones pendientes. Este flujo asegura un registro preciso de acciones completadas.



**Figura N°131**
*User Flow Diagram 7 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/task_confirmation.png" alt="User Flow Diagram 7 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

- **User Flow Diagram 8: Editar Perfil y Preferencias**

**User Goal:** Como usuario PRO, quiero actualizar mis datos personales y gestionar mi suscripción.

**User Persona:** Personas con poca y mucha experiencia en el cuidado de plantas

**Flujo:** El usuario toca el ícono de perfil (usuario) en la pestaña "Perfil" del menú inferior. Se abre la pantalla "Mi Perfil" mostrando un avatar circular en la parte superior, una sección "Información de Perfil" con Nombre Completo (ej: "David Perez Garcia") y Email (ej: "david.perez@example.com"), un botón morado "Editar Perfil" y una sección "Plan de Suscripción" mostrando el plan actual (ej: "Plan Actual: BASIC") con un icono de carrito. Al tocar "Editar Perfil", se abre una pantalla con campos editables para Nombres, Apellidos y Correo. El usuario modifica los datos, toca el botón "Guardar Cambios" (verde) y regresa a la pantalla de perfil con los datos actualizados. Este flujo permite personalización y gestión de cuenta en mobile.



**Figura N°132**
*User Flow Diagram 8 Mobile*

<p align="center">

  <img src="Images/mockups/mobile/edit_profile.png" alt="User Flow Diagram 8 - Mobile" width="600">


</p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.






---

<br><br>

## 6.5. Applications Prototyping

**Actualización de alcance TF1 — del prototipo a la implementación.** Los enlaces y capturas de esta sección documentan el diseño de interacción. Al 29/11/2026 existen también un cliente web Vue y un cliente móvil Flutter, cuya implementación se describe en 7.2.2. La app móvil incluye salud de plantas, asistente, dispositivos y medallas; para verificar la billetera abre el cliente web. Sus prototipos no acreditan por sí solos una integración operativa. La landing implementada incorpora secciones de producto, funciones, reseñas, equipo y contacto, cambio de idioma y video del producto; los formularios validan el correo sin persistir suscripciones. Esta distinción permite conservar la evidencia de diseño sin confundirla con capturas de ejecución.

**Ampliación TB2.** Los enlaces Figma existentes permiten recorrer jerarquía, navegación y transiciones. La retroalimentación prevista incluye validación junto al campo, indicador de envío, confirmación de guardado y retorno consistente desde modales. El foco debe volver al control que abrió el diálogo y los mensajes deben poder percibirse sin depender de animación o color. Estas condiciones se validarán en la interfaz ejecutable; Figma no demuestra semántica accesible ni consumo de API.






**Figura N°133**
*Pantalla de diseño web asociada al recorrido de plantas del prototipo*

<p align="center"><img src="Images/mockups/DashBoard_Plantas.png" alt="Pantalla de diseño web asociada al recorrido de plantas del prototipo" width="650"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.

**Figura N°134**
*Pantalla de diseño móvil asociada al recorrido de plantas del prototipo*

<p align="center"><img src="Images/mockups/mobile_mis_plantas.png" alt="Pantalla de diseño móvil asociada al recorrido de plantas del prototipo" width="300"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.












**Video de demostración web — Microsoft Stream:** **[PEGAR ENLACE REAL]**; mostrar registro, creación de planta, tarea y recuperación ante error. **Video de demostración móvil — Microsoft Stream:** **[PEGAR ENLACE REAL]**; mostrar listado, detalle, vinculación y perfil. Los enlaces interactivos se conservan a continuación. El video de entrevistas iniciales no se reutiliza como demostración de prototipo.

Esta sección presenta el prototipo de la aplicación web orientada al cuidado de plantas mediante el uso de tecnología IoT, permitiendo al usuario monitorear y gestionar sus dispositivos desde un entorno más amplio y detallado. Las decisiones de interacción se basan en una arquitectura de información estructurada con un menú lateral persistente que facilita el acceso a módulos como plantas, guías, tareas, chatbot y configuración, así como al control IoT básico (el control total se tiene en la aplicación móvil). La navegación sigue un enfoque jerárquico y consistente con los User Flow Diagrams, permitiendo al usuario desplazarse entre vistas como el registro de plantas, visualización de detalles, historial de datos y control de dispositivos IoT. Asimismo, se integran interacciones como formularios, modales de confirmación y paneles de información que optimizan la gestión de acciones. Los flujos principales contemplan la consulta de información, la automatización de cuidados, la exploración de guías y la asistencia mediante el chatbot, garantizando una experiencia fluida, organizada y alineada con las necesidades del usuario en un entorno de escritorio. Todo esto está conectado con la landing page, a través del botón "Call to Action" que se tiene en el landing.

link del prototipo de la aplicación web: [prototipo web](https://www.figma.com/proto/5cSEKvg4XXUzsXTpOPJySb/PlantSync?node-id=185-4&p=f&t=YaSL2qy6CTbiqSX6-1&scaling=scale-down&content-scaling=fixed&page-id=44%3A4&starting-point-node-id=185%3A4&show-proto-sidebar=1)




**Figura N°135**
*prototype web*

<a href="https://ibb.co/G3Gp6k6G"><img src="https://i.ibb.co/prNw7Z7N/prototype-web.png" alt="prototype-web" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.









Esta sección presenta el prototipo de la aplicación móvil orientada al cuidado de plantas mediante el uso de tecnología IoT, integrando sensores y actuadores para optimizar su mantenimiento. Las decisiones de interacción se basan en una arquitectura de información clara, donde la navegación principal se organiza mediante una barra inferior que permite acceder rápidamente a las vistas de plantas, tareas y perfil. A partir de la pantalla principal, el usuario puede visualizar sus plantas registradas y acceder al detalle de cada una, donde se muestran datos relevantes y opciones para monitoreo y control. Los flujos de interacción contemplan acciones como agregar nuevas plantas, vincular dispositivos IoT, revisar condiciones ambientales y ejecutar tareas automatizadas o manuales. La navegación sigue un enfoque intuitivo y jerárquico, alineado con los User Flow Diagrams, permitiendo transiciones fluidas entre pantallas y asegurando que el usuario pueda gestionar el cuidado de sus plantas de manera eficiente y centralizada.

link del prototipo de la aplicación móvil: [prototipo móvil](https://www.figma.com/proto/5cSEKvg4XXUzsXTpOPJySb/PlantSync?node-id=2088-401&p=f&t=abAPWSt2DZDGdUK0-1&scaling=scale-down&content-scaling=fixed&page-id=44%3A4&starting-point-node-id=2088%3A401&show-proto-sidebar=1)




**Figura N°136**
*prototype*

<a href="https://ibb.co/ddVhZnw"><img src="https://i.ibb.co/8WfhkFL/prototype.png" alt="prototype" border="0"></a>

**Nota.** Imagen incorporada como evidencia visual del proyecto.









## 6.6. IoT Device Design

Esta sección detalla la propuesta de diseño físico y el modelado de los circuitos electrónicos de los dispositivos IoT que conforman la solución de monitoreo botánico. El ecosistema físico actúa como el puente principal (Edge) entre el entorno biológico de la planta y la plataforma digital.

### 6.6.1. Criterios de Diseño Físico e Introducción

El diseño físico del dispositivo IoT se rige bajo los principios de diseño no intrusivo, resistencia ambiental y modularidad. Al tratarse de un hardware que convivirá en entornos húmedos (macetas, jardines de interior), los principales criterios de decisión para el diseño de la carcasa (enclosure) y la disposición de componentes son:

1. **Aislamiento y Protección (IP Rating):** El microcontrolador, los módulos de relé y los componentes electrónicos deben estar protegidos frente a humedad, polvo y posibles salpicaduras. Esto permite reducir riesgos de cortocircuito y garantizar una mayor durabilidad del dispositivo físico.
2. **Disposición Estratégica de Sensores:** En el prototipo Wokwi se emplean sensores ambientales como DHT22, LDR y sensor de gas, los cuales permiten representar variables clave del entorno de la planta, como temperatura, humedad, iluminación y calidad del aire. Para una futura implementación física, estos sensores deberán ubicarse en zonas expuestas al ambiente, evitando obstrucciones que alteren las lecturas.
3. **Mantenibilidad:** El diseño modular debe permitir al usuario final reemplazar fácilmente componentes específicos, como sensores, actuadores o módulos de visualización, sin necesidad de desarmar completamente el núcleo del dispositivo.
4. **Escalabilidad hacia hardware físico real:** El prototipo simulado permite validar la lógica de monitoreo y actuación. En futuras iteraciones, esta base podrá complementarse con sensores físicos especializados, como humedad de suelo o sensores de luz de mayor precisión, manteniendo la arquitectura funcional validada en Wokwi.

### 6.6.2. Relación con la Arquitectura de Información y Guía de Estilos
El diseño físico refleja estrictamente las decisiones tomadas en la Arquitectura de Información (IA) y la Guía de Estilos para IoT Device Physical Interfaces.

+ **Feedback Visual (Physical UI):** La arquitectura de información de la aplicación móvil clasifica las alertas y acciones según variables como humedad, temperatura, iluminación y estado de actuadores. En el prototipo Wokwi, esta retroalimentación se representa mediante dos pantallas LCD 16x2: una dedicada a mostrar métricas ambientales y otra orientada a mostrar el estado de los actuadores.
+ **Interacción Física Complementaria:** Además de la interacción desde la plataforma digital, el prototipo incorpora botones físicos que permiten modificar manualmente el comportamiento de los actuadores. Esta decisión representa una extensión física de los controles digitales propuestos en la aplicación móvil.
+ **Estética Biofílica:** Para una implementación física final, la carcasa del dispositivo deberá adoptar tonos tierra, acabados mate y una estructura compacta que permita integrarse visualmente con el entorno de la maceta, minimizando el impacto visual tecnológico y manteniendo coherencia con la interfaz limpia y natural de las aplicaciones web y móvil.

### 6.6.3. Diseño de Circuito (Hardware Architecture)

El prototipo funcional desarrollado en Wokwi está centralizado en un **ESP32 DevKit V1**, el cual actúa como unidad de procesamiento en el Edge. Esta placa permite integrar conectividad WiFi, lectura de sensores, control de actuadores y comunicación básica con el backend mediante peticiones HTTP.

1. **Unidad de Control Central:**
   + **ESP32 DevKit V1:** Placa base encargada de la lectura cíclica de sensores, ejecución de reglas lógicas locales, control de actuadores, conexión WiFi y comunicación inicial con el backend de PlantSync.

2. **Integración de Sensores (Inputs):**
   + **Sensor DHT22:** Conectado al pin D4. Permite medir temperatura y humedad ambiental, variables utilizadas para evaluar el estado general del entorno de la planta.
   + **Sensor LDR / Fotoresistor:** Conectado al pin D32. Permite estimar el nivel de iluminación del ambiente en un rango porcentual, funcionando como base para el control de la luz artificial simulada.
   + **Sensor de Gas Analógico:** Conectado al pin D34. Permite representar una medición aproximada de calidad del aire o concentración de gases en el entorno. Esta variable se utiliza para activar alertas cuando supera un umbral definido.

3. **Integración de Actuadores (Outputs):**
   + **Relé con LED indicador:** Conectado al pin D5. El relé controla un LED rojo que representa la activación de una lámpara o fuente de iluminación artificial. En una implementación física, este componente puede ser reemplazado por una lámpara real controlada mediante relé.
   + **Servo motor:** Conectado al pin D18. Representa el mecanismo de apertura o cierre de una válvula de riego. En el prototipo Wokwi se emplea como simulación del actuador de riego, sin utilizar una bomba de agua real.
   + **Buzzer:** Conectado al pin D19. Funciona como alarma sonora ante condiciones ambientales críticas, como baja temperatura o mala calidad del aire.

4. **Componentes de Visualización e Interacción:**
   + **LCD 16x2 de sensores:** Conectado mediante I2C con dirección 0x27. Muestra temperatura, humedad, luz y calidad del aire.
   + **LCD 16x2 de actuadores:** Conectado mediante I2C con dirección 0x28. Muestra el estado del buzzer, servo y luz.
   + **Botones físicos:** Conectados a los pines D25, D26 y D27. Permiten cambiar manualmente el estado o modo de funcionamiento del buzzer, servo y luz.

5. **Conectividad:**
   + El prototipo se conecta a la red WiFi virtual de Wokwi y realiza una autenticación HTTP contra el backend de PlantSync. Esta comunicación permite validar la integración inicial entre el dispositivo IoT y la plataforma digital. En esta versión, las métricas se visualizan localmente mediante LCD y monitor serial; el envío persistente de telemetría al backend queda como mejora para futuras iteraciones.

### 6.6.4. Flujos de Interacción del Prototipo

A nivel físico y sistémico, el dispositivo ejecuta flujos de interacción automatizados y manuales basados en eventos generados por sensores, botones y reglas locales.

+ **Flujo 1: Inicialización y conexión del dispositivo**

  **1.** El ESP32 inicia el sistema y establece comunicación serial.

  **2.** El dispositivo se conecta a la red WiFi virtual de Wokwi.

  **3.** Se realiza una petición HTTP de autenticación hacia el backend de PlantSync.

  **4.** Si la autenticación es exitosa, el dispositivo obtiene un token de acceso y consulta el perfil asociado al usuario.

  **5.** Finalmente, se inicializa el sistema local de monitoreo y se activan las pantallas LCD.

+ **Flujo 2: Monitoreo ambiental local**

  **1.** El sensor DHT22 captura la temperatura y humedad ambiental.

  **2.** El sensor LDR mide el nivel de iluminación del entorno.

  **3.** El sensor de gas registra una lectura analógica relacionada con la calidad del aire.

  **4.** El ESP32 procesa los valores obtenidos y los transforma en métricas comprensibles para el usuario.

  **5.** Las métricas se muestran en la pantalla LCD de sensores y también se imprimen en el monitor serial para fines de depuración.

+ **Flujo 3: Control automático del riego simulado**

  **1.** El sistema evalúa la humedad ambiental obtenida por el sensor DHT22.

  **2.** Si el modo del servo se encuentra en automático y la humedad cae por debajo del umbral configurado, el servo se mueve hacia su posición de activación.

  **3.** Esta acción representa la apertura de una válvula o mecanismo de riego.

  **4.** Cuando la humedad vuelve a un rango adecuado, el servo retorna a su posición inicial.

  **5.** El usuario también puede modificar manualmente el modo del servo mediante el botón físico correspondiente.

+ **Flujo 4: Regulación de luz simulada**

  **1.** El sensor LDR mide el nivel de iluminación del entorno.

  **2.** El ESP32 compara la lectura obtenida con el umbral definido en la lógica local.

  **3.** Según el modo configurado, el relé activa o desactiva el LED que representa la lámpara de apoyo lumínico.

  **4.** El usuario puede modificar manualmente el modo de funcionamiento de la luz mediante el botón físico correspondiente.

  **5.** El estado de la luz se muestra en la pantalla LCD de actuadores.

+ **Flujo 5: Alerta por temperatura o calidad de aire**

  **1.** El sistema evalúa la temperatura ambiental y el porcentaje de gas detectado.

  **2.** Si la temperatura es demasiado baja o la calidad del aire supera el umbral establecido, el buzzer se activa.

  **3.** Cuando las condiciones vuelven a un estado aceptable, el buzzer se apaga automáticamente.

  **4.** El usuario puede habilitar o deshabilitar el buzzer mediante el botón físico asignado.

+ **Flujo 6: Control manual mediante botones**

  **1.** El primer botón permite alternar el estado del buzzer.

  **2.** El segundo botón cambia el modo del servo entre encendido, apagado y automático.

  **3.** El tercer botón cambia el modo de la luz entre encendido, apagado y automático.

  **4.** Cada cambio actualiza inmediatamente el comportamiento del sistema y se refleja en las pantallas LCD.


<div style="break-after: page;"></div>

# Capítulo VII: Product Implementation, Validation & Deployment

Este capítulo conserva el avance TB2 del **12 de noviembre de 2026** y lo amplía con la revisión TF1 del **29 de noviembre de 2026**. Para este último corte se contrastaron los repositorios locales de web, backend, móvil y landing. Sprint 1 conserva sus resultados históricos; Sprint 2 documenta el estado actual y las nuevas verificaciones. Se distingue entre implementación en código, ejecución local y comprobación de servicios publicados. Los registros de entrevistas y enlaces de videos incorporados en el informe se conservan como evidencia aportada por el equipo; su contenido audiovisual no se volvió a verificar en esta revisión.

## 7.1. Software Configuration Management

### 7.1.1. Software Development Environment Configuration




**Tabla N°49**
*Software Development Environment Configuration*

| Categoría | Producto | Versión / propósito en PlantSync | Acceso oficial |
|---|---|---|---|
| Project Management | GitHub | Repositorios, revisión de cambios e historial; no se encontró un tablero TB2 publicado en el informe | https://github.com |
| Requirements Management | Markdown / GitHub | Épicas, User Stories, criterios de aceptación y Product Backlog del capítulo III | https://docs.github.com |
| Product Design | Figma | Wireframes, mock-ups y prototipos web/móvil; servicio SaaS | https://www.figma.com |
| Product Design | Miro / Lucidchart / Overflow | Event Storming, diagramas y recorridos enlazados en los capítulos anteriores | https://miro.com / https://www.lucidchart.com / https://overflow.io |
| Software Development | Java / Spring Boot | Java 21, Spring Boot 3.5; API REST y monolito modular | https://adoptium.net / https://spring.io/projects/spring-boot |
| Software Development | Vue / TypeScript / Vite | Vue 3, TypeScript 5 y Vite 5; cliente web | https://vuejs.org / https://www.typescriptlang.org / https://vite.dev |
| Software Development | PrimeVue / Pinia / Vue Router | PrimeVue 4, componentes; estado de sesión y navegación | https://primevue.org / https://pinia.vuejs.org / https://router.vuejs.org |
| Software Development | Node.js / Maven Wrapper | Node.js 22 en despliegue web; ejecución reproducible con wrapper Maven del backend | https://nodejs.org / https://maven.apache.org/wrapper/ |
| Software Development | MySQL / Flyway / H2 | MySQL para persistencia, Flyway para migraciones y H2 para entorno local; no equivalen entre sí para validar migraciones | https://www.mysql.com / https://www.red-gate.com/products/flyway / https://h2database.com |
| Software Development | Python | Simulador IoT HTTP; Python 3.12 en CI | https://www.python.org |
| Software Development | Gemini API / web3j / Solidity | Análisis de imágenes y agente; acceso Ethereum y contrato GreenBadge | https://ai.google.dev / https://www.web3j.io / https://soliditylang.org |
| Software Testing | Vitest / Vue Test Utils | Pruebas de componentes y flujos web | https://vitest.dev / https://test-utils.vuejs.org |
| Software Testing | JUnit / Spring Boot Test / JaCoCo | Pruebas de servicios, integración y cobertura de instrucciones | https://junit.org / https://spring.io/projects/spring-boot / https://www.jacoco.org |
| Software Deployment | GitHub Actions / Docker | Verificación de cambios y empaquetado del servicio | https://github.com/features/actions / https://www.docker.com |
| Software Deployment | Render / Aiven / Netlify | API, base de datos MySQL y aplicación web respectivamente | https://render.com / https://aiven.io / https://www.netlify.com |
| Software Documentation | Markdown / Mermaid / OpenAPI | Informe, arquitectura y contrato REST | https://www.markdownguide.org / https://mermaid.js.org / https://www.openapis.org |

**Nota.** Elaboración propia.








Las versiones exactas de dependencias se toman de `pom.xml`, `package.json` y los archivos de bloqueo de cada repositorio. La presencia de una herramienta en el diseño no acredita una suscripción contratada ni su uso por todos los integrantes.

### 7.1.2. Source Code Management




**Tabla N°50**
*Source Code Management*

| Producto digital | Repositorio / evidencia | Alcance del corte |
|---|---|---|
| Informe | [NaturaTech-report](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-report) | Rama local `develop`; contiene capítulos, imágenes y prototipos |
| Frontend Web | [NaturaTech-web-app](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-app) | Rama local `main`; Vue / TypeScript |
| Backend RESTful API | [NaturaTech-web-service](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-service) | Rama local `main`; Spring Boot y contrato Solidity |
| IoT Edge | [BioDemeter_Plantsync_Edge](https://github.com/BioDemeter-IoT/BioDemeter_Plantsync_Edge) | Repositorio antecedente aportado por el equipo; requiere comprobar compatibilidad con la API vigente |
| IoT Wokwi | [BioDemeter_Plantsync_Wokwi](https://github.com/BioDemeter-IoT/BioDemeter_Plantsync_Wokwi) | Prototipo antecedente; no acredita un dispositivo conectado a Render |
| Landing Page | [NaturaTech-landing-page](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-landing-page) | Actualización TF1: implementación HTML/CSS/JavaScript; referencia de publicación `https://plantsync-landing.netlify.app/` en su README |
| Mobile App | [NaturaTech-mobile-app](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-mobile-app) | Actualización TF1: código Flutter, pruebas y APK debug local del 27/11; no se acredita publicación en tiendas |

**Nota.** Elaboración propia.








**Política de ramas.** Se propone consolidar GitFlow: `main` para versiones publicables, `develop` para integración, `feature/<story>-<description>` para trabajo aislado, `release/<version>` para estabilización y `hotfix/<description>` para correcciones urgentes. El historial del informe sí muestra `main`, `develop`, ramas `feature/*` y merges; no permite afirmar que todos los repositorios ya aplican el flujo completo. Antes de adoptar `release/*` se debe acordar protección de ramas y revisión de pull requests.

**Versionamiento.** Se adopta como criterio de publicación Semantic Versioning 2.0.0: `MAJOR.MINOR.PATCH`; `v1.0.0` será una etiqueta de entrega cuando se cumplan sus criterios, no una etiqueta existente acreditada en este corte. Cambios incompatibles del contrato requieren incremento mayor; capacidades compatibles, menor; correcciones compatibles, parche.

**Mensajes.** Para nuevos commits se establece `<type>(<scope>): <description>` con `feat`, `fix`, `docs`, `test`, `chore`, `refactor` y `build`. Los mensajes históricos se transcriben literalmente, incluso cuando no cumplen la convención. No se reescribe evidencia para aparentar uniformidad. Referencias: [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/), [SemVer](https://semver.org/spec/v2.0.0.html) y [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

### 7.1.3. Source Code Style Guide & Conventions




**Tabla N°51**
*Source Code Style Guide & Conventions*

| Lenguaje / artefacto | Convención de trabajo | Comprobación |
|---|---|---|
| Java | Paquetes en minúsculas; clases `PascalCase`; métodos y campos `camelCase`; nombres de dominio en inglés; controladores delegan en servicios | Compilar con Java 21 y ejecutar Maven `verify`; revisar autorización de recursos en backend |
| TypeScript / Vue | Componentes `PascalCase.vue`; tipos explícitos en contratos; funciones `camelCase`; separar servicios API, estado y presentación | Type checking, Vitest y build Vite; evitar `any` para respuestas del contrato |
| Python | Módulos y funciones `snake_case`; clases `PascalCase`; configuración por entorno; tiempos de espera en comunicaciones | `unittest` del simulador y revisión de errores de red |
| Solidity | Contrato `PascalCase`, funciones `camelCase`; permisos de emisión explícitos y dependencias fijadas | Compilación del contrato; todavía se requiere evidencia de pruebas EVM y despliegue Sepolia |
| SQL / Flyway | Migraciones versionadas; no modificar una migración ya aplicada; cambios de esquema revisables | Pruebas MySQL y validación de esquema; H2 no reemplaza esta comprobación |
| REST / JSON | Recursos en inglés, verbos HTTP semánticos, errores seguros y DTOs explícitos | OpenAPI, pruebas de autorización y consumo desde frontend |
| Gherkin | `Feature`, `Scenario`, `Given`, `When`, `Then` en inglés; un comportamiento observable por escenario | Las especificaciones de 7.2.1.4 son propuestas; falta integrarlas con un runner BDD |

**Nota.** Elaboración propia.








Las convenciones son criterios para revisión; no se declara conformidad automática con una guía externa que no esté configurada como verificador. Las claves, JWT, contraseñas, frases semilla y claves privadas quedan fuera del repositorio y de las capturas del informe.

### 7.1.4. Software Deployment Configuration

El despliegue vigente separa **Netlify → Render → Aiven MySQL**. Spring Boot conserva los contextos IAM, Profiles, PlantProfiles, IoT Management, CareScheduling y PlantGuidance; las capacidades de inteligencia y recompensas se implementan en módulos adicionales dentro del mismo servicio. Esta distribución es un monolito modular, no una evidencia de microservicios desplegados por contexto.

1. Revisar el commit de entrega en GitHub y ejecutar tipos, pruebas y build del frontend; ejecutar `./mvnw verify` en backend y las pruebas MySQL con el perfil correspondiente.
2. Crear o seleccionar MySQL en Aiven. Configurar credenciales y TLS desde el panel privado; verificar conectividad, certificado y migraciones Flyway antes de permitir tráfico de usuarios.
3. Conectar Render al repositorio del Web Service, usar el Dockerfile y la configuración de `render.yaml`. Configurar base de datos, JWT, origen CORS y proveedores como secretos del servicio. No incluir valores secretos en este informe.
4. Desplegar un commit conocido, revisar logs de arranque y migraciones y comprobar salud. `autoDeployTrigger: off` en la configuración revisada impide asumir un despliegue automático de cada push: la publicación debe iniciarse o configurarse expresamente.
5. Conectar Netlify al repositorio web, usar la configuración de `netlify.toml` y fijar `VITE_API_BASE_URL=https://plantsync-backend.onrender.com/api/v1`. Esta URL es pública; las claves Gemini y de emisión Web3 nunca pertenecen a variables `VITE_*`.
6. Confirmar navegación SPA, CORS y registro/login desde Netlify. Ejecutar el recorrido con cuenta nueva y registrar commit, fecha y resultado.
7. Habilitar cada integración después de comprobarla: Gemini con consulta y fotografía botánica; simulador con telemetría y recibo; Sepolia con firma de usuario, contrato y cuenta emisora autorizada.






**Figura N°137**
*Diagrama de despliegue del diseño arquitectónico original*

<p align="center"><img src="Images/cap4/C4/diagram_deploy.png" alt="Diagrama de despliegue del diseño arquitectónico original" width="850"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.


La imagen conserva la arquitectura de diseño del capítulo IV. Sus proveedores y nodos deben contrastarse con la configuración vigente; no es una captura de la consola Render ni acredita despliegue físico. La siguiente vista explicita el entorno implementado y las conexiones aún sujetas a validación:

```mermaid
flowchart LR
  User[Usuario] --> Web[Web App / Netlify]
  Web --> API[Spring Boot / Render]
  API --> DB[(MySQL / Aiven)]
  API -. proveedor por validar .-> AI[Gemini API]
  Sim[Simulador IoT Python] -. HTTP autenticado .-> API
  User -. firma .-> Wallet[Rabby Wallet / Sepolia]
  Wallet -. verificacion .-> API
  API -. emision por validar .-> Chain[GreenBadge / Sepolia]
```

## 7.2. Solution Implementation

### 7.2.1. Sprint 1

Se organiza la evidencia disponible bajo Sprint 1 conforme a la rúbrica TB2. La reconstrucción documental no sustituye un acta de planificación ni demuestra que todo el código se produjo dentro de un intervalo previamente acordado.

#### 7.2.1.1. Sprint Planning 1

**Tabla N°52**
*Sprint Planning 1*

| Campo | Contenido |
|---|---|
| Sprint # | Sprint 1 |
| Date | Corte documental: 12/11/2026. Fecha de reunión: por registrar con el acta |
| Time | Por registrar; no existe horario verificable de la reunión |
| Location | Por registrar: enlace o ubicación de la sesión de planificación |
| Prepared By | Equipo NaturaTech; responsable de acta pendiente de confirmación |
| Attendees | Equipo previsto: Rodrigo Alaya Cabrera, Carlos Andrés Coca Lavado, Jocelyn Damaly Almerco Rojas, Ivan Jeanpierre La Madrid Lozano y Diego Sebastian Zuñiga Murillo. Asistencia efectiva pendiente de acta |
| Sprint 0 Review Summary | El informe previo contiene problema, segmentos, historias, contextos DDD, C4 y prototipos. Esto describe artefactos disponibles, no una ceremonia registrada |
| Sprint 0 Retrospective Summary | Hallazgos para planificación: alinear diseño con implementación, cerrar estados vacíos y separar pruebas locales de integraciones externas. Acuerdos de retrospectiva pendientes de registro |
| Sprint 1 Goal | Criterio propuesto de cierre: completar 5/5 pasos con cuenta nueva —registro, login, planta, tarea y nodo— y conservar evidencia HTTP; validar por separado los tres flujos emergentes antes de declararlos operativos |
| Sprint 1 Velocity | No calculable sin compromiso inicial y aceptación de historias completas |
| Sum of Story Points | Subconjunto de trazabilidad de 7.2.1.2: 32 puntos del Product Backlog; no constituye velocidad ni compromiso histórico |

**Nota.** Elaboración propia.


#### 7.2.1.2. Sprint Backlog 1

Se reutilizan los identificadores y estimaciones del Product Backlog. Los identificadores `TB2-Txx` organizan esta revisión y no se presentan como tickets históricos. No hay horas ni asignaciones individuales verificadas para estas tareas; el autor de un commit no reemplaza un registro de asignación. `Done` solo procede al satisfacer todos los criterios de la historia.

**Figura N°138**
*Product Backlog previo, referencia de priorización*

<p align="center"><img src="Images/cap3/Product_Backlog.png" alt="Product Backlog previo, referencia de priorización" width="850"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.












**Tablero Sprint 1:** pendiente de agregar URL y captura del tablero real. La imagen anterior acredita el Product Backlog previo, no un tablero Sprint 1 actualizado.




**Tabla N°53**
*Sprint Backlog 1*

| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---|---|
| US01 | Visualización de beneficios botánicos en el Landing Page | TB2-T01 | Review landing benefits | Contrastar contenido de 6.3 con publicación real | No registrada | Por confirmar en acta | Diseño disponible; ejecución pendiente |
| US04 | Redirección a plataformas desde el Landing Page | TB2-T02 | Verify entry links | Comprobar CTA web y enlaces móviles existentes | No registrada | Por confirmar en acta | Pendiente de prueba de landing |
| US20 | Selección de idioma | TB2-T03 | Validate locale coverage | Probar `en_US` y `es_419` sin textos residuales | No registrada | Por confirmar en acta | Pendiente de validación |
| US14 | Registrarse en la app | TB2-T04 | Verify registration | Cuenta QA aislada; creación persistida con 201 | No registrada | Por confirmar; commit de integración de Rodrigo Alaya Cabrera | Ejecución HTTP acreditada; aceptación integral pendiente |
| US13 | Inicio sesión de usuario | TB2-T05 | Verify authentication | Login y sesión `/me` con 200 | No registrada | Por confirmar; commit de integración de Rodrigo Alaya Cabrera | Ejecución HTTP acreditada; aceptación integral pendiente |
| US06 | Registro de nueva planta y asignación de especie | TB2-T06 | Complete plant onboarding | CTA, formulario y POST; falta verificar asignación automática de umbrales exigida por la historia | No registrada | Por confirmar; commit de Rodrigo Alaya Cabrera | Parcial |
| US28 | Configuración de tareas | TB2-T07 | Complete care scheduling | Crear cuidado y completar preservando notas | No registrada | Por confirmar; commit de Rodrigo Alaya Cabrera | HTTP y pruebas locales acreditados |
| US02 | Vinculación de dispositivo IoT con la cuenta | TB2-T08 | Link an owned node | Crear nodo asociado; falta flujo con cliente móvil y telemetría de extremo a extremo | No registrada | Por confirmar; commit de integración de Rodrigo Alaya Cabrera | Parcial |
| US11 | Subir fotos de una planta | TB2-T09 | Validate image analysis | Carga asíncrona, historial y error seguro del proveedor | No registrada | Por confirmar; commit de Rodrigo Alaya Cabrera | Bloqueado para resultado real de IA |

**Nota.** Elaboración propia.








Los puntos del subconjunto son 2 + 1 + 3 + 5 + 3 + 5 + 5 + 5 + 3 = **32**. Esta suma proviene del capítulo III y no mide trabajo terminado. Las ampliaciones del agente y Web3 deben vincularse también a sus criterios del backlog antes de cerrar el sprint.

#### 7.2.1.3. Development Evidence for Sprint Review

Los hashes y mensajes siguientes se consultaron directamente con `git log`. Se conserva su escritura original; todos los commits de código listados pertenecen a la rama local `main`. El contenido del informe se consulta en `develop`.




**Tabla N°54**
*Development Evidence for Sprint Review*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| NaturaTech-web-app | main | `9bc0325` | `build: update API base URL to Render deployment` | Sin cuerpo | 2026-11-11 |
| NaturaTech-web-app | main | `0f5f2eb` | `fix: add new bottons in the flow of creation a new plant` | Sin cuerpo | 2026-11-11 |
| NaturaTech-web-app | main | `9be1433` | `doc: Agreggate a new princiapl readme` | Sin cuerpo | 2026-11-12 |
| NaturaTech-web-service | main | `09944af` | `fix: add new rules from deployment in render` | Sin cuerpo | 2026-11-11 |
| NaturaTech-web-service | main | `5a96dfc` | `fix: fix the agent of gemini` | Sin cuerpo | 2026-11-11 |
| NaturaTech-web-service | main | `4078ffb` | `doc: Change a principal readme` | Sin cuerpo | 2026-11-12 |
| NaturaTech-report | develop | `a60165a` | `Merge pull request #26 from 1ASI0728-2620-9077-NaturaTech/main` | `compare` | 2026-11-12 |

**Nota.** Elaboración propia.








Estos commits acreditan cambios versionados; no prueban por sí solos que Render o Netlify hayan publicado exactamente ese SHA ni que una integración externa responda correctamente.

#### 7.2.1.4. Testing Suite Evidence for Sprint Review

El registro técnico del 11/11/2026 informa **99 pruebas frontend aprobadas**, type checking y build correctos. En backend, `mvn verify` finalizó con **88 pruebas ejecutadas y 4 pruebas MySQL omitidas**, y **85,47 % de cobertura de instrucciones** frente a un umbral de 80 %. No se vuelven a presentar esos resultados como una nueva ejecución del 12/11 ni como cobertura de todos los requisitos.


**Tabla N°55**
*Testing Suite Evidence for Sprint Review*

| Nivel | Evidencia en código | Alcance / limitación |
|---|---|---|
| Unit Tests | `GeminiClientTest`, `ChatControllerTest`, `CreatePlantDatesTest`, `UserCommandServiceImplTest` | Errores de proveedor, contratos y lógica; no demuestran respuesta real de Google |
| Integration Tests | `IntegrationSecurityTest`, `IamIntegrationTest`, `ProfilesIntegrationTest`, `SchemaContractTest` | Integración y autorización según el entorno de pruebas |
| MySQL | `MySqlMigrationTest` | Requiere ejecución específica con MySQL/Docker; cuatro pruebas omitidas en el registro citado |
| Rewards | `TelemetryEligibilityTest`, `SepoliaClientTest`, `RewardWorkerTest` | Reglas y adaptadores; no acreditan una transacción real en Sepolia |
| Frontend | Suite Vitest / Vue Test Utils | Modales, errores, onboarding y flujo de firma con proveedor sustituido en pruebas; no sustituye un E2E con Rabby |
| Acceptance Tests | Especificaciones Gherkin siguientes | Propuestas documentales; no se encontraron `.feature` ni Step Definitions ejecutables en el backend revisado |

**Nota.** Elaboración propia.


**Especificación propuesta `registration.feature` — US14 / US13.** Su incorporación como prueba ejecutable requiere un runner BDD y Step Definitions; no se atribuye una clase inexistente.

```gherkin
Feature: User registration and authentication
  As a new plant owner
  I want to create an account and sign in
  So that I can manage my own plants

  Scenario: Register with an unused email
    Given an email that does not belong to an existing account
    And registration data that satisfies the API validation rules
    When I submit the registration request
    Then the API response status should be 201
    And I should be able to sign in with the registered credentials
    And the current user endpoint should return my own profile

  Scenario: Reject invalid credentials
    Given an existing user account
    When I sign in with an incorrect password
    Then access should be denied
    And no authenticated session should be created
    And no password or internal exception should appear in the response
```

**Especificación propuesta `plant-onboarding.feature` — US06.** Relacionada con `CreatePlantDatesTest` y la revisión de autorización; no sustituye la prueba de los umbrales automáticos de US06.

```gherkin
Feature: First plant onboarding
  As an authenticated plant owner
  I want to create my first plant
  So that I can organize its care

  Scenario: Create the first plant from an empty collection
    Given I am authenticated and have no plants
    When I open the first plant creation form
    And I submit valid plant information and a visible watering date
    Then the API response status should be 201
    And the plant should belong to my profile
    And the plant list should display the created plant

  Scenario: Preserve input when the request fails
    Given I have filled in the plant creation form
    When the creation request fails
    Then the form should keep my input
    And it should explain the error without exposing internal details
    And it should allow me to review the collection before retrying
```




**Tabla N°56**
*Testing Suite Evidence for Sprint Review*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| NaturaTech-web-service | main | `5a96dfc` | `fix: fix the agent of gemini` | Sin cuerpo; incluye cambios bajo `src/test` | 2026-11-11 |
| NaturaTech-web-service | main | `09944af` | `fix: add new rules from deployment in render` | Sin cuerpo; incluye cambios bajo `src/test` | 2026-11-11 |

**Nota.** Elaboración propia.








La tabla conserva mensajes `fix:` porque son los reales. No existe un commit `test:` dedicado que deba inventarse para completar la evidencia.

#### 7.2.1.5. Execution Evidence for Sprint Review




**Tabla N°57**
*Execution Evidence for Sprint Review*

| Recorrido | Resultado registrado el 11/11/2026 | Qué falta demostrar |
|---|---|---|
| Registro → login → sesión | HTTP 201 / 200 / 200 | Video continuo en navegador con commit desplegado |
| Crear planta → crear tarea → completar | HTTP 201 / 201 / 200 | Recorrido visual completo y relectura después de nueva sesión |
| Crear y listar nodo | HTTP 201 / 200 | Lectura reciente, recepción de comando y corte por tiempo |
| Asistente | Conversación 201; consulta 502 `GEMINI_UNAVAILABLE` | Respuesta real tras corregir configuración del proveedor |
| Análisis de imagen | 202 seguido de `FAILED / ANALYSIS_PROVIDER_FAILED` | Fotografía botánica válida y resultado interpretado; el archivo usado fue el logo |
| Billetera | Consulta y desafío 200 | Firma Rabby real, rechazo/cambio de cuenta y emisión autorizada |
| Landing, idioma, términos | Diseño e historias disponibles | Publicación identificada, ambos idiomas y enlaces legales efectivos |

**Nota.** Elaboración propia.



**Figura N°139**
*Diseño la app web*

<p align="center"><img src="Images/mockups/DashBoard_Plantas.png" alt="Diseño de referencia de Mis plantas; no es captura de la prueba HTTP" width="700"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.

**Figura N°140**
*Diseño de la app web*

<p align="center"><img src="Images/mockups/Tareas.png" alt="Diseño de referencia de tareas de cuidado" width="700"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.


**Sprint Review — Microsoft Stream:** **[PEGAR AQUÍ EL ENLACE REAL]**. **Fecha, duración y SHA mostrado:** **[COMPLETAR AL PUBLICAR]**. Grabar una cuenta nueva, los estados vacíos, formularios, persistencia, manejo de fallos y estado real de las integraciones. Las imágenes anteriores son artefactos de diseño existentes, no capturas de ejecución de Render.

#### 7.2.1.6. Services Documentation Evidence for Sprint Review

Base pública del contrato: `https://plantsync-backend.onrender.com/api/v1`. Los fragmentos JSON siguientes ilustran campos del contrato y omiten datos personales; no son transcripciones de usuarios reales. Cuando el cuerpo completo no está acreditado se indica expresamente, en lugar de inventar un esquema.

**Tabla N°58**
*Services Documentation Evidence for Sprint Review*

| Endpoint | Verbo HTTP | Descripción / Acción | Parámetros / Request Body | Response de ejemplo (JSON) + HTTP |
|---|---|---|---|---|
| `/plants` | POST | Crear planta propia | `name`, `species`, `acquisitionDate`, `nextWateringDate`, `humidity`, `profileId` | 201; recurso planta, fragmento `{"id":1}` |
| `/tasks` | POST | Programar cuidado | `action`, `scheduledDate`, `plantId`, `profileId`, `humidity`, `notes` | 201; recurso tarea, fragmento `{"id":1}` |
| `/tasks/{id}/complete` | PATCH | Completar cuidado | ID propio; cuerpo vacío permitido | 200; recurso actualizado; consultar esquema completo en OpenAPI |
| `/iot/nodes` | POST | Registrar nodo vinculado | `nodeCode`, `plantId`, `profileId` | 201; nodo creado, fragmento `{"nodeCode":"SIM-001"}` |
| `/iot/nodes/{nodeCode}/link-plant` | PATCH | Vincular nodo existente | `{"plantId":1}` | Recurso actualizado; confirmar código y esquema en OpenAPI de la versión publicada |
| `/agent/conversations` | POST | Crear conversación | Sesión autenticada; sin datos personales arbitrarios | 201 `{"id":"<conversation-id>"}` |
| `/agent/conversations/{id}/messages` | POST | Consultar al agente | `{"content":"How should I care for this plant?","plantId":1}` | Respuesta según contrato; en la prueba registrada: 502, código `GEMINI_UNAVAILABLE` |
| `/plant-analyses` | POST | Enviar fotografía | `multipart/form-data`: parte `image`, `plantId` opcional y cabecera `Idempotency-Key` | 202; `{"id":"<analysis-id>","status":"<initial-status>"}`; consultar después su ID |
| `/plant-analyses/{id}` | GET | Consultar estado | ID propio | 200; estado del análisis, fragmento `{"status":"FAILED"}` en fallo |
| `/wallet/challenges` | POST | Solicitar desafío de firma | `{"address":"<public-address>","chainId":11155111}` | 200; desafío y mensaje a firmar; no enviar claves privadas |
| `/wallet/verify` | POST | Verificar firma | `{"challengeId":"<id>","signature":"<signature>"}` | Resultado de vinculación; pendiente de prueba con billetera real |
| `/capabilities` | GET | Consultar capacidades | Sin cuerpo | 200; fragmento `{"assistant":true,"rewards":false}`; habilitación no implica disponibilidad del proveedor |

**Nota.** Elaboración propia.

**OpenAPI / Swagger UI:** revisar configuración `springdoc` del commit publicado y registrar su URL accesible **[PEGAR URL VERIFICADA]**. No se encontró captura local de Swagger que pueda presentarse como evidencia. **Captura y commit de documentación:** **[AGREGAR DESPUÉS DE VERIFICAR]**. Los commits de 7.2.1.3 identifican la implementación consultada, no una publicación específica de Swagger.

#### 7.2.1.7. Software Deployment Evidence for Sprint Review


**Tabla N°59**
*Software Deployment Evidence for Sprint Review*

| Producto | URL / proveedor | Evidencia disponible | Pendiente para entrega |
|---|---|---|---|
| Web App | https://plantsync-app.netlify.app | URL proporcionada por el equipo y usada en el contrato de integración | Captura Netlify con build, commit y fecha; E2E de navegador |
| API | https://plantsync-backend.onrender.com | Pruebas HTTP registradas el 11/11/2026 | Captura Render con deployment y SHA de la versión revisada |
| Base de datos | Aiven MySQL; conexión privada | Configuración del proyecto y confirmación del equipo | Captura sin credenciales, TLS, migraciones aplicadas y recuperación probada |
| IoT | Simulador externo que consume la API | Código y configuración de simulación | Proceso ejecutándose, lectura reciente y recibos de comandos |
| Web3 | Ethereum Sepolia, chain ID 11155111 | Contrato y adaptador en código; desafío de firma | Dirección del contrato y transacción confirmada verificable |

**Nota.** Elaboración propia.

GitHub Actions verifica código; Netlify construye el cliente desde su repositorio. No se afirma CD automático de Render, ya que la configuración revisada desactiva su disparador. Falta anexar capturas de paneles cloud: las imágenes C4 existentes no las reemplazan. Las variables privadas se documentan por nombre y propósito en los repositorios, nunca por valor.

#### 7.2.1.8. Team Collaboration Insights during Sprint

La revisión identifica a `ALAYA1803` como autor de los commits recientes de frontend y backend, y a Rodrigo Alaya como autor del merge del informe del 12/11. En el historial previo aparecen otros identificadores, incluido `DekayTheOne`; falta confirmar su correspondencia con integrantes antes de atribuirles tareas. El trabajo de diseño, pruebas, comunicación y revisión no puede medirse únicamente por cantidad de commits.


**Tabla N°60**
*Team Collaboration Insights during Sprint*

| Integrante | Evidencia individual TB2 disponible | Complemento requerido |
|---|---|---|
| Rodrigo Alaya Cabrera | Commits recientes de integración, correcciones y documentación; merge del informe | PRs revisados y segmento de exposición con timing |
| Carlos Andrés Coca Lavado | Participación previa descrita en Student Outcome; no se identificó atribución individual TB2 verificable | Cuenta GitHub, cambios y exposición TB2 |
| Jocelyn Damaly Almerco Rojas | Participación previa descrita en Student Outcome; no se identificó atribución individual TB2 verificable | Cuenta GitHub, cambios y exposición TB2 |
| Ivan Jeanpierre La Madrid Lozano | Integrante registrado en portada; falta evidencia individual TB2 | Cuenta GitHub, artefactos y exposición TB2 |
| Diego Sebastian Zuñiga Murillo | Integrante registrado en portada; falta evidencia individual TB2 | Cuenta GitHub, artefactos y exposición TB2 |

**Nota.** Elaboración propia.



















**Figura N°141**
*GitHub Insights histórico del informe, no actualización TB2*

<p align="center"><img src="Images/insights/insight1.png" alt="GitHub Insights histórico del informe, no actualización TB2" width="650"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.


La captura corresponde a la evidencia histórica ya incluida. Para TB2 se debe agregar un corte de Contributors/Pulse que muestre el intervalo de semanas 8–12 y los repositorios pertinentes, sin reasignar autorías ni inventar revisiones.

### 7.2.2. Sprint 2

El segundo bloque de implementación consolida la evolución de los productos digitales para TF1. El corte documental es el **29 de noviembre de 2026** y se apoya en los cuatro repositorios locales indicados por el equipo. Los commits permiten identificar cambios posteriores a TB2; no permiten reconstruir por sí solos reuniones, horas trabajadas, asignaciones ni aceptación de historias completas.

#### 7.2.2.1. Sprint Planning 2

**Tabla N°61**
*Sprint Planning 2*

| Campo | Registro sustentado |
|---|---|
| Sprint | Sprint 2 — consolidación para TF1 |
| Base de revisión | Informe TB2 y código actual de web, backend, móvil y landing |
| Objetivo del bloque documentado | Consolidar el acceso al jardín y a los cuidados, ampliar los clientes de las capacidades de IA, IoT y recompensas y actualizar la presentación pública del producto. Este objetivo describe el trabajo observado; no sustituye un acta de compromiso inicial. |
| Cambios identificados | Ajustes de contratos y fechas, actualización del dashboard web, adaptación móvil al backend e incorporación del video del producto en la landing |
| Referencia temporal | Cambios versionados del 24 al 29/11/2026 y revisión documental del 29/11/2026; las fechas oficiales de inicio y fin del sprint requieren el acta del equipo |
| Reunión, participantes y acuerdos | No se dispone de un acta verificable en los archivos revisados |
| Velocidad y horas | No calculables sin compromiso inicial, registro de esfuerzo y aceptación de historias |

**Nota.** Elaboración propia.


#### 7.2.2.2. Sprint Backlog 2

La siguiente tabla organiza el trabajo observado para su revisión. Los identificadores `TF-Dxx` se crean como referencias documentales; no representan tickets históricos. No se asignan horas ni responsables que no estén registrados. Las capacidades emergentes se describen por su evidencia técnica y no se declaran aceptadas únicamente por existir una pantalla.

**Tabla N°62**
*Sprint Backlog 2*

| Referencia | Producto / trabajo | Relación con requisitos | Resultado observable al corte |
|---|---|---|---|
| TF-D01 | Dashboard y navegación web | Gestión de plantas, tareas y acceso a funcionalidades | Componentes Vue y rutas actualizados; suite frontend, tipos y build aprobados el 29/11 |
| TF-D02 | Contratos de fechas y compatibilidad | Registro y edición de información de plantas | Commits backend y frontend del 24/11; corresponde comprobar el mismo contrato en cada cliente |
| TF-D03 | Cliente móvil compartido | Acceso personal, jardín, cuidados y dispositivos | Implementación Flutter con BLoC, repositorios y Dio; configuración de la API común |
| TF-D04 | Salud y asistente móvil | Análisis de fotografías y orientación por planta | Carga multipart, historial, conversación, confirmación/cancelación y consulta de estados en `WorkspaceApi` |
| TF-D05 | Recompensas entre web y móvil | Seguimiento de retos y billetera | Rabby en web; Flutter consulta estado y abre la web para la verificación de billetera |
| TF-D06 | Landing y comunicación del producto | Presentación de beneficios y acceso a la plataforma | HTML/CSS/JavaScript, selector de idioma, formularios de validación e iframe del video del producto |
| TF-D07 | Documentación de cierre | Sustento técnico y requerimiento docente | Sprint 2 y tecnologías emergentes documentados; propuesta obligatoria de n8n en 4.1.1 |

**Nota.** Elaboración propia.


#### 7.2.2.3. Development Evidence for Sprint Review

Se transcriben hashes, fechas y mensajes del historial local. El identificador de autor registrado para estos commits es `ALAYA1803`; no se utiliza ese dato para atribuir todo el trabajo del producto ni para inferir aportes de otros integrantes.

**Tabla N°63**
*Development Evidence for Sprint Review*

| Repositorio | Commit | Fecha | Mensaje registrado | Evidencia asociada |
|---|---|---|---|---|
| NaturaTech-web-service | `cad20bc` | 24/11/2026 | `fix: correct form of date for frontend conection` | Ajuste de contrato de fechas |
| NaturaTech-web-service | `28284fd` | 24/11/2026 | `fix: deploy a correction of gas` | Cambio relativo a la integración blockchain; el mensaje no prueba un despliegue |
| NaturaTech-web-service | `f645717` | 29/11/2026 | `fix: correct documentation of princiapl readme` | Documentación del backend |
| NaturaTech-web-app | `55fa632` | 24/11/2026 | `fix: add new design form backend` | Adaptación del cliente web |
| NaturaTech-web-app | `98054a3` | 27/11/2026 | `feature: add new dashboard` | Actualización del dashboard |
| NaturaTech-mobile-app | `dada009` | 27/11/2026 | `fix: correct design and links for a new backend and new funtions` | Adaptación visual, enlaces e integraciones móviles |
| NaturaTech-landing-page | `123e03c` | 29/11/2026 | `chore: add new video about the product` | Incorporación del video del producto |

**Nota.** Elaboración propia.


Las rutas de código y los repositorios del anexo A permiten localizar los artefactos. La revisión respeta los mensajes originales, aunque algunos no sigan la convención propuesta en 7.1.2.

#### 7.2.2.4. Testing Suite Evidence for Sprint Review

**Tabla N°64**
*Testing Suite Evidence for Sprint Review*

| Producto / nivel | Evidencia | Resultado y límite |
|---|---|---|
| Web — ejecución del 29/11/2026 | `npm.cmd test` | **108 pruebas aprobadas en 12 archivos**. Se observaron advertencias de resolución de `router-link` en montajes de pruebas; no causaron fallos. El resultado no equivale a navegación E2E ni a conectividad real con proveedores. |
| Web — ejecución del 29/11/2026 | `npm.cmd run type-check` | Finalización correcta de `vue-tsc --noEmit` |
| Web — ejecución del 29/11/2026 | `npm.cmd run build` | Build Vite correcto; **297 módulos transformados** |
| Backend — ejecución del 29/11/2026 | `.\mvnw.cmd verify` y reportes Surefire/JaCoCo | BUILD SUCCESS; 106 casos reportados, 0 fallos, 0 errores y 5 omitidos. Cobertura de instrucciones: 5084 cubiertas de 5885, **86,39 %**; control de cobertura aprobado. Los casos omitidos no se presentan como aprobados. |
| Contrato — ejecución del 29/11/2026 | `npm.cmd test` en `contracts/`; `test/green-badge.test.cjs` | **1 prueba aprobada**, con despliegue EVM local, roles, emisión, duplicados, pausa y transferencias. No corresponde a una transacción en Sepolia. |
| Simulador IoT — ejecución del 29/11/2026 | `python -m unittest discover -s simulator -v` | **5 pruebas aprobadas**: corte ante fallo de red del recibo, deduplicación sin prolongar activación, preparación de configuración, rechazo de comandos vencidos/sin límites y recuperación tras reinicio sin repetir ejecución. |
| Móvil — ejecución del 29/11/2026 | `flutter test`, invocando el SDK configurado en package_config.json | **10 pruebas aprobadas**. Verifican los casos de workspace y widgets definidos en la suite; no equivalen a una prueba en teléfono o con proveedores reales. |
| Landing — inspección estática | `index.html` y `script.js` | Se verificó la presencia de validación de correo, cambio de idioma, enlace a la web e iframe del producto. No se realizó una evaluación visual ni una prueba de recepción de correos. |

**Nota.** Elaboración propia.


No se recalcula cobertura global mezclando estos resultados. Las pruebas del navegador, del backend, de Flutter y del contrato verifican unidades distintas; su suma no expresa un porcentaje de funcionalidades completadas.

Los cinco casos omitidos por Maven corresponden a cuatro pruebas de `MySqlMigrationTest` que requieren la propiedad `mysql.it` y una prueba `SepoliaLiveSmokeTest` que requiere `sepolia.live`. No se activaron estas integraciones durante esta revisión: el resultado no se utiliza como evidencia de migraciones sobre MySQL real ni de emisión en Sepolia. Las pruebas de contrato y simulador recién citadas se ejecutaron localmente y por separado.

#### 7.2.2.5. Execution Evidence for Sprint Review

La evidencia de este corte incluye pruebas y compilación web, Maven verify con control de cobertura, diez pruebas Flutter, inspección del código de los cuatro productos y un APK de desarrollo existente. No se inició una sesión autenticada en producción ni se realizaron acciones sobre dispositivos o billeteras de usuarios durante esta revisión.

**Tabla N°65**
*Execution Evidence for Sprint Review*

| Flujo | Recorrido implementado | Evidencia revisada y alcance |
|---|---|---|
| Jardín web | Acceso → listado → alta de planta → cuidados y dispositivos | Páginas Vue, servicios API y pruebas de flujos; la demo `/preview/*` conserva datos simulados y debe identificarse como tal |
| Salud móvil | Selección de fotografía → envío → consulta del análisis → historial | `plant_health_page.dart` y `WorkspaceApi.submitImage`; validación de JPG/PNG/WebP y tamaño máximo de 10 MB en el cliente |
| Asistente móvil | Contexto de planta → mensaje → revisión de propuesta → confirmación o cancelación | `chatbot_page.dart` y operaciones del workspace; no se omite la confirmación para acciones |
| Dispositivos | Listado → registro/vinculación → consulta de sensores y comandos | `devices_page.dart`, funciones IoT y API; el nodo necesita una fuente activa de telemetría |
| Medallas móvil | Consulta de billetera y retos → apertura de web para firma → actualización al regresar | `green_rewards_page.dart`; las emisiones `SUBMITTED` se consultan cada 15 segundos sin reenviar la reclamación |
| Landing | Navegación por secciones → interacción con formulario → acceso a PlantSync | El formulario intercepta `submit`, valida formato y muestra un enlace a la web. No contiene envío HTTP de la suscripción. |

**Nota.** Elaboración propia.


El archivo `build/app/outputs/flutter-apk/app-debug.apk` existe en el proyecto móvil: **188 407 708 bytes**, con modificación registrada el **27/11/2026**. Su existencia acredita un artefacto de desarrollo disponible; no una instalación comprobada en teléfono, una firma de distribución ni publicación en tiendas.

#### 7.2.2.6. Services Documentation Evidence for Sprint Review

La API común concentra las reglas utilizadas por web y móvil. La documentación del backend incluye README, `docs/contrato-integracion-vigente.md`, `docs/configuracion-y-despliegue.md` y `docs/migraciones-mysql.md`. Swagger UI y OpenAPI son los puntos de consulta del contrato publicado; debe contrastarse su versión con el commit que se demuestre.

**Tabla N°66**
*Services Documentation Evidence for Sprint Review*

| Capacidad | Ruta / operación revisada | Cliente y responsabilidad |
|---|---|---|
| Capacidades | `GET /api/v1/capabilities` | Indica las capacidades configuradas; no certifica disponibilidad efectiva de cada proveedor |
| Tareas pendientes | `GET /api/v1/tasks/pending?plantId={id}` | Consulta autorizada por planta; base funcional de la propuesta de recordatorios con n8n |
| Fotografías | `POST /api/v1/plant-analyses` y `GET /api/v1/plant-analyses/{id}` | Envío multipart con clave de idempotencia y seguimiento del trabajo |
| Conversaciones | `POST /api/v1/agent/conversations` y `POST /api/v1/agent/conversations/{id}/messages` | Consulta con contexto de planta |
| Propuestas | `POST /api/v1/actuator-command-proposals/{id}/confirm` o `/cancel` | Decisión explícita antes de tramitar la acción |
| Comandos | `GET /api/v1/actuator-commands/{id}` | Seguimiento del estado; consultar no supone ejecución |
| Billetera | `GET /api/v1/wallet` | Consulta de la vinculación; la firma Rabby se realiza desde la web |
| Recompensas | `POST /api/v1/rewards` y `POST /api/v1/rewards/{id}/claim` | Inscripción y reclamación sujetas a autorización, elegibilidad y configuración |

**Nota.** Elaboración propia.


Estas rutas se contrastaron con el código y el consumidor móvil. La inspección no sustituye una prueba HTTP autenticada contra el entorno publicado.

#### 7.2.2.7. Software Deployment Evidence for Sprint Review

**Tabla N°67**
*Software Deployment Evidence for Sprint Review*

| Producto | Configuración / artefacto | Estado que puede sostenerse |
|---|---|---|
| Web | `netlify.toml`; referencia `https://plantsync-app.netlify.app/` | Configuración de publicación y build local comprobado; no se verificó el SHA servido por Netlify |
| Backend | Dockerfile y `render.yaml`; referencia `https://plantsync-backend.onrender.com/` | Configuración para Render y persistencia MySQL; no se ejecutó un nuevo despliegue en esta revisión |
| Base de datos | Perfil Render, Flyway y configuración para MySQL/Aiven | Persistencia y migraciones descritas en el repositorio; no se inspeccionó la consola cloud ni se modificaron datos |
| Landing | HTML, CSS y JavaScript; referencia `https://plantsync-landing.netlify.app/` en su README | Sitio implementado en el repositorio; URL y commit publicados requieren comprobación de entrega |
| Móvil | APK debug del 27/11/2026 y URL API definida con `API_BASE_URL` | Artefacto Android de desarrollo disponible; publicación en tiendas e instalación en dispositivo no acreditadas |
| IA, IoT y Web3 | Adaptadores, simulador, contrato y opciones de configuración | Implementación en código; cada integración requiere evidencia propia para declararse operativa en el entorno final |

**Nota.** Elaboración propia.


La revisión documental no realizó push, despliegues ni emisión de transacciones. Para acreditar la versión final deben adjuntarse el commit desplegado y capturas o grabaciones del recorrido en cada producto, conservando las condiciones reales de habilitación de sus integraciones.

#### 7.2.2.8. Team Collaboration Insights during Sprint

La organización de GitHub contiene repositorios diferenciados para informe, web, servicio, móvil y landing. El historial local permite seguir la evolución entre productos: los cambios del 24/11 actualizan contratos y cliente web; los del 27/11 incorporan dashboard y adaptación móvil; los del 29/11 actualizan documentación y video. Esta secuencia aporta trazabilidad técnica de la integración.

Los commits seleccionados registran el autor `ALAYA1803`. No se dispone en esta revisión de un acta de reparto, revisiones de pull requests ni analíticos actualizados que permitan describir la contribución de cada integrante a Sprint 2. Esa información debe incorporarse desde registros reales y guardar coherencia con Student Outcome y Participant Performance Report. No se infieren reuniones o revisiones entre pares a partir de la existencia de merges.

## 7.3. Validation Interviews

**Estado al corte TF1:** esta sección contiene preguntas de validación y registros de entrevistas aportados por el equipo para web y móvil, con enlaces y capturas. La revisión del 29/11 no reprodujo las grabaciones ni midió tiempos de ejecución; por ello, los resúmenes se conservan como registros del equipo y no se convierten en tasas de éxito, puntuaciones o conclusiones cuantitativas nuevas. La evaluación heurística de 7.3.3 conserva su alcance documental TB2; no equivale a un análisis consolidado de todas las entrevistas posteriores.

### 7.3.1. Diseño de Entrevistas

**Preguntas para entrevistas del frontend web**

Preguntas para personas con experiencia en el cuidado de plantas en el hogar:

1.	¿Qué funcionalidades del dashboard (tanto en la versión web como en la móvil) consideras más valiosas para el monitoreo de tus plantas?
2.	¿Te resultó intuitivo el proceso para conectar/vincular el dispositivo IoT de humedad y temperatura a una de tus plantas?
3.	Al revisar los datos actuales de humedad y temperatura que reporta la app, ¿consideras que disponer de estos valores exactos te ayuda a tomar mejores decisiones en el cuidado de tus plantas?
4.	¿Te resultó fácil registrar tus plantas en "Mis Plantas" y gestionar sus cuidados específicos desde tu teléfono móvil?
5.	¿Consideras que ver el estado actual de temperatura y humedad en vivo te aporta mayor precisión al planificar tus rutinas en comparación con los métodos tradicionales de observación a ojo?
6.	¿La estructura actual del módulo de tareas te permite organizar de manera eficiente tus flujos de trabajo y el mantenimiento de múltiples plantas a la vez?"
7.	Al interactuar con Rootbot, ¿consideras útil contar con este chatbot de IA integrado como una herramienta de consulta general frente a dudas específicas o problemas complejos con tus plantas?
8.	¿Qué opinas de la experiencia de diseño y fluidez al pasar de la plataforma web a la aplicación móvil? ¿Se complementan bien?
9.	¿Qué herramientas adicionales o automatizaciones basadas en los sensores IoT crees que aportarían mayor valor para usuarios avanzados?
10.	¿Recomendarías esta plataforma híbrida (App + IoT) a otros cuidadores con experiencia? ¿Qué los motivaría a usarla?


Preguntas para personas con poca experiencia o iniciantes en el cuidado de plantas en el hogar:

1.	Al usar la app en la versión web y móvil por primera vez, ¿Qué tan clara te resultó su función principal?
2.	¿Qué te pareció el proceso para registrar una planta en “Mis Plantas” desde tu celular? ¿Fue fácil de seguir?
3.	¿Cómo describirías la experiencia visual de conectar el dispositivo IoT dentro de la aplicación? ¿Te pareció un proceso guiado y sencillo?
4.	Al revisar los datos actuales de humedad y temperatura que reporta la app, ¿consideras que disponer de estos valores exactos te ayuda a tomar mejores decisiones en el cuidado de tus plantas?
5.	¿La sección de tareas te ayuda a organizarte mejor sabiendo que puedes consultar los niveles de humedad del sensor antes de decidir si es momento de regar?
6.	¿Qué te pareció Rootbot como un chatbot diseñado para responder preguntas sobre tus plantas? ¿Te dio confianza su forma de interactuar?
7.	¿Consideras que el diseño del dashboard (tanto en web como en móvil) te permite encontrar de forma rápida y clara los datos actuales de tus sensores de humedad y temperatura?
8.	¿Crees que el diseño del dashboard (en móvil y web) te permitió encontrar el estado de tus plantas rápidamente?
9.	¿ ¿Qué herramientas adicionales o automatizaciones basadas en los sensores IoT crees que te  aportarían mayor valor
10.	 ¿Qué cambiarías o mejorarías en la forma de mostrar los datos del sensor o en la navegación general de la app para que sea aún más fácil de usar por alguien que recién empieza?

**Preguntas para entrevistas de la aplicación móvil con el iot**

Preguntas para personas con experiencia en el cuidado de plantas en el hogar:

1. ¿Cuántas plantas tienes actualmente y de qué especies?
2. ¿Cómo monitoreas actualmente sus condiciones ambientales?
3. ¿Has usado sensores o sistemas de automatización antes? ¿Cuáles?
4. ¿Te parece adecuado poder definir umbrales específicos de temperatura, humedad y luz mínima por cada planta, en lugar de usar valores genéricos?
5. ¿La opción de registrar manualmente cuidados como poda o fertilización y tener un historial cronológico te sería útil para análisis a largo plazo?
6. ¿Consideras valioso poder ver el nivel de humedad configurado (alto, medio o bajo) con la frecuencia de riego calculada automáticamente, o preferirías definir los días exactos tú mismo?
7. ¿Qué opinas de poder visualizar en tiempo real temperatura, humedad, calidad del aire y luminosidad desde el celular?
8. ¿El control de actuadores con modo automático (según umbrales por planta) y manual te da la flexibilidad que buscas? ¿Agregarías algún modo adicional?
9. ¿Te parece útil que el dispositivo tenga una pantalla LCD física para leer métricas sin abrir la app, y botones para cambiar modos localmente?
10. ¿Qué funcionalidad añadirías para llevar el monitoreo a un nivel más profesional?
11. ¿Recomendarías PlantSync a otros aficionados avanzados? ¿Por qué?

Preguntas para personas con poca experiencia o iniciantes en el cuidado de plantas en el hogar:

1. ¿Hace cuánto empezaste a interesarte por las plantas?
2. ¿Has perdido alguna planta por falta de cuidados? ¿Qué crees que falló?
3. ¿Usas recordatorios o aplicaciones actualmente para cuidar tus plantas?
4. ¿Te parece útil que al registrar una planta solo tengas que elegir entre "riego alto, medio o bajo" y el sistema te diga cada cuántos días regarla?
5. ¿Crees que tener una lista de tareas con fechas te ayudaría a no olvidar los cuidados?
6. Si tuvieras una duda sobre tu planta, ¿preferirías preguntarle a un chatbot o buscar en internet?
7. ¿Te gustaría ver en tu celular, sin moverte de donde estás, la temperatura y humedad que tiene tu planta en tiempo real?
8. ¿Prefieres que el riego y la luz UV se activen solos según lo que necesite tu planta, o te gusta tener el control manual?
9. ¿Una alerta sonora en el dispositivo cuando algo anda mal te daría más tranquilidad?
10. ¿Qué fue lo que más te gustó de la aplicación?
11. ¿Hay algo que te pareció complicado o confuso?
12. ¿La recomendarías a alguien que está empezando como tú?


### 7.3.2. Registro de Entrevistas

<h2>Frontend web</h2>

<h3>Expertos cuidadores de plantas</h3>

<br>

**Tabla N°68**
*Expertos cuidadores de plantas: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Pedro vargas</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>24 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>San Miguel</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>00:03 - 17:25</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjozLCJ0aW1lc3RhbXBlZExpbmtSZWZlcnJlckluZm8iOnsic2NlbmFyaW8iOiJDaGFwdGVyU2hhcmUiLCJhZGRpdGlvbmFsSW5mbyI6eyJpc1NoYXJlZENoYXB0ZXJBdXRvIjpmYWxzZX19fSwicmVmZXJyYWxJbmZvIjp7InJlZmVycmFsQXBwIjoiU3RyZWFtV2ViQXBwIiwicmVmZXJyYWxWaWV3IjoiU2hhcmVDaGFwdGVyTGluayIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=zT4Y3f" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjozLCJ0aW1lc3RhbXBlZExpbmtSZWZlcnJlckluZm8iOnsic2NlbmFyaW8iOiJDaGFwdGVyU2hhcmUiLCJhZGRpdGlvbmFsSW5mbyI6eyJpc1NoYXJlZENoYXB0ZXJBdXRvIjpmYWxzZX19fSwicmVmZXJyYWxJbmZvIjp7InJlZmVycmFsQXBwIjoiU3RyZWFtV2ViQXBwIiwicmVmZXJyYWxWaWV3IjoiU2hhcmVDaGFwdGVyTGluayIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=zT4Y3f</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
       Pedro Vargas destacó que la funcionalidad más valiosa de la plataforma es el sistema de tareas y recordatorios, ya que facilita el seguimiento del cuidado de las plantas y evita olvidar actividades importantes como el riego. Consideró que la integración con dispositivos IoT sería muy útil, especialmente para automatizar procesos cuando el usuario no se encuentra en casa. Asimismo, señaló que los datos de humedad y temperatura pueden aportar valor.Respecto al registro de plantas, lo encontró sencillo e intuitivo. También indicó que la visualización de datos en tiempo real permite tomar decisiones más precisas que los métodos tradicionales de observación.Sobre el chatbot Root, mencionó que no sería una herramienta de uso constante para él, pero sí útil para resolver dudas puntuales y obtener información rápida. Además, consideró que la experiencia entre la aplicación web y móvil es consistente y complementaria, aunque cree que utilizaría con mayor frecuencia la versión móvil por su practicidad. Como mejora, sugirió incorporar sensores capaces de medir la acidez del suelo, ya que considera que este factor es determinante para la salud de muchas plantas. Finalmente, afirmó que recomendaría la plataforma a otros cuidadores, especialmente por la facilidad que brinda para organizar tareas, automatizar procesos y mantener un mejor control del cuidado de las plantas.
    </td>
  </tr>
  <tr>
<td colspan="2">
  <em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>

**Tabla N°69**
*Expertos cuidadores de plantas: Entrevista 2*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 2</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Dione Ostos</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>57 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Puente Piedra</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>17:29 - 26:05</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoxMDQ5LCJ0aW1lc3RhbXBlZExpbmtSZWZlcnJlckluZm8iOnsic2NlbmFyaW8iOiJDaGFwdGVyU2hhcmUiLCJhZGRpdGlvbmFsSW5mbyI6eyJpc1NoYXJlZENoYXB0ZXJBdXRvIjpmYWxzZX19fSwicmVmZXJyYWxJbmZvIjp7InJlZmVycmFsQXBwIjoiU3RyZWFtV2ViQXBwIiwicmVmZXJyYWxWaWV3IjoiU2hhcmVDaGFwdGVyTGluayIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=v07aZs" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoxMDQ5LCJ0aW1lc3RhbXBlZExpbmtSZWZlcnJlckluZm8iOnsic2NlbmFyaW8iOiJDaGFwdGVyU2hhcmUiLCJhZGRpdGlvbmFsSW5mbyI6eyJpc1NoYXJlZENoYXB0ZXJBdXRvIjpmYWxzZX19fSwicmVmZXJyYWxJbmZvIjp7InJlZmVycmFsQXBwIjoiU3RyZWFtV2ViQXBwIiwicmVmZXJyYWxWaWV3IjoiU2hhcmVDaGFwdGVyTGluayIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=v07aZs</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
       La sesión con Dione Ostos, cuidadora con amplia experiencia en botánica hogareña, permitió evaluar el impacto de nuestra plataforma híbrida desde una perspectiva mucho más técnica y especializada. La usuaria validó la integración del ecosistema (web, móvil e IoT), destacando su valor para optimizar el mantenimiento avanzado y, sobre todo, para guiar de manera precisa a cuidadores menos experimentados que suelen aprender mediante el ensayo y error. Desde su enfoque experto, Dione resaltó que el monitoreo constante ayuda a cubrir esos vacíos de conocimiento botánico que la mayoría de los aficionados enfrenta en el día a día. En definitiva, su perspectiva confirma que la solución no solo es robusta para satisfacer a usuarios exigentes, sino que posee un alto valor educativo, sirviendo como el puente ideal para quienes buscan profesionalizar el cuidado de sus plantas.
    </td>
  </tr>
  <tr>
<td colspan="2">
  <a href="https://ibb.co/7ty670Tt"><img src="https://i.ibb.co/s93MLXD9/imagen-2026-06-21-184514849.png" alt="Screenshot Entrevista 2 experto" width="1000"></a>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>

<h3>Cuidadores de plantas principiantes</h3>

<br>

**Tabla N°70**
*Cuidadores de plantas principiantes: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Marcelo Barrientos</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>21 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Lima</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>26:05 - 44:32</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoxNTY0LjE2NywidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=1TeXMe" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoxNTY0LjE2NywidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=1TeXMe</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
       En la presente entrevista, se analiza la experiencia de Marcelo, un cuidador de plantas principiante, tras interactuar con nuestra solución orientada al monitoreo botánico. Durante la evaluación, se destacó que, para garantizar una adopción exitosa, la interfaz debe ser altamente intuitiva, facilitando la gestión de perfiles, la personalización de alertas y la lectura clara de datos en el panel de control, apoyándose en integraciones con inteligencia artificial. A pesar de que Marcelo detectó ciertos problemas técnicos puntuales —como inconsistencias en la entrega de notificaciones y fallos menores en el registro de la temperatura—, mantuvo una valoración general muy positiva, concluyendo que la aplicación cuenta con la usabilidad, la arquitectura y la madurez necesarias para adaptarse eficientemente a las rutinas reales de usuarios sin conocimientos técnicos avanzados.
    </td>
  </tr>
  <tr>
<td colspan="2">
  <em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>

**Tabla N°71**
*Cuidadores de plantas principiantes: Entrevista 2*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 2</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Melany Esther</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>22 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Lima</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>44:32 - 57:36</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoyNjcyLjk3MywidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=ILeTlm" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjoyNjcyLjk3MywidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=ILeTlm</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      La entrevistada destacó que la función principal de la aplicación resulta muy clara tanto en su versión web como móvil, resaltando la facilidad para manejar el control de temperatura y humedad de las plantas. Respecto al registro de plantas en "Mis Plantas", lo consideró un proceso sencillo de completar y fácil de localizar dentro de la interfaz. También indicó que la conexión del dispositivo IoT es relativamente simple, ya que el acceso mediante un único botón por planta elimina cualquier complejidad. En cuanto a los datos de humedad y temperatura reportados por la app, afirmó que disponer de estos valores exactos le facilita el control y la toma de mejores decisiones en el cuidado de sus plantas. Sobre la sección de tareas, señaló que no solo le permite organizar el riego consultando los niveles del sensor, sino también gestionar otras actividades relacionadas sin preocuparse por posibles olvidos. Respecto al chatbot, lo valoró de manera muy positiva, destacando que el conoce la información específica de cada planta registrada, lo cual le ayuda a comprender aspectos que desconocía. En relación con el dashboard, confirmó que tanto en web como en móvil permite encontrar de forma rápida y clara los datos de los sensores y el estado de las plantas. Como mejoras, sugirió incorporar un sensor más completo capaz de detectar la calidad de la tierra, así como una pantalla pequeña junto a la planta para realizar un control manual sin depender de la activación automática de los dispositivos. Finalmente, recomendó que los valores ideales para cada tipo de planta se configuren automáticamente al momento del registro, lo cual ahorraría tiempo especialmente a usuarios que recién comienzan.
    </td>
  </tr>
  <tr>
<td colspan="2">
<a href="https://ibb.co/WWNQpz38"><img src="https://i.ibb.co/8DnJ4xBv/cap1.png" alt="cap1" border="0"></a>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>


**Tabla N°72**
*Cuidadores de plantas principiantes: Entrevista 3*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 3</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Yakeli Apaza</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>23 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Lima</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>57:36 - 1:07:52</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjozNDU2LjI1NiwidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=xVoi95" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a500_upc_edu_pe/IQB97cG_P5n5R7_uXGaFymEjAb4SdRB-nZh2xVnPrGtuHks?nav=eyJwbGF5YmFja09wdGlvbnMiOnsic3RhcnRUaW1lSW5TZWNvbmRzIjozNDU2LjI1NiwidGltZXN0YW1wZWRMaW5rUmVmZXJyZXJJbmZvIjp7InNjZW5hcmlvIjoiQ2hhcHRlclNoYXJlIiwiYWRkaXRpb25hbEluZm8iOnsiaXNTaGFyZWRDaGFwdGVyQXV0byI6ZmFsc2V9fX0sInJlZmVycmFsSW5mbyI6eyJyZWZlcnJhbEFwcCI6IlN0cmVhbVdlYkFwcCIsInJlZmVycmFsVmlldyI6IlNoYXJlQ2hhcHRlckxpbmsiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoidmlldyJ9fQ&e=xVoi95</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      La sesión con Yanina, estudiante de ingeniería civil, permitió evaluar la viabilidad de nuestra plataforma de monitoreo botánico en un entorno cotidiano. La usuaria valoró la fluidez de la experiencia tanto en web como en móvil, haciendo hincapié en el control preventivo que ofrecen las métricas de los sensores y el soporte personalizado del asistente virtual. Como puntos de mejora para optimizar la interacción inicial, sugirió simplificar la carga multimedia mediante archivos locales en lugar de enlaces URL, además de incorporar alertas enfocadas en las etapas de fertilización. En definitiva, el feedback valida el enfoque funcional del sistema, demostrando que la interfaz es lo bastante clara y accesible como para integrarse con éxito en las rutinas de personas que no están familiarizadas con la tecnología IoT.
    </td>
  </tr>
  <tr>
<td colspan="2">
<a href="https://ibb.co/rRHpQCsx"><img src="https://i.ibb.co/1tTX0D6r/imagen-2026-06-21-183602562.png" alt="Screenshot Entrevista 3 principante" width="1000"></a>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>

<h2>Aplicación móvil con IoT</h2>

<h3>Expertos cuidadores de plantas</h3>

<br>

**Tabla N°73**
*Expertos cuidadores de plantas: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Dione Ostos</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>57 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Puente Piedra</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>00:00 - 9:16</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211f211_upc_edu_pe/IQDdj2rIV4tjRKQha9Hzly_iAUsO-2S96_A5JO2x6OPwOiA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2CgjkW" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211f211_upc_edu_pe/IQDdj2rIV4tjRKQha9Hzly_iAUsO-2S96_A5JO2x6OPwOiA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2CgjkW</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      La entrevistada menciona tener varios tipos de plantas y resalta que le parece interesante la aplicación. Comenta que ella observa manualmente sus plantas y que no ha usado algún sistemas de automatización antes. Menciona que le parece interesante el poder escoger los parámetros por uno mismo. Le gusta la idea de crear tareas para recordatorios. Le gustaría que dependiendo de la especie se pueda escoger entre el tiempo de riego. Le parecen suficiente las opciones de los actuadores iot. Le gusta la idea de usar botones y ver los LCD para no tener que entrar a la aplicación para controlar el sistema iot. De momento le parece suficiente los sensores implementados en el sistema. Le gustaría seguir probando la aplicación para determinar si recomendaría la aplicación o no.
    </td>
  </tr>
  <tr>
<td colspan="2">
<em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


**Tabla N°74**
*Expertos cuidadores de plantas: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Luz María Jorge</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>54 años</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Comas</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>00:00 - 10:16</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211f211_upc_edu_pe/IQDKP810I2DSRZOu4QmiPgW8AQp7UCebBjU701pv1nBcoLo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=CxYfG2" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211f211_upc_edu_pe/IQDKP810I2DSRZOu4QmiPgW8AQp7UCebBjU701pv1nBcoLo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=CxYfG2</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      La entrevistada menciona haber crecido en un entorno con muchas plantas, por lo que cree tener experiencia en plantas. Comenta que tiene en su colección plantas ornamentales. Menciona revisar manualmente el estado de sus plantas. Dijo no tener experiencia en usar algún sistema de automatización. Le gusta las opciones de automatización que ofrece la aplicación. Le gusta la idea de la implementación de tareas además que le ayudaría a no olvidar los detalles de algunas plantas, exclamó. Apoya la idea de que las opciones de riego sean automáticas y menciona que le gustaría un recordatorio en las fechas de riego. Le parece suficiente las opciones que tienen los actuadores en la aplicación. Le gusta la visualización de estados mediante el LCD para menor complejidad en lectura, y resalta que también le gustaría visualizar los datos a distancia mediante el celular. La entrevistada estaría contenta si se agregase una funcionalidad para saber qué tipo de abono usar con cada planta que tengas. Finalmente, ella sí recomendaría la aplicación con el objetivo moral de ayudar sanar el ecosistema mediante el crecimiento de la vegetación.
    </td>
  </tr>
  <tr>
<td colspan="2">
<em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<h3>Cuidadores de plantas principiantes</h3>
<br>
**Tabla N°75**
*Cuidadores de plantas principiantes: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>José Gutierrez</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>21</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Surco</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>00:00 - 8:33</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221436_upc_edu_pe/IQDv31HCeeCETolJ6NzJTo9LAT2HNVcf3h76lBobvEZaVpw?e=3dvirE&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221436_upc_edu_pe/IQDv31HCeeCETolJ6NzJTo9LAT2HNVcf3h76lBobvEZaVpw?e=3dvirE&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      El entrevistado menciona haber tenido plantas que por mal cuidado han perecido. Él no usó herramientas de automatización, pero le gustaría probarlas. Le gusta la idea de planificación de tareas para no olvidar cuidar su planta. Menciona que la funcionalidad del chatbot le parece suficiente. La telemetría a distancia desde el app móvil le parece una funcionalidad interesante. Le gustaría el riego automático, incluso así, revisaría manualmente sus plantas. No le parece conveniente una alerta de sonido, porque lo considera fastidioso. Exclama que su funcionalidad favorita de la aplicación móvil es el chatbot. Sí recomendaría la aplicación porque cree que ayudaría a otros cuidadores a hacer su vida más fácil.
    </td>
  </tr>
  <tr>
<td colspan="2">
<em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


<br>
**Tabla N°76**
*Cuidadores de plantas principiantes: Entrevista 1*

<table align="center">
  <tr>
    <th colspan="2" style="text-align:center">Entrevista 1</th>
  </tr>
  <tr>
    <td><strong>Entrevistado</strong></td>
    <td>Maria Fernanda Peña</td>
  </tr>
  <tr>
    <td><strong>Edad</strong></td>
    <td>22</td>
  </tr>
  <tr>
    <td><strong>Distrito</strong></td>
    <td>Surco</td>
  </tr>
  <tr>
    <td><strong>Timing</strong></td>
    <td>00:00 - 8:33</td>
  </tr>
  <tr>
    <td><strong>URL</strong></td>
    <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221436_upc_edu_pe/IQCXzZrvhGlfSpUznNZ_ZhV4AU1mutNULVt9hA2fBqRlaKU?e=ZBqRIP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D" target="_blank">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221436_upc_edu_pe/IQCXzZrvhGlfSpUznNZ_ZhV4AU1mutNULVt9hA2fBqRlaKU?e=ZBqRIP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</a></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align:justify">
      Resumen:<br>
      La entrevistada tiene experiencia de 2 años cuidado plantas, aunque menciona haber tenido pérdidas por administrar el cuidado manualmente, tras eso, recalcó que le parecería útil una función de recordatorio. Ella menciona que prefiere buscar información de sus plantas usando un chatbot antes que buscar en páginas en internet. A ella le gustaría observar los datos en tiempo real de lo que sucede con sus plantas a distancia. Sobre los actuadores, tiene preferencia sobre la automatización antes que configuraciones manuales; específicamente sobre la alerta con el buzzer, le gusta la característica pero le gustaría que se usara una voz y no solo un zumbido. Exclama gustarle, de manera general, todas las características de la aplicación. Menciona que la aplicación es sencilla de entender. Finalmente, sí recomendaría la aplicación a personas que tengan problemas con el cuidado de sus plantas.
    </td>
  </tr>
  <tr>
<td colspan="2">
<em>Evidencia audiovisual: consultar el enlace de la entrevista consignado en esta ficha.</em>
    </td>
  </tr>
</table>

**Nota.** Elaboración propia.


**Síntesis cualitativa de los registros de validación.** Los resúmenes aportados convergen en el valor de organizar tareas y consultar orientación. Pedro Vargas destaca recordatorios y propone medir acidez del suelo; Dione Ostos valora la configuración de parámetros y, en el registro móvil, pide seguir probando antes de recomendar. Luz María Jorge solicita orientación sobre abonos. José Gutierrez aprecia el asistente y rechaza alertas sonoras molestas; Maria Fernanda Peña prefiere otra forma de aviso al zumbido. Los comentarios muestran preferencias distintas sobre sonido, por lo que no se deduce una aceptación uniforme de ese canal.

**Tabla N°77**
*Cuidadores de plantas principiantes*

| Hallazgo del registro | Relación con la solución actual | Interpretación para el cierre |
|---|---|---|
| Tareas y recordatorios valorados | Task, calendario móvil y NotificationService | Sustenta la pertinencia de organizar cuidados; no mide reducción real de olvidos |
| Consulta al asistente valorada | Conversación por planta y clientes web/móvil | Apoya mantener orientación dentro del flujo; la utilidad depende de respuestas disponibles y comprensibles |
| Interés por datos a distancia | Nodos y lecturas consultables | Requiere explicar fecha, ausencia de lectura y simulación |
| Solicitudes de pH y orientación de abono | No existe un campo de pH ni un módulo especializado acreditado | Son solicitudes de evolución, no funcionalidades terminadas |
| Preferencias diferentes sobre buzzer | Configuración de actuadores y avisos locales | Justifica control explícito del usuario; no asumir que un sonido conviene a todos |
| Problemas de notificaciones y temperatura reportados en el resumen de Marcelo | Flujos de datos y presentación de estados | Mantener trazabilidad del caso y repetirlo antes de afirmar que quedó resuelto |

**Nota.** Elaboración propia.


Esta síntesis se basa en los textos del informe, no en una nueva reproducción de las grabaciones. La ficha rotulada Yakeli Apaza menciona Yanina en su resumen; se conserva como inconsistencia de identificación de la fuente y sus observaciones no se atribuyen a una persona distinta sin contrastar el video.

### 7.3.3. Evaluaciones según heurísticas

**UX Heuristics & Principles Evaluation — Usability – Inclusive Design – Information Architecture**

**CARRERA:** Ingeniería de Software. **CURSO:** Arquitecturas de Software Emergentes. **SECCIÓN:** 9077. **PROFESOR:** Jara Palacios, Marino Humberto. **AUDITOR:** revisión documental de NaturaTech sobre código y artefactos; no corresponde a una nueva sesión presencial de auditoría. **CLIENTE(S):** revisión documental; los participantes de validación se identifican en 7.3.2.

**SITE o APP A EVALUAR:** PlantSync Web App, sus diseños y la evidencia técnica registrada. **TAREAS A EVALUAR incluidas:** acceso, primera planta, creación de cuidados, vinculación de nodo, recuperación del asistente/análisis y comprensión de requisitos de recompensas. **No incluidas:** evaluación de una app móvil ejecutable, precisión clínica/botánica de IA, hardware físico, treinta días de seguimiento y éxito de una transacción Web3 real.

Esta evaluación conserva los hallazgos técnicos documentados en TB2. La síntesis anterior incorpora los registros de entrevistas disponibles para TF1; no transforma retrospectivamente los hallazgos técnicos en observaciones de participantes. La severidad representa el impacto del problema y su estado se diferencia de una comprobación desplegada.

**ESCALA DE SEVERIDAD**

**Tabla N°78**
*Evaluaciones según heurísticas*

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial o poco frecuente; corrección si hay disponibilidad |
| 2 | Problema menor, superable; prioridad baja para el siguiente release |
| 3 | Problema mayor, frecuente o difícil de resolver; prioridad alta |
| 4 | Problema muy grave que impide continuar; corregir antes del lanzamiento del flujo afectado |

**Nota.** Elaboración propia.


**TABLA RESUMEN**

**Tabla N°79**
*Evaluaciones según heurísticas*

| # | Problema | Escala de severidad | Heurística / Principio violado |
|---|---|---|---|
| H01 | Cuenta nueva sin acceso claro a creación, reportado antes de la corrección de onboarding | 4 | Usability: control y libertad; Information Architecture: usabilidad |
| H02 | El asistente y el análisis no completan su resultado por fallo del proveedor en la prueba registrada | 4 | Usability: recuperación ante errores y visibilidad del estado |
| H03 | Omitir próximo riego provocaba error 500 al crear planta | 3 | Usability: prevención y explicación de errores |
| H04 | Vincular nodo puede interpretarse como tener telemetría activa si no se diferencia su estado | 3 | Information Architecture: claridad; Usability: correspondencia con el mundo real — riesgo por validar |
| H05 | No se cuenta con medición de contraste, teclado y foco de los recorridos completos | Por determinar | Inclusive Design: experiencia comparable — verificación pendiente, no incumplimiento confirmado |

**Nota.** Elaboración propia.


**DESCRIPCIÓN DE PROBLEMAS**

**H01 — Severidad 4.** El usuario había reportado listas vacías sin botones/formularios para crear datos, lo que bloqueaba el inicio. El código actualizado añade CTAs y modales. Referencia de diseño: `Images/mockups/DashBoard_Plantas.png`, presentada en 7.2.1.5; no representa una captura del fallo. **Recomendación y cierre:** grabar con cuenta nueva los accesos “Agregar mi primera planta”, “Vincular nuevo dispositivo” y “Crear tarea”, y demostrar persistencia. Estado: corregido en código, pendiente de validación visual desplegada.

**H02 — Severidad 4.** Se registró `GEMINI_UNAVAILABLE` y un análisis terminado en fallo. La existencia de un formulario de carga no resuelve la interrupción. Referencia conceptual: `Images/mockups/chatbot1.png`. **Recomendación y cierre:** corregir credenciales/configuración, comunicar un error seguro, conservar contexto y ofrecer reintento explícito; comprobar consulta y fotografía real. No hay screenshot del error disponible en `Images/`; debe capturarse durante el Sprint Review.

**H03 — Severidad 3.** La API publicada devolvía 500 al omitir próximo riego; el formulario ahora lo hace visible y el backend tiene una corrección. Referencia de diseño: `Images/mockups/addplant.png`. **Recomendación y cierre:** desplegar la corrección y probar fecha válida, ausencia y formato inválido; devolver validación comprensible y conservar datos.

**H04 — Severidad propuesta 3, pendiente de observación.** Registrar `SIM-001` no inicia el proceso que envía lecturas. Referencia de diseño: `Images/mockups/mobile/iot_connection.png`. **Recomendación:** separar vinculación, última comunicación y antigüedad de lectura; no anunciar una orden como ejecutada antes del recibo. Confirmar esta interpretación con participantes expertos.

**H05 — Sin severidad asignada.** Los diseños no permiten certificar accesibilidad del DOM final. **Recomendación:** medir contraste, navegar solo con teclado, comprobar foco en modales y lectura de errores; registrar criterio WCAG, componente, evidencia y severidad únicamente si se detecta una barrera.

**Figura N°142**
*Referencia de diseño del formulario de planta para evaluar H03*

<p align="center"><img src="Images/mockups/addplant.png" alt="Referencia de diseño del formulario de planta para evaluar H03" width="650"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.


























**Figura N°143**
*Referencia móvil de vinculación IoT para discutir claridad de estados*

<p align="center"><img src="Images/mockups/mobile/iot_connection.png" alt="Referencia móvil de vinculación IoT para discutir claridad de estados" width="300"></p>

**Nota.** Imagen incorporada como evidencia visual del proyecto.


## 7.4. Video About-the-Product

**Actualización TF1 — evidencia en la landing.** `index.html` incorpora el video del producto mediante un iframe de YouTube con ID `5QurqyYYJQ4`, disponible como [Video About-the-Product](https://www.youtube.com/watch?v=5QurqyYYJQ4). Esto acredita su referencia e integración en el código del sitio; en esta revisión no se comprobó reproducción, duración ni cobertura de testimonios. El enlace Microsoft Stream aportado por el equipo se conserva a continuación. No se asignan tiempos ni testimonios sin contrastar la grabación.

El video del producto comunica la propuesta de PlantSync y acompaña los artefactos de implementación. Se conservan los enlaces aportados por el equipo; no se asignan timings ni testimonios que no hayan sido contrastados en el archivo audiovisual.

**Microsoft Stream:** **"https://upcedupe-my.sharepoint.com/:v:/r/personal/u202219481_upc_edu_pe/Documents/VIDEO%20ABOUT%20THE%20PRODUCT%20-%20NATURATECH.mp4?d=w273c141c09274f70a5dda85fb7e3caf9&csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=kZ4H0j"**.


# Conclusiones

PlantSync pasó de una propuesta de cuidado de plantas a un conjunto de productos implementados: landing pública, cliente web, cliente móvil y API REST. Los repositorios contienen los recorridos de autenticación, gestión del jardín, tareas y dispositivos, además de los consumidores y servicios de análisis de imágenes, asistente y recompensas. Esta integración constituye el resultado técnico verificable del proyecto; su grado de operación en cada entorno depende de la versión publicada y de los proveedores habilitados.

La separación del backend por responsabilidades de dominio permite que web y móvil compartan autorización, persistencia y reglas de negocio. El resultado es una aplicación modular Spring Boot, acompañada por clientes Vue y Flutter. Esta distribución evita trasladar a cada interfaz la decisión sobre propiedad de plantas, elegibilidad de recompensas o validez de comandos. Las vistas estructurales y tácticas documentan el código actual; las capturas de modelado y prototipado conservan la evolución previa del diseño.

Las tecnologías emergentes tienen funciones delimitadas: Gemini apoya la orientación a partir de imágenes y conversaciones; IoT relaciona plantas, lecturas y comandos; Web3 representa medallas mediante un contrato inteligente. El simulador y las pruebas locales permiten verificar partes de esos flujos, pero no acreditan condiciones ambientales reales, precisión botánica, continuidad de treinta días ni emisión pública de una medalla. La confirmación del usuario y las validaciones del backend mantienen el control sobre las acciones propuestas por IA.

La revisión del 29/11/2026 ejecutó satisfactoriamente 108 pruebas frontend, comprobó tipos y generó el build web. Maven verify finalizó con 106 casos reportados, cinco omitidos y 86,39 % de cobertura de instrucciones. Las diez pruebas Flutter pasaron y se identificó un APK debug existente. Estos resultados sustentan la construcción y verificación de componentes concretos, sin reemplazar las pruebas autenticadas de extremo a extremo, la instalación en teléfono o la comprobación de integraciones externas.

El apartado 4.1.1 justifica la incorporación futura de n8n para recordatorios de tareas pendientes. La propuesta aprovecha la API y mantiene las reglas en el backend; explicita los contratos de integración, consentimiento y control de envíos aún necesarios. Conforme al requerimiento docente, se presenta como diseño de uso y no como una automatización implementada.

Las vistas estructurales del capítulo IV y el diccionario táctico del capítulo V se alinearon con el código revisado. Para la entrega, la comprobación de los commits efectivamente publicados, los recorridos autenticados y las intervenciones audiovisuales debe apoyarse en los registros originales del equipo. El proyecto permite organizar información y cuidados; comprobar ahorro de recursos, mejora en el estado de las plantas o adherencia de usuarios requiere una evaluación longitudinal que no forma parte de la evidencia técnica disponible.

## Video About-the-Team

**Actualización TF1:** el enlace Stream siguiente fue aportado por el equipo. La landing contiene un espacio de video del equipo cuyo iframe inicia con `about:blank`; la publicación de ese video debe comprobarse por separado de la integración del video del producto. No se atribuyen intervenciones ni duración reales sin contrastar la grabación.

**Microsoft Stream:** **"https://upcedupe-my.sharepoint.com/:v:/r/personal/u202219481_upc_edu_pe/Documents/VIDEO%20ABOUT%20THE%20TEAM%20-%20NATURATECH.mp4?d=w52af4ade7a1b4f47bd02ccf2fee76768&csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=uu0wpk"**.


# Bibliografía

n8n. (s. f.). *Schedule Trigger*. https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/

n8n. (s. f.). *HTTP Request*. https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/

n8n. (s. f.). *Error handling*. https://docs.n8n.io/flow-logic/error-handling/

NaturaTech. (2026). *NaturaTech-mobile-app* [Código fuente]. https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-mobile-app

NaturaTech. (2026). *NaturaTech-landing-page* [Código fuente]. https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-landing-page

Cervantes, H., & Kazman, R. (2016). *Designing software architectures: A practical approach*. Addison-Wesley Professional. https://www.informit.com/store/designing-software-architectures-a-practical-approach-9780134390857

Conventional Commits. (s. f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/

Driessen, V. (2010, 5 de enero). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley Professional. https://www.domainlanguage.com/ddd/

Google. (s. f.). *Gemini API documentation*. https://ai.google.dev/gemini-api/docs

Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O’Reilly Media. https://www.oreilly.com/library/view/lean-ux-3rd/9781098116293/

Nielsen, J. (1994, 24 de abril). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

Preston-Werner, T. (s. f.). *Semantic versioning 2.0.0*. https://semver.org/spec/v2.0.0.html

Universidad Peruana de Ciencias Aplicadas. (2026). *Trabajo final: 1ASI0728 Arquitecturas de Software Emergentes, 2026-20* [Enunciado del curso, versión 1.0]. Documento proporcionado por el equipo; archivo `Trabajo Final_1ASI0728_202620.md`.

World Wide Web Consortium. (2024, 12 de diciembre). *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/2024/REC-WCAG22-20241212/

NaturaTech. (2026). *NaturaTech-report* [Repositorio de informe]. https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-report

NaturaTech. (2026). *NaturaTech-web-app* [Código fuente]. https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-app

NaturaTech. (2026). *NaturaTech-web-service* [Código fuente]. https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-service

Las referencias técnicas sustentan el diseño y las herramientas utilizadas. Las respuestas del proveedor de IA se documentan como orientación; no se presentan como evidencia científica de precisión diagnóstica ni de resultados ambientales.

# Anexos

## Anexo A: Procedencia de evidencia TF1

**Tabla N°80**
*Anexo A: Procedencia de evidencia TF1*

| Producto | Repositorio | Referencia del estado local revisado |
|---|---|---|
| Web | [NaturaTech-web-app](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-app) | HEAD `b16c301`; 108 pruebas, tipos y build ejecutados el 29/11/2026 |
| Backend | [NaturaTech-web-service](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-web-service) | HEAD `f645717`; Maven verify, Surefire, JaCoCo y revisión de código, contrato y simulador |
| Móvil | [NaturaTech-mobile-app](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-mobile-app) | HEAD `dada009`; diez pruebas Flutter ejecutadas y APK debug existente |
| Landing | [NaturaTech-landing-page](https://github.com/1ASI0728-2620-9077-NaturaTech/NaturaTech-landing-page) | HEAD `98da470`; HTML, JavaScript, formularios e iframe del producto |

**Nota.** Elaboración propia.


Los identificadores corresponden al historial local, no a una comprobación del commit desplegado. Los resultados ejecutados durante esta revisión se distinguen de los logs históricos y de las descripciones de los README de los proyectos.

## Anexo B: Evidencias de entrega que requieren cierre

**Tabla N°81**
*Anexo B: Evidencias de entrega que requieren cierre*

| Requisito | Evidencia disponible | Evidencia adicional necesaria |
|---|---|---|
| Tecnologías emergentes y n8n | Apartado 4.1.1 con aplicación, justificación y límites | No se exige implementar n8n según la comunicación docente |
| Sprint 2 | Secciones 7.2.2.1–7.2.2.8, commits y verificación web, backend y Flutter | Acta y tablero reales si se utilizaron; aceptación y reparto del trabajo |
| Despliegue final | Configuraciones, URLs de referencia y APK debug | Commit publicado por producto y demostración reproducible |
| Integraciones emergentes | Adaptadores, interfaces, simulador y prueba EVM local | Evidencia real de Gemini, ciclo IoT y firma/emisión en Sepolia según el alcance mostrado |
| Entrevistas | Registros, capturas y enlaces aportados en 7.3.2 | Contrastar grabaciones y vincular hallazgos con mejoras; no inventar métricas |
| Videos | Enlaces Stream y video del producto referenciado en landing | Comprobar acceso, duración y requisitos del enunciado; verificar video del equipo |
| Student Outcome y colaboración | Tabla existente e historial de los repositorios | Acciones TF1 por integrante respaldadas por commits, artefactos o intervenciones reales |
| Artefactos complementarios | Informe Markdown y código de los productos | Exportación PDF, presentación, informe de participación y archivos audiovisuales solicitados |

**Nota.** Elaboración propia.


Este cuadro delimita la documentación completada y los materiales que dependen de registros o demostraciones del equipo. No declara cumplidos requisitos cuya evidencia aún no se ha contrastado.






