# Guía Técnica: Implementación de un Modelo de Gobierno Delegado en Azure

Bienvenido a la documentación técnica de este proyecto. Aquí no solo te mostraré los pasos que seguí, sino que te contaré la historia detrás de cada decisión, explicando el razonamiento que apliqué para construir una arquitectura de gobierno de identidades segura, eficiente y escalable en Microsoft Azure.

Nuestro objetivo es simple: un Administrador Global debe poder preparar un entorno para un equipo de proyecto y delegar completamente la gestión de permisos en un Líder de Proyecto, sin tener que volver a intervenir en el día a día.

---

## Fase 1: El Administrador Global Sienta las Bases

En esta primera fase, actúo como el **Administrador Global (Global Admin)**. Mi misión es crear todos los elementos necesarios (usuarios, grupos y el entorno de trabajo) y, lo más importante, realizar la delegación de permisos inicial. Una vez termine esta fase, mi trabajo habrá concluido y el Líder de Proyecto será autónomo.

### Paso 1: Creación de los Actores - Los Usuarios del Proyecto

Todo sistema de gobierno empieza por las identidades. Lo primero que hago es asegurarme de que todos los participantes del proyecto existan como usuarios en Microsoft Entra ID. Aquí estoy creando a `az104-user2`, que desempeñará el rol de **Operador de Máquinas Virtuales**.

![Creando un nuevo usuario en Microsoft Entra ID](images/01-crear-usuario-miembro.png)

### Paso 2: Definiendo los Roles Conceptuales

Aunque Azure no lo requiera, una buena práctica es documentar el rol de cada usuario en sus propiedades. Para `az104-user2`, especifico que su puesto es "User Management Project" y su departamento es "VMs Administrator". Esto aporta claridad y facilita la administración a futuro, ayudando a cualquiera a entender rápidamente el propósito de este usuario.

![Añadiendo información de trabajo al perfil del usuario](images/02-propiedades-usuario-miembro.png)

### Paso 3: Verificación de Todas las Identidades

Con los usuarios internos creados (`az104-user1` como Líder, `az104-user2` como Operador), también invito al usuario externo que actuará como **Lector**. Esta vista general confirma que todos nuestros actores están listos en el sistema antes de empezar a construir las estructuras de permisos.

![Lista de todos los usuarios creados e invitados en el tenant](images/03-verificacion-usuarios-creados.png)

### Paso 4: El Pilar de la Delegación - El Grupo de Administradores

Aquí empieza la magia. En lugar de asignar permisos directamente a un usuario (el Líder de Proyecto), creo un grupo de seguridad llamado `SG-UserManagementProject-Access-Admins`. ¿Por qué? Porque asignar permisos a grupos en lugar de a usuarios es una práctica fundamental. Si el día de mañana el Líder de Proyecto cambia, simplemente tengo que cambiar el miembro de este grupo, sin necesidad de reasignar todos los permisos uno por uno.

![Creando el grupo de seguridad para los administradores del proyecto](images/04-creacion-grupo-seguridad-admins.png)

### Paso 5: Asignación del Líder de Proyecto a su Grupo

Ahora, añado al usuario `az104-user1` al grupo de administradores que acabo de crear. A partir de este momento, `az104-user1` hereda cualquier permiso que se le asigne a `SG-UserManagementProject-Access-Admins`.

![Añadiendo a az104-user1 como miembro del grupo de administradores](images/05-asignacion-miembro-grupo-admins.png)

### Paso 6: Creación de los Grupos de Trabajo Operativos

A continuación, creo los otros dos grupos de seguridad que necesitará el Líder de Proyecto para trabajar: `SG-UserManagementProject-VM-Admins` (para los operadores) y `SG-UserManagementProject-Readers` (para los consultores externos). Como Administrador Global, mi única tarea es crearlos. Más adelante, el Líder de Proyecto será quien gestione quién pertenece a ellos.

![Verificación de los tres grupos de seguridad creados](images/06-verificacion-grupos-creados.png)

### Paso 7: Delimitando el Campo de Juego - El Grupo de Recursos

Los permisos en Azure necesitan un "ámbito" (scope): un lugar donde se aplican. Creo un Grupo de Recursos llamado `rg-UserManagementProject-spaincentral`. Cualquier permiso que delegue solo será válido dentro de este contenedor. Esto es crucial para el principio de mínimo privilegio; el Líder de Proyecto no podrá tocar recursos fuera de su "sandbox".

![Creando el Grupo de Recursos que contendrá la infraestructura del proyecto](images/08-creacion-grupo-de-recursos.png)

### Paso 8: La Llave del Reino - El Rol "Administrador de Acceso de Usuario"

Este es el paso más importante de la delegación. Voy al Grupo de Recursos y elijo asignar un rol. El rol que selecciono es **`Administrador de acceso de usuario`** (User Access Administrator). ¿Por qué este y no `Propietario` (Owner)? Porque `Propietario` es demasiado poderoso: permitiría al Líder crear y borrar recursos. Yo solo quiero darle el poder de *gestionar los permisos de otros usuarios* dentro del Grupo de Recursos, nada más. Mínimo privilegio en acción.

![Seleccionando el rol RBAC 'Administrador de acceso de usuario'](images/09-seleccion-rol-user-access-administrator.png)

### Paso 9: La Entrega Formal de Poderes

Confirmo la asignación. Estoy otorgando el permiso `Administrador de acceso de usuario` al grupo `SG-UserManagementProject-Access-Admins` en el ámbito del `rg-UserManagementProject-spaincentral`. En este preciso instante, la delegación se ha completado. Mi trabajo como Administrador Global ha terminado.

![Confirmando la asignación del rol al grupo de administradores](images/10-confirmacion-asignacion-rol-user-access-administrator.png)

---

## Fase 2: El Líder del Proyecto Ejerce su Autonomía

Ahora, la historia cambia de protagonista. Me conecto como **`az104-user1`**, el Líder del Proyecto. He recibido mis poderes delegados y es hora de ponerlos en práctica para configurar el acceso de mi equipo.

### Paso 10: Verificación de Mis Nuevos Poderes

Lo primero es la confianza, pero con verificación. Accedo al Grupo de Recursos y voy a la sección de "Control de acceso (IAM)" y compruebo "Mi acceso". Efectivamente, puedo ver que tengo el rol `Administrador de acceso de usuario`. Sé exactamente qué puedo y qué no puedo hacer.

![El líder de proyecto verificando su rol 'Administrador de acceso de usuario' en el IAM del Grupo de Recursos](images/11-lider-comprueba-sus-permisos-iam.png)

### Paso 11: Gestión de Identidades - Poblando los Grupos de Trabajo

Mi primer poder delegado es gestionar la membresía de los grupos (porque el Admin Global me hizo `Propietario` de ellos). Añado a `az104-user2` al grupo `SG-UserManagementProject-VM-Admins`. También añado al usuario invitado al grupo de `Readers`. Ahora mis equipos están correctamente organizados.

![El líder de proyecto añadiendo al operador de VMs al grupo correspondiente](images/07-asignacion-miembros-grupo-vm-operators.png)

### Paso 12: Gestión de Permisos - Asignación de Roles RBAC

Mi segundo poder delegado es asignar roles. Usando mi permiso de `Administrador de acceso de usuario`, asigno los roles necesarios a los grupos de trabajo:
-   Al grupo `SG-UserManagementProject-VM-Admins` le doy dos roles: **`Colaborador`** (para que puedan crear y gestionar recursos) y **`Inicio de sesión de administrador de máquina virtual`** (para que puedan entrar por SSH/RDP).
-   Al grupo `SG-UserManagementProject-Readers` le doy el rol **`Lector`**, para que solo puedan ver.

Esta vista final muestra el resultado: un sistema de permisos limpio, basado en roles y gestionado íntegramente por mí, el Líder del Proyecto.

![Vista final del IAM con los roles asignados a los grupos por el líder de proyecto](images/12-lider-asigna-roles-a-grupos.png)

---

## Fase 3: La Prueba Final - Verificación en el Mundo Real

La arquitectura está diseñada, pero ¿funciona como se esperaba? Es hora de que los usuarios finales intenten trabajar.

### Paso 13: El Operador de VMs Entra en Acción (Éxito)

El usuario `az104-user2` (nuestro Operador) inicia sesión. Como su grupo tiene el rol `Colaborador`, intenta crear una máquina virtual dentro del Grupo de Recursos. La validación es superada y la VM se crea con éxito. **Prueba superada.**

![El operador de VM creando con éxito una máquina virtual](images/13-vm-operator-crea-maquina-virtual-exito.png)

### Paso 14: El Operador se Conecta a su Máquina (Éxito)

Crear la máquina no es suficiente; hay que poder acceder a ella. El mismo usuario `az104-user2` usa la CLI de Azure para conectarse por SSH usando sus credenciales de Entra ID. Gracias al rol `Inicio de sesión de administrador de máquina virtual`, la conexión se establece correctamente. **Prueba superada.**

![El operador de VM conectándose con éxito por SSH a la máquina virtual](images/14-vm-operator-conecta-ssh-entra-id-exito.png)

### Paso 15: El Lector Intenta Crear un Recurso (Denegado)

Ahora, la prueba de fuego para la seguridad. El usuario invitado (con rol de Lector) intenta crear una máquina virtual. El portal de Azure le detiene inmediatamente con un error de autorización. No tiene permisos para realizar acciones de escritura. El principio de mínimo privilegio funciona. **Prueba superada.**

![Un usuario con rol Lector recibe un error de 'AuthorizationFailed' al intentar crear una VM](images/15-lector-intenta-crear-vm-denegado.png)

### Paso 16: El Lector Intenta Conectarse a la VM (Denegado)

Finalmente, el Lector intenta conectarse por SSH a la máquina que creó el operador. La autenticación falla con un error de "Permission denied". No tiene el rol de inicio de sesión, por lo que no puede acceder a la máquina. La seguridad es granular y efectiva. **Prueba final superada.**

![Un usuario con rol Lector recibe un 'Permission denied' al intentar conectarse por SSH](images/16-lector-intenta-conectar-ssh-denegado.png)

## Conclusión

A través de estos 16 pasos, hemos demostrado cómo diseñar e implementar un modelo de gobierno de identidades robusto en Azure. Hemos separado las responsabilidades, empoderado al líder del proyecto y aplicado rigurosamente el principio de mínimo privilegio, validando cada capa de seguridad con pruebas del mundo real.