# Planificación SCRUM - Proyecto CaminoApp

## Descripción del proyecto

**CaminoApp** es una aplicación móvil desarrollada en **Kotlin** para ayudar a los peregrinos del Camino de Santiago. Permite consultar las etapas del recorrido, localizar albergues y servicios cercanos y registrar el progreso diario.

- **Duración estimada:** 4 semanas.
- **Organización:** 2 Sprints de 2 semanas.
- **Objetivo general:** ofrecer una experiencia útil y accesible tanto con conexión a internet como en zonas sin cobertura.

## Equipo Scrum

| Rol | Responsabilidad |
| :--- | :--- |
| **Product Owner** | [Tu nombre]. Define las prioridades, valida los requisitos y representa la perspectiva del usuario. |
| **Scrum Master** | [Nombre compañero 1]. Facilita Scrum, supervisa las ceremonias y ayuda a resolver bloqueos. |
| **Equipo de Desarrollo** | [Nombre compañero 2] y [Nombre compañero 3]. Diseñan la interfaz, desarrollan la aplicación Kotlin y realizan las pruebas. |

## Product Backlog

| ID | Historia de usuario o funcionalidad | Prioridad | Estimación |
| :--- | :--- | :---: | :---: |
| **HU-01** | Registro e inicio de sesión de peregrinos | Alta | 3 días |
| **HU-02** | Listado interactivo de las etapas del Camino Francés | Alta | 4 días |
| **HU-03** | Mapa con ubicación de albergues y servicios | Alta | 5 días |
| **HU-04** | Registro de etapas completadas y cálculo de kilómetros | Media | 3 días |
| **HU-05** | Modo sin conexión para zonas sin cobertura | Media | 4 días |
| **HU-06** | Selector de idioma: gallego, castellano e inglés | Baja | 2 días |

## Criterio de finalización

Una historia se considera finalizada cuando:

- Está implementada según los requisitos.
- Supera las pruebas unitarias y funcionales previstas.
- Está integrada en la versión actual de la aplicación.
- La interfaz es comprensible y responde correctamente.
- Ha sido revisada por el equipo y aceptada por el Product Owner.

## Sprint 1: estructura base y navegación de etapas

**Duración:** Semanas 1 y 2.

**Objetivo del Sprint:** disponer de una primera versión funcional donde el usuario pueda acceder a la aplicación y consultar las etapas.

| Tarea | Vinculación | Estimación |
| :--- | :---: | :---: |
| Diseño de pantallas mediante wireframes y estructura de la base de datos local | Base | 3 días |
| Implementación del sistema de login y registro | **HU-01** | 3 días |
| Desarrollo del listado y el detalle de etapas | **HU-02** | 4 días |
| Pruebas unitarias y corrección de errores iniciales | Calidad | 2 días |

### Incremento esperado

Al finalizar el Sprint 1, el usuario podrá registrarse, iniciar sesión y consultar las etapas del Camino Francés desde la aplicación.

## Sprint 2: mapa de albergues y modo offline

**Duración:** Semanas 3 y 4.

**Objetivo del Sprint:** incorporar la geolocalización de albergues, el seguimiento del peregrino y el soporte sin conexión.

| Tarea | Vinculación | Estimación |
| :--- | :---: | :---: |
| Integración del mapa y marcadores de albergues | **HU-03** | 5 días |
| Creación del contador de etapas y kilómetros recorridos | **HU-04** | 3 días |
| Configuración de la caché local para trabajar sin internet | **HU-05** | 3 días |
| Traducción de textos y pruebas finales de rendimiento | **HU-06** | 1 día |

### Incremento esperado

Al finalizar el Sprint 2, el usuario podrá localizar albergues y servicios en el mapa, consultar información sin conexión y registrar su progreso por etapas y kilómetros.

## Ceremonias Scrum

| Ceremonia | Frecuencia | Día y hora | Duración |
| :--- | :--- | :--- | :---: |
| **Sprint Planning** | Inicio de cada Sprint | Lunes de las semanas 1 y 3 a las 09:00 | 1 hora |
| **Daily Scrum** | De lunes a viernes | A las 09:15 | 15 minutos |
| **Sprint Review** | Final de cada Sprint | Viernes de las semanas 2 y 4 a las 12:00 | 30 minutos |
| **Sprint Retrospective** | Final de cada Sprint | Viernes de las semanas 2 y 4 a las 12:30 | 30 minutos |

## Organización de las ceremonias

### Sprint Planning

El equipo selecciona las historias del Product Backlog que podrá finalizar durante el Sprint y descompone el trabajo en tareas verificables.

### Daily Scrum

Cada integrante comparte:

1. Qué hizo desde la reunión anterior.
2. Qué hará hasta la siguiente reunión.
3. Qué bloqueos o impedimentos necesita resolver.

### Sprint Review

El equipo muestra al Product Owner el incremento funcional y recoge comentarios que puedan modificar las prioridades del Product Backlog.

### Sprint Retrospective

El equipo analiza qué ha funcionado bien, qué puede mejorar y acuerda acciones concretas para el siguiente Sprint.
