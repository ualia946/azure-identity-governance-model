# Modelo de Gobierno de Identidades con Delegación de Privilegios en Azure

![Azure](https://img.shields.io/badge/azure-%230078D4.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white) ![RBAC](https://img.shields.io/badge/Azure%20RBAC-8A2BE2?style=for-the-badge&logo=microsoftazure&logoColor=white)

Este repositorio documenta la implementación de un **modelo de gobierno de identidades y accesos (IAM)** en Microsoft Azure. El objetivo es construir una estructura de permisos segura, escalable y eficiente, aplicando los principios de **mínimo privilegio** y **delegación de responsabilidades**.

**➡️ [Ver la Guía Técnica Paso a Paso](DOCUMENTACION_DETALLADA.md)**

---

### 🚀 Arquitectura y Modelo de Delegación

La arquitectura se centra en un flujo de delegación que empodera a los líderes de proyecto sin sacrificar el control centralizado, reduciendo la carga operativa del equipo de administración global.

![Diagrama de Arquitectura de Gobierno de Identidades y Roles en Azure](images/arquitectura-de-gobernanza-de-identidades-roles-azure.png)

El modelo funciona de la siguiente manera:

1.  **Administrador Global:** Configura la estructura inicial (grupos de seguridad, grupo de recursos) y delega dos tipos de permisos clave al Líder de Proyecto.
2.  **Delegación de Identidades:** El Líder de Proyecto (`az104-user1`) recibe la propiedad (`Owner`) de los grupos de seguridad de su equipo. Ahora puede gestionar quién pertenece a cada grupo (`VM-Operators` y `Readers`) sin necesidad de escalar la petición.
3.  **Delegación de Permisos:** Al grupo del Líder de Proyecto (`SG-ADMIN-ACCESS`) se le asigna el rol `Administrador de acceso de usuarios` sobre el Grupo de Recursos. Esto le concede la autoridad para asignar roles RBAC a otros principales (usuarios, grupos) únicamente dentro de ese perímetro.
4.  **Ejecución Delegada:** El Líder de Proyecto, usando sus permisos delegados, asigna los roles operativos (`Colaborador`, `Lector`, etc.) a sus grupos de trabajo, aplicando los permisos efectivos sobre los recursos de Azure.

---


### 💡 Logros Clave y Valor Aportado

* **Aumenté la agilidad de los equipos de proyecto.** Permití que los líderes gestionaran los permisos de sus miembros directamente, eliminando la burocracia y las esperas asociadas a un administrador central.

* **Aceleré la incorporación de nuevos empleados.** Simplifiqué el proceso para que un nuevo miembro del equipo obtuviera todos sus accesos necesarios en minutos en lugar de días, simplemente al ser añadido a un grupo.

* **Reduje significativamente el riesgo de errores de seguridad.** Implementé un sistema donde los permisos se asignan a roles (grupos) y no a personas individuales, lo que previene accesos indebidos y protege la información de la empresa.

* **Simplifiqué las auditorías y el cumplimiento de normativas.** Creé un sistema de permisos tan claro y centralizado que permite a la empresa saber quién tiene acceso a qué de forma inmediata, facilitando cualquier revisión de seguridad.

* **Diseñé una plantilla de seguridad para futuros proyectos.** Creé un modelo de gestión que puede ser copiado y pegado en nuevos proyectos, asegurando que se lancen de forma rápida y con el mismo alto nivel de seguridad desde el primer día.

---

### ⚙️ Tecnologías Utilizadas

* **Microsoft Entra ID:** Para la gestión de identidades, usuarios, usuarios invitados y grupos de seguridad.
* **Azure Role-Based Access Control (RBAC):** Para la asignación granular de permisos sobre los recursos de Azure.
* **Grupos de Seguridad (Security Groups):** Como pilar para una gestión de accesos simplificada y basada en roles.
* **Azure Resource Groups:** Para delimitar el alcance de los permisos delegados.
* **Azure Virtual Machines & Networking:** Como recursos de ejemplo sobre los que se aplican los permisos.
* **Azure Cloud Shell:** Como herramienta de administración y para la resolución de problemas de conectividad.
