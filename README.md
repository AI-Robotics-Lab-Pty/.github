# JamSwiftDev

**Inteligencia artificial local · Agentes inteligentes · Robótica virtual · Simulación**

[![Portafolio](https://img.shields.io/badge/Portafolio-JamSwiftDev-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://jamswiftdev.com)
[![GitHub](https://img.shields.io/badge/GitHub-JamSwiftDev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JamSwiftDev)
[![YouTube](https://img.shields.io/badge/YouTube-JamSwiftDev-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/results?search_query=JamSwiftDev)
[![Instagram](https://img.shields.io/badge/Instagram-picture.__.jamcl-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/picture._.jamcl/)

JamSwiftDev es una iniciativa de desarrollo e investigación tecnológica orientada a construir un ecosistema modular donde la inteligencia artificial, los agentes autónomos y la robótica virtual puedan trabajar de manera integrada.

Nuestro objetivo es experimentar, aprender y desarrollar soluciones que permitan conectar modelos de IA ejecutados localmente con entornos de simulación, sistemas de control y plataformas de monitoreo, manteniendo una arquitectura escalable y reproducible.

## Visión

Construir un laboratorio virtual de inteligencia artificial y robótica que permita transformar instrucciones en decisiones y acciones dentro de entornos simulados, sin depender exclusivamente de servicios de IA en la nube ni de hardware robótico físico durante la etapa inicial.

## Arquitectura del ecosistema

```mermaid
flowchart TD
    LAB["jamswift-lab<br/>Integración general"]
    AI["jamswift-ai-core<br/>Modelos locales"]
    AG["jamswift-agents<br/>Agentes inteligentes"]
    BR["jamswift-robot-bridge<br/>TCP · Sockets · JSON"]
    ROB["jamswift-robotics<br/>ROS 2 Jazzy"]
    SIM["jamswift-simulation<br/>Webots"]
    API["jamswift-api<br/>FastAPI · WebSockets"]
    DASH["jamswift-dashboard<br/>Control y telemetría"]

    LAB --- AI
    LAB --- AG
    AI --- AG
    AG --- BR
    BR --- ROB
    ROB --- SIM
    ROB --- API
    API --- DASH

    classDef ai fill:#ede9fe,stroke:#8b5cf6,color:#312e81
    classDef services fill:#e8efff,stroke:#3b82f6,color:#1e3a8a
    classDef bridge fill:#fff4e3,stroke:#d97706,color:#78350f
    classDef robotics fill:#e5f5eb,stroke:#16a34a,color:#14532d
    class LAB,AI ai
    class AG,API,DASH services
    class BR bridge
    class ROB,SIM robotics
```

**Infraestructura compartida:** Windows · WSL 2 · Docker

## Repositorios del proyecto

| Repositorio | Responsabilidad |
| --- | --- |
| `jamswift-lab` | Integración general, configuración y documentación del ecosistema. |
| `jamswift-ai-core` | Ejecución, evaluación e integración de modelos de inteligencia artificial locales. |
| `jamswift-agents` | Desarrollo de agentes inteligentes, planificación y toma de decisiones. |
| `jamswift-robot-bridge` | Comunicación entre los agentes y los sistemas robóticos mediante TCP, sockets y JSON. |
| `jamswift-robotics` | Desarrollo de nodos, interfaces y sistemas de control con ROS 2 Jazzy. |
| `jamswift-simulation` | Diseño de escenarios, robots virtuales y experimentos en Webots. |
| `jamswift-api` | Servicios de comunicación, integración y transmisión de datos mediante FastAPI y WebSockets. |
| `jamswift-dashboard` | Interfaz de control, visualización de datos y telemetría del laboratorio. |

## Stack tecnológico

| Área | Tecnologías |
| --- | --- |
| Inteligencia artificial local | llama.cpp, modelos LLM, GGUF |
| Aceleración local | AMD Radeon, Vulkan |
| Robótica | ROS 2 Jazzy |
| Simulación | Webots |
| Backend | Python, FastAPI |
| Comunicación | TCP/IP, sockets, JSON, WebSockets |
| Infraestructura | Windows, WSL 2, Docker |
| Control de versiones | Git, GitHub |

## Objetivos del proyecto

- Ejecutar y evaluar modelos de inteligencia artificial de forma local.
- Desarrollar agentes capaces de interpretar instrucciones y planificar acciones.
- Integrar la inteligencia artificial con sistemas robóticos virtuales.
- Diseñar protocolos de comunicación entre los diferentes módulos.
- Implementar herramientas de control, monitoreo y telemetría.
- Documentar experimentos, resultados y decisiones técnicas de manera reproducible.

## Hoja de ruta

- [ ] Estructurar la organización y sus repositorios.
- [ ] Consolidar el entorno de IA local y documentar su configuración.
- [ ] Implementar los primeros agentes inteligentes.
- [ ] Desarrollar el puente de comunicación entre IA y robótica.
- [ ] Integrar ROS 2 Jazzy con Webots.
- [ ] Desarrollar la API y el dashboard.
- [ ] Ejecutar pruebas de integración de extremo a extremo.
- [ ] Evaluar rendimiento y documentar resultados.

## Principios de desarrollo

- **Local-first:** priorizar la ejecución local y el control sobre los datos.
- **Modularidad:** mantener responsabilidades independientes en cada repositorio.
- **Interoperabilidad:** comunicar los módulos mediante interfaces y protocolos definidos.
- **Reproducibilidad:** documentar configuraciones, dependencias y experimentos.
- **Experimentación:** validar las ideas en simulación antes de considerar aplicaciones físicas.

## Estado del proyecto

El ecosistema se encuentra en su fase inicial de estructuración y desarrollo. La arquitectura presentada representa la dirección propuesta del proyecto; no implica que todos los módulos estén implementados o integrados actualmente.

## Portafolio y redes sociales

JamSwiftDev también conecta el desarrollo tecnológico con la creación de contenido y la documentación del proceso de aprendizaje. Estos espacios permiten conocer mis proyectos personales, seguir la evolución del laboratorio y descubrir contenido más allá del código.

| Plataforma | Descripción | Enlace |
| --- | --- | --- |
| Portafolio personal | Proyectos, experiencia y trayectoria profesional. | [jamswiftdev.com](https://jamswiftdev.com) |
| GitHub | Código fuente, repositorios y proyectos de desarrollo. | [JamSwiftDev](https://github.com/JamSwiftDev) |
| YouTube | Contenido audiovisual, tecnología, experiencias y proyectos personales. | [JamSwiftDev (buscar canal)](https://www.youtube.com/results?search_query=JamSwiftDev) |
| Instagram | Fotografía, experiencias y contenido creativo. | [@picture._.jamcl](https://www.instagram.com/picture._.jamcl/) |

---

**JamSwiftDev** — De la inteligencia artificial a la acción, un sistema a la vez.
