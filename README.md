# ☁️ Azure Cloud Security & Architecture Portfolio
### Análisis de Arquitectura Segura, Hardening y Gobernanza en Microsoft Azure

Este repositorio está dedicado al análisis técnico, diseño de arquitecturas seguras y revisión de configuraciones de seguridad en entornos de **Microsoft Azure**. 

Como **Analista de Ciberseguridad Junior** con enfoque en la defensa táctica (Blue Team), utilizo este espacio para documentar la lógica, los riesgos de infraestructura y las estrategias de mitigación/hardening basadas en las mejores prácticas de la industria, el marco de buena arquitectura de Microsoft (*Azure Well-Architected Framework*) y los estándares de *CIS Benchmarks*.

---

## 🌐 Convención de Nomenclatura e Idioma (UI Language Policy)

Para garantizar la claridad técnica y alineación con los entornos corporativos reales, este portfolio aplica la siguiente regla lingüística:
* **Análisis y Documentación:** Redactados completamente en **Español** para facilitar la explicación lógica de los controles defensivos.
* **Interfaz Gráfica y Servicios Cloud:** Todos los términos técnicos, nombres de servicios, menús del portal y directivas se mantienen estrictamente en **Inglés** (*ej. Network Security Groups, Entra ID, Inbound Rules*). Esto evita la ambigüedad de las traducciones automáticas de la interfaz de Azure y refleja el estándar de la industria.

---

## 🛡️ Enfoque Metodológico: Cloud Security Architecture Review

En el ámbito de la seguridad en la nube, auditar e identificar fallos de diseño sobre el papel es tan crítico como mitigar incidentes en producción. Este portfolio se centra en la **Revisión de Arquitectura Segura**:
1. **Modelado de Amenazas:** Identificación de vectores de ataque sobre el diseño conceptual de los servicios de Azure.
2. **Diseño de Mitigaciones:** Propuesta técnica de controles defensivos (firewalls, aislamiento de redes, gestión de identidades).
3. **Validación Visual:** Creación de diagramas detallados para modelar el flujo de tráfico y las restricciones de acceso.

---

## 📂 Estructura del Portafolio

El repositorio está organizado en bloques técnicos indexados de forma secuencial, alineados con los objetivos de las rutas AZ-900 (Fundamentals) y AZ-104 (Administrator):

.
├── 📄 README.md                        # Presentación global del portafolio (Este archivo)
│
├── 📁 01-Fundamentos-Cloud/            # Infraestructura base y resiliencia
│   ├── 📄 README.md                    # Análisis de Regiones, Availability Zones y SLAs
│   └── 📁 diagramas/                   # Esquemas visuales de redundancia y alta disponibilidad
│
├── 📁 02-Identidad-Acceso-IAM/         # El nuevo perímetro de seguridad (Microsoft Entra ID)
│   ├── 📄 README.md                    # Control de accesos (RBAC), Roles y MFA corporativo
│   └── 📁 diagramas/                   # Flujo lógico de políticas de Conditional Access
│
├── 📁 03-Redes-Seguras-Perimetro/      # Aislamiento de red, bastionado y filtrado de tráfico
│   ├── 📄 README.md                    # Segmentación de VNets, NSGs y despliegue de Azure Bastion
│   └── 📁 diagramas/                   # Topología de red segura (Hub-and-Spoke)
│
└── 📁 04-Monitorizacion-Auditoria/     # Visibilidad y recolección de eventos críticos
    ├── 📄 README.md                    # Configuración de Log Analytics Workspaces y consultas KQL
    └── 📁 diagramas/                   # Flujo de ingesta y centralización de logs de seguridad

---

## 📝 Plantilla de Documentación de los Casos de Estudio

Cada subcarpeta contiene su propio archivo explicativo estructurado bajo el mismo estándar de auditoría:
1. **Objetivo del Caso de Estudio:** El problema o requerimiento del entorno de negocio.
2. **Diagrama de Arquitectura:** Mapa visual del flujo de datos (identificando componentes limpios y zonas de riesgo).
3. **Análisis de Amenazas (Vulnerabilidades del diseño base):** Qué vectores de ataque explotaría un actor de amenazas si se dejan los valores por defecto.
4. **Hardening Propuesto (Paso a Paso en la UI de Azure):** Configuración detallada de los servicios en el portal para mitigar los riesgos.
5. **Lecciones Aprendidas:** Alineación del caso con marcos internacionales de cumplimiento (CIS Controls, ISO 27001).

---

## 🚀 Sobre Mí
* **Nombre:** Daniel Montoro Sánchez
* **Rol:** Junior Cybersecurity Analyst
* **Formación Base:** Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR)
* **Certificaciones:** Cisco Certified Support Technician (CCST)
* **Especialización:** Hardening de sistemas, auditoría de logs, análisis de tráfico de red y seguridad cloud.
* **LinkedIn:** [linkedin.com/in/daniel-montoro-sanchez](https://www.linkedin.com/in/daniel-montoro-sanchez)

---
*Nota: Este portfolio es un registro dinámico de mi proceso de especialización autodidacta. Los análisis de arquitectura y propuestas de hardening se actualizan de forma continua a medida que avanzo en el estudio profundo de la seguridad en sistemas cloud.*
