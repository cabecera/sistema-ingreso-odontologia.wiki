# Plataforma Web Segura para la Gestión de Ingreso y Derivación de Pacientes

---

# 1. Descripción del Proyecto

## 1.1 Nombre del Proyecto

**Plataforma Web Segura para la Gestión de Ingreso y Derivación de Solicitudes de Atención**

## 1.2 Descripción

El proyecto consiste en el desarrollo de un prototipo de plataforma web segura destinada a digitalizar el proceso de ingreso y derivación de solicitudes de atención de pacientes de la Facultad de Odontología de la Universidad de Concepción.

Actualmente, el proceso de solicitud de atención se realiza de forma presencial exclusivamente los lunes a las 8:00 AM, sin una diferenciación adecuada según la urgencia o especialidad requerida por el paciente. Además, el proceso de derivación es manual, ya que el personal encargado debe revisar cada caso, determinar la especialidad correspondiente y asignar manualmente un estudiante.

Esta situación genera dificultades para la atención oportuna de pacientes, una alta carga administrativa, posibilidades de errores y una falta de trazabilidad sobre las solicitudes y derivaciones realizadas.

La solución propuesta permitirá que los pacientes puedan registrar sus solicitudes de atención mediante un portal web en cualquier momento. Posteriormente, los coordinadores podrán revisar, filtrar y priorizar las solicitudes, para luego derivarlas formalmente a estudiantes según la especialidad requerida.

Debido a que el sistema manejará información personal y antecedentes relacionados con la salud, la seguridad será considerada desde el diseño del sistema mediante mecanismos como control de acceso basado en roles, cifrado de información sensible, comunicación HTTPS/TLS, validación y sanitización de entradas y auditoría de las acciones realizadas.

## 1.3 Problema

La Facultad de Odontología enfrenta un cuello de botella en el proceso de ingreso de nuevos pacientes debido a que actualmente las solicitudes deben realizarse presencialmente en una única ventana de atención.

Además, el proceso de derivación se realiza manualmente y no existe un sistema centralizado que permita administrar las solicitudes, controlar los accesos, priorizar los casos y mantener una trazabilidad completa de las acciones.

Los principales problemas identificados son:

- Restricción del ingreso de solicitudes a un horario presencial.
- Falta de priorización adecuada de las solicitudes.
- Proceso manual de derivación de pacientes.
- Alta carga administrativa para los coordinadores.
- Posibilidad de errores durante la asignación.
- Falta de trazabilidad de las derivaciones.
- Manejo inseguro de información personal y antecedentes de salud.
- Falta de control de acceso sobre la información de los pacientes.

## 1.4 Solución Propuesta

Se desarrollará una plataforma web que permita:

- Registrar solicitudes de atención mediante un portal público.
- Seleccionar la especialidad odontológica requerida.
- Gestionar las solicitudes desde un panel de coordinación.
- Priorizar y filtrar solicitudes.
- Derivar pacientes a estudiantes.
- Permitir a los estudiantes consultar únicamente los pacientes que les fueron derivados.
- Gestionar usuarios, roles y especialidades.
- Generar reportes.
- Registrar las acciones realizadas mediante una bitácora de auditoría.
- Proteger la información sensible mediante mecanismos de seguridad.

## 1.5 Alcance

La primera versión del sistema contempla:

- Portal público de ingreso de pacientes.
- Registro de solicitudes.
- Selección de especialidad.
- Autenticación de usuarios internos.
- Control de acceso basado en roles.
- Panel del Coordinador.
- Priorización y filtrado.
- Derivación de solicitudes.
- Panel del Estudiante.
- Panel del Super Administrador.
- Gestión de usuarios y roles.
- Gestión de especialidades.
- Reportes.
- Auditoría.
- Protección de datos sensibles.
- Comunicación mediante HTTPS/TLS.
- Validación y sanitización de entradas.
- Base de datos relacional.

## 1.6 Limitaciones

La primera versión del prototipo tendrá las siguientes limitaciones:

- El paciente no podrá modificar una solicitud después de enviarla.
- Para modificar una solicitud deberá generar una nueva o comunicarse con coordinación.
- No se contempla la carga de archivos como radiografías o imágenes en esta primera versión.
- El proyecto corresponde a un prototipo académico.
- Para las pruebas se utilizarán datos ficticios y no información de pacientes reales.

---

# 2. Cliente Objetivo

## 2.1 Identificación del Cliente

**Cliente:** Facultad de Odontología de la Universidad de Concepción.

**Tipo de proyecto:** Cliente interno - Prototipo Académico.

**Rubro:** Educación Superior - Formación Clínica Odontológica.

**Área beneficiada:** Clínica odontológica docente de la Facultad de Odontología.

## 2.2 Características del Cliente

La Facultad de Odontología cuenta con una clínica odontológica docente donde estudiantes en formación clínica atienden pacientes bajo la coordinación y supervisión correspondiente.

El proceso actual de ingreso y derivación de pacientes presenta una alta dependencia de procedimientos presenciales y manuales, lo que genera dificultades para administrar eficientemente las solicitudes.

## 2.3 Necesidades del Cliente

Las principales necesidades identificadas son:

- Digitalizar el ingreso de pacientes.
- Permitir recibir solicitudes durante todo el tiempo.
- Centralizar las solicitudes recibidas.
- Facilitar la priorización de casos.
- Organizar las solicitudes por especialidad.
- Formalizar la derivación hacia estudiantes.
- Mantener trazabilidad de las acciones.
- Proteger los datos personales y de salud.
- Controlar el acceso a la información.
- Obtener reportes para apoyar la gestión de la clínica.

## 2.4 Beneficios Esperados

La solución permitirá:

- Reducir la dependencia del proceso presencial.
- Disminuir la carga administrativa.
- Mejorar la organización de las solicitudes.
- Facilitar la asignación de pacientes.
- Mejorar la trazabilidad.
- Aumentar la seguridad de la información.
- Facilitar la gestión de los coordinadores.
- Permitir que los estudiantes reciban únicamente los pacientes que les corresponden.

---

# 3. Usuarios de la Solución

## 3.1 Paciente

**Tipo:** Usuario externo / público.

**Autenticación:** No requiere crear una cuenta previamente para registrar una solicitud.

### Responsabilidades

- Ingresar sus datos personales.
- Indicar su motivo de consulta.
- Seleccionar la especialidad requerida.
- Informar antecedentes personales y familiares de salud.
- Enviar la solicitud.

### Necesidades

- Poder solicitar atención desde cualquier momento.
- Contar con un proceso simple para registrar la solicitud.
- Recibir confirmación del ingreso de su solicitud.
- Mantener protegida su información personal.

---

## 3.2 Coordinador

**Tipo:** Usuario interno autenticado.

### Responsabilidades

- Iniciar sesión.
- Revisar las solicitudes recibidas.
- Filtrar solicitudes.
- Priorizar solicitudes.
- Revisar la especialidad requerida.
- Derivar pacientes a estudiantes.
- Generar reportes.
- Consultar información necesaria para realizar la derivación.
- Consultar la bitácora de auditoría según sus permisos.

### Necesidades

- Contar con una vista centralizada de solicitudes.
- Encontrar rápidamente solicitudes según especialidad, fecha o estado.
- Realizar derivaciones de manera formal.
- Contar con información actualizada para gestionar los pacientes.

### Restricciones

Un Coordinador no puede modificar, derivar o eliminar acciones realizadas por otro Coordinador del mismo nivel jerárquico.

---

## 3.3 Estudiante

**Tipo:** Usuario interno autenticado.

### Responsabilidades

- Iniciar sesión.
- Consultar pacientes que le fueron derivados.
- Revisar la información necesaria para preparar la atención.

### Necesidades

- Acceder fácilmente a sus pacientes asignados.
- Consultar el motivo de consulta.
- Consultar los antecedentes relevantes para la atención.

### Restricciones

El estudiante:

- No puede visualizar el listado general de pacientes.
- No puede visualizar solicitudes asignadas a otros estudiantes.
- No puede realizar derivaciones.
- No puede administrar usuarios o roles.

---

## 3.4 Super Administrador

**Tipo:** Usuario interno con privilegios administrativos.

### Responsabilidades

- Gestionar usuarios.
- Gestionar roles.
- Gestionar especialidades.
- Configurar aspectos administrativos del sistema.
- Supervisar la auditoría.
- Administrar permisos.
- Gestionar acciones administrativas de los coordinadores.

### Necesidades

- Contar con control administrativo sobre la plataforma.
- Gestionar los perfiles de usuarios.
- Mantener actualizado el catálogo de especialidades.
- Supervisar el funcionamiento y seguridad del sistema.

---

# 4. Objetivos

## 4.1 Objetivo General

Desarrollar e implementar un prototipo de plataforma web segura para la gestión del ingreso y derivación de solicitudes de atención de pacientes en una facultad de odontología, garantizando el control de acceso basado en roles, la protección de los datos personales y de salud recopilados, y la trazabilidad de cada derivación, con el fin de reemplazar el actual proceso presencial y manual por un flujo digital, eficiente y seguro bajo el enfoque Security by Design.

## 4.2 Objetivos Específicos

1. Digitalizar el ingreso de solicitudes de atención mediante un portal web.
2. Permitir que los pacientes registren solicitudes en cualquier momento.
3. Permitir la selección de la especialidad odontológica requerida.
4. Centralizar las solicitudes en un panel de gestión para los coordinadores.
5. Permitir filtrar y priorizar las solicitudes recibidas.
6. Implementar un mecanismo formal de derivación de pacientes hacia estudiantes.
7. Implementar control de acceso basado en roles.
8. Restringir el acceso de los estudiantes únicamente a los pacientes que les fueron derivados.
9. Proteger los datos personales y antecedentes de salud mediante cifrado.
10. Utilizar HTTPS/TLS para proteger las comunicaciones.
11. Validar y sanitizar la información ingresada por los usuarios.
12. Prevenir vulnerabilidades como inyección SQL y XSS.
13. Registrar las acciones relevantes mediante una bitácora de auditoría.
14. Generar reportes de gestión sobre las solicitudes recibidas.
15. Implementar una base de datos relacional para almacenar la información del sistema.
16. Implementar mecanismos de seguridad tanto a nivel de aplicación como de base de datos.

---

# 5. Requerimientos

## 5.1 Requerimientos Funcionales

### REQ-01 - Registro Público de Solicitud

El sistema debe permitir a cualquier persona registrar una solicitud de atención indicando:

- Nombre.
- Fecha de nacimiento.
- RUT.
- Teléfono.
- Motivo de consulta.
- Especialidad requerida.
- Experiencia previa de atención.
- Antecedentes personales de salud.
- Antecedentes familiares de salud.

No será necesario crear una cuenta previamente.

### REQ-02 - Selección de Especialidad

El sistema debe permitir seleccionar una especialidad odontológica desde un listado predefinido:

- Caries.
- Periodoncia.
- Operatoria.
- Endodoncia.
- Prótesis fija.
- Prótesis removible.
- Ortodoncia.
- Implantología.
- Cirugía.

### REQ-03 - Autenticación Segura

El sistema debe permitir a Coordinadores, Estudiantes y Super Administradores iniciar sesión mediante credenciales protegidas.

### REQ-04 - Listado y Priorización

El Coordinador debe poder visualizar las solicitudes pendientes y filtrarlas u ordenarlas por:

- Especialidad.
- Fecha de ingreso.
- Estado.

### REQ-05 - Derivación Formal

El Coordinador debe poder derivar una solicitud a un estudiante específico según la especialidad requerida.

La derivación debe registrar:

- Solicitud.
- Estudiante asignado.
- Responsable de la derivación.
- Fecha y hora de la derivación.

### REQ-06 - Vista Restringida del Estudiante

El estudiante debe visualizar únicamente las solicitudes de los pacientes que le fueron formalmente derivados.

### REQ-07 - Control de Acceso Basado en Roles

El sistema debe restringir las vistas y acciones disponibles según el rol autenticado:

- Coordinador.
- Estudiante.
- Super Administrador.

### REQ-08 - Cifrado de Datos Sensibles

El sistema debe almacenar cifrados los datos sensibles, incluyendo:

- RUT.
- Antecedentes personales de salud.
- Antecedentes familiares de salud.

### REQ-09 - Comunicación Cifrada

Todo el tráfico entre el navegador y el servidor debe realizarse mediante HTTPS/TLS.

### REQ-10 - Validación y Sanitización

El sistema debe validar y sanitizar en el servidor todos los datos ingresados mediante formularios para prevenir vulnerabilidades como:

- Inyección SQL.
- XSS.

### REQ-11 - Registro de Auditoría

El sistema debe registrar en una bitácora de solo lectura los eventos relevantes, incluyendo:

- Creación de solicitudes.
- Visualización de información.
- Derivaciones.

Cada registro debe indicar:

- Usuario.
- Fecha.
- Hora.
- Acción realizada.

### REQ-12 - Reportes

El sistema debe generar:

- Listado de solicitudes pendientes por especialidad.
- Reporte estadístico de solicitudes recibidas por especialidad y mes.
- Reportes filtrables por especialidad.
- Reportes filtrables por estado.
- Reportes filtrables por rango de fechas.

### REQ-13 - Persistencia de Datos

El sistema debe almacenar persistentemente:

- Solicitudes.
- Usuarios.
- Roles.
- Especialidades.
- Derivaciones.
- Bitácora de auditoría.

La información deberá mantenerse en un motor de base de datos relacional.

### REQ-14 - Panel de Administración

El Super Administrador debe contar con un panel para:

- Gestionar usuarios.
- Gestionar roles.
- Gestionar especialidades.

### REQ-15 - Seguridad a Nivel de Base de Datos

El sistema debe implementar usuarios y permisos a nivel del motor de base de datos mediante sentencias `GRANT`.

El rol de estudiante deberá contar con permisos limitados y no deberá tener acceso general a todas las solicitudes.

### REQ-16 - Restricción Jerárquica

Ningún usuario con rol Coordinador podrá modificar, derivar o eliminar acciones realizadas por otro usuario Coordinador del mismo nivel jerárquico.

Estas acciones estarán reservadas al Super Administrador.

---

# 6. Requerimientos No Funcionales

## RNF-01 - Seguridad

El sistema debe aplicar el enfoque Security by Design, incorporando mecanismos de seguridad desde las etapas iniciales del desarrollo.

## RNF-02 - Confidencialidad

La información personal y de salud debe mantenerse protegida contra accesos no autorizados.

## RNF-03 - Integridad

Los datos almacenados deben mantenerse íntegros y consistentes.

## RNF-04 - Trazabilidad

Las operaciones relevantes deben quedar registradas mediante una bitácora de auditoría.

## RNF-05 - Control de Acceso

El sistema debe aplicar permisos según el rol del usuario.

## RNF-06 - Comunicaciones Seguras

La comunicación entre cliente y servidor debe utilizar HTTPS/TLS.

## RNF-07 - Protección de Datos

Los datos sensibles deben almacenarse cifrados.

## RNF-08 - Validación

Los datos ingresados deben ser validados y sanitizados antes de ser procesados.

## RNF-09 - Disponibilidad

La información debe permanecer disponible para los usuarios autorizados durante el funcionamiento del sistema.

## RNF-10 - Mantenibilidad

La plataforma debe organizarse de forma modular para facilitar futuras modificaciones y mantenimiento.

---

# 7. Funcionalidades

## 7.1 Módulo de Ingreso de Pacientes

### Propósito

Permitir que cualquier persona pueda registrar una solicitud de atención odontológica mediante un formulario web.

### Funciones

- Registro de datos personales.
- Registro de motivo de consulta.
- Selección de especialidad.
- Registro de antecedentes.
- Validación de información.
- Envío seguro de información.
- Confirmación del ingreso de la solicitud.

### Requerimientos Relacionados

`REQ-01`, `REQ-02`, `REQ-09` y `REQ-10`.

---

## 7.2 Módulo de Coordinación y Derivación

### Propósito

Permitir al Coordinador administrar las solicitudes recibidas y realizar las derivaciones.

### Funciones

- Visualización de solicitudes.
- Filtrado.
- Priorización.
- Consulta de información.
- Selección de estudiante.
- Derivación.
- Registro de la derivación.
- Generación de reportes.

### Requerimientos Relacionados

`REQ-03`, `REQ-04`, `REQ-05`, `REQ-07`, `REQ-11` y `REQ-12`.

---

## 7.3 Módulo del Estudiante

### Propósito

Permitir que cada estudiante consulte los pacientes que le fueron derivados.

### Funciones

- Inicio de sesión.
- Visualización de pacientes derivados.
- Consulta de motivo de atención.
- Consulta de antecedentes relevantes.

### Requerimientos Relacionados

`REQ-06` y `REQ-07`.

---

## 7.4 Módulo de Administración

### Propósito

Permitir al Super Administrador gestionar los elementos administrativos de la plataforma.

### Funciones

- Gestión de usuarios.
- Gestión de roles.
- Gestión de especialidades.
- Gestión de configuración del sistema.
- Supervisión de auditoría.

### Requerimientos Relacionados

`REQ-14`, `REQ-15` y `REQ-16`.

---

## 7.5 Motor de Seguridad y Auditoría

### Propósito

Proporcionar los mecanismos de seguridad transversales utilizados por la plataforma.

### Funciones

- Autenticación.
- Autorización.
- RBAC.
- Cifrado de datos sensibles.
- HTTPS/TLS.
- Validación de entradas.
- Sanitización.
- Registro de auditoría.
- Control de permisos.
- Trazabilidad.

### Requerimientos Relacionados

`REQ-07`, `REQ-08`, `REQ-09`, `REQ-10` y `REQ-11`.

---

# 8. Tecnologías

> **Nota:** Esta sección es provisional mientras el equipo no haya definido el stack tecnológico definitivo.

## 8.1 Frontend

**Tecnologías consideradas:** HTML5, CSS3 y JavaScript.

### Propósito

Se utilizarán para construir la interfaz web con la que interactuarán los usuarios.

Permitirán desarrollar:

- Portal público.
- Formularios.
- Panel del Coordinador.
- Panel del Estudiante.
- Panel del Super Administrador.
- Visualización de reportes.

## 8.2 Backend

**Tecnología considerada:** Framework de desarrollo web.

El backend será responsable de implementar la lógica de negocio y comunicarse con la base de datos.

Sus responsabilidades serán:

- Autenticación.
- Autorización.
- RBAC.
- Gestión de solicitudes.
- Gestión de derivaciones.
- Gestión de usuarios.
- Gestión de especialidades.
- Generación de reportes.
- Validación de datos.
- Auditoría.

## 8.3 Base de Datos

**Tipo:** Base de datos relacional.

**Alternativas consideradas:**

- MySQL.
- PostgreSQL.
- Azure SQL.

### Propósito

Almacenar de forma persistente la información generada por la plataforma.

### Información almacenada

- Usuarios.
- Roles.
- Permisos.
- Especialidades.
- Solicitudes.
- Derivaciones.
- Bitácora de auditoría.
- Configuración del sistema.

## 8.4 HTTPS/TLS

### Propósito

Proteger la información durante la comunicación entre los navegadores y el servidor.

Será especialmente importante debido a que el sistema manejará información personal y antecedentes de salud.

## 8.5 RBAC

### Role-Based Access Control

Se utilizará control de acceso basado en roles para determinar las funcionalidades y datos disponibles para cada usuario.

Los principales roles serán:

- Paciente.
- Estudiante.
- Coordinador.
- Super Administrador.

## 8.6 Cifrado

Los datos sensibles, especialmente el RUT y los antecedentes de salud, deberán almacenarse utilizando mecanismos de cifrado.

---

# 9. Herramientas

## 9.1 Azure DevOps

Azure DevOps será la principal herramienta de gestión del proyecto.

Se utilizará para:

- Crear y gestionar Work Items.
- Administrar el Product Backlog.
- Crear User Stories.
- Crear Issues.
- Crear Tasks.
- Organizar Sprints.
- Asignar responsables.
- Registrar fechas.
- Gestionar capacidad y carga de trabajo.
- Mantener la trazabilidad del proyecto.
- Mantener la Wiki.
- Gestionar el código fuente mediante repositorios.

## 9.2 Azure DevOps Boards

Se utilizará para visualizar y administrar el trabajo del equipo.

Permitirá gestionar:

- Backlog.
- User Stories.
- Issues.
- Tasks.
- Estados de trabajo.
- Responsables.
- Prioridades.

## 9.3 Azure DevOps Sprints

Se utilizará para organizar el desarrollo en períodos de trabajo definidos.

Cada Sprint deberá contar con:

- Objetivo.
- Fecha de inicio.
- Fecha de término.
- Trabajo planificado.
- Responsables.
- Tareas asociadas.

## 9.4 Azure DevOps Wiki

La Wiki será utilizada para documentar:

- Cliente.
- Usuarios.
- Objetivos.
- Requerimientos.
- Funcionalidades.
- Tecnologías.
- Herramientas.
- Roles.
- Arquitectura.
- Artefactos.

## 9.5 Azure DevOps Repos

Se utilizará para mantener el código fuente del proyecto y permitir el control de versiones.

Permitirá:

- Registrar cambios.
- Mantener versiones del código.
- Trabajar colaborativamente.
- Revisar modificaciones.
- Mantener trazabilidad entre código y trabajo realizado.

---

# 10. Matriz de Roles

## 10.1 Roles del Sistema

| Funcionalidad | Paciente | Estudiante | Coordinador | Super Administrador |
| --- | :---: | :---: | :---: | :---: |
| Registrar solicitud | ✓ | — | — | — |
| Seleccionar especialidad | ✓ | — | — | — |
| Iniciar sesión | — | ✓ | ✓ | ✓ |
| Ver solicitudes generales | — | — | ✓ | ✓ |
| Filtrar solicitudes | — | — | ✓ | ✓ |
| Priorizar solicitudes | — | — | ✓ | ✓ |
| Derivar pacientes | — | — | ✓ | ✓ |
| Ver pacientes derivados | — | ✓ | ✓ | ✓ |
| Ver pacientes de otros estudiantes | — | — | Según permisos | ✓ |
| Generar reportes | — | — | ✓ | ✓ |
| Gestionar usuarios | — | — | — | ✓ |
| Gestionar roles | — | — | — | ✓ |
| Gestionar especialidades | — | — | — | ✓ |
| Consultar auditoría | — | — | Lectura | Lectura |
| Modificar acciones de otro Coordinador | — | — | — | ✓ |

### Leyenda

- **✓** = Tiene permiso.
- **—** = No tiene permiso.
- **Según permisos** = El acceso dependerá de las reglas establecidas para el rol.
- **Lectura** = Puede consultar la información, pero no modificarla.

---

## 10.2 Descripción de los Roles

### Paciente

Es el usuario externo de la plataforma. Puede registrar una solicitud de atención y seleccionar la especialidad odontológica requerida. No necesita crear una cuenta para realizar la solicitud.

### Estudiante

Es un usuario interno autenticado. Puede visualizar únicamente los pacientes que le fueron derivados formalmente por un Coordinador.

No puede:

- Ver el listado general de pacientes.
- Ver pacientes asignados a otros estudiantes.
- Realizar derivaciones.
- Gestionar usuarios o roles.

### Coordinador

Es un usuario interno encargado de gestionar las solicitudes de atención.

Puede:

- Revisar solicitudes.
- Filtrar solicitudes.
- Priorizar solicitudes.
- Derivar pacientes a estudiantes.
- Generar reportes.
- Consultar información necesaria para realizar las derivaciones.

Un Coordinador no puede modificar, derivar o eliminar acciones realizadas por otro Coordinador del mismo nivel jerárquico.

### Super Administrador

Es el usuario con mayores privilegios dentro de la plataforma.

Puede:

- Gestionar usuarios.
- Gestionar roles.
- Gestionar especialidades.
- Administrar configuraciones.
- Supervisar la auditoría.
- Gestionar acciones administrativas de los Coordinadores.

---

# 11. Roles Scrum del Equipo

| Rol Scrum | Responsabilidad |
| --- | --- |
| Product Owner | Representar las necesidades del cliente, priorizar el Product Backlog y validar los resultados. |
| Scrum Master | Facilitar el proceso Scrum, apoyar al equipo y eliminar impedimentos. |
| Developers / Equipo de Desarrollo | Analizar, diseñar, implementar, probar y documentar la solución. |

Los integrantes del equipo deberán ser asignados explícitamente a estos roles dentro de Azure DevOps.

---

# 12. Arquitectura del Sistema

## 12.1 Descripción

La plataforma utilizará una arquitectura web compuesta principalmente por tres nodos:

1. Nodo de clientes.
2. Nodo de servidor de aplicación.
3. Nodo de base de datos.

La comunicación entre los usuarios y el servidor deberá realizarse mediante HTTPS/TLS.

## 12.2 Nodo 1 - Clientes

Corresponde a los dispositivos utilizados por los usuarios para acceder a la plataforma mediante un navegador web.

Los usuarios son:

- Paciente.
- Coordinador.
- Estudiante.
- Super Administrador.

### Paciente

Accede al portal público para registrar una solicitud.

### Coordinador

Accede al panel de gestión para revisar, priorizar y derivar solicitudes.

### Estudiante

Accede al panel restringido para visualizar los pacientes que le fueron derivados.

### Super Administrador

Accede al panel administrativo para gestionar usuarios, roles y especialidades.

---

## 12.3 Nodo 2 - Servidor de Aplicación

El servidor de aplicación contiene la lógica principal del sistema.

### Componentes

#### Portal Público

Permite a los pacientes registrar solicitudes.

#### Gestión de Solicitudes

Permite visualizar, filtrar y priorizar solicitudes.

#### Gestión de Derivaciones

Permite asignar solicitudes a estudiantes.

#### Autenticación

Permite validar las credenciales de los usuarios internos.

#### Autorización

Determina qué acciones puede realizar cada usuario.

#### RBAC

Controla el acceso según el rol del usuario.

#### Validación y Sanitización

Protege el sistema contra entradas maliciosas y datos inválidos.

#### Reportes

Genera estadísticas y listados para la gestión de solicitudes.

#### Auditoría

Registra las acciones relevantes realizadas dentro del sistema.

#### Administración

Permite gestionar usuarios, roles y especialidades.

---

## 12.4 Nodo 3 - Base de Datos Relacional

La base de datos almacenará persistentemente la información de la plataforma.

### Principales Entidades

- Usuarios.
- Roles.
- Permisos.
- Especialidades.
- Solicitudes.
- Derivaciones.
- Auditoría.
- Configuración del sistema.

Los datos sensibles deberán almacenarse protegidos mediante cifrado.

---

## 12.5 Flujo Principal

1. El paciente accede al portal público.
2. El paciente completa el formulario.
3. La información es enviada mediante HTTPS/TLS.
4. El servidor valida y sanitiza la información.
5. La solicitud es almacenada en la base de datos.
6. El Coordinador inicia sesión.
7. El sistema valida sus credenciales y permisos.
8. El Coordinador consulta las solicitudes pendientes.
9. El Coordinador filtra y prioriza las solicitudes.
10. El Coordinador selecciona un estudiante.
11. El sistema registra la derivación.
12. La acción queda registrada en la bitácora de auditoría.
13. El estudiante inicia sesión.
14. El sistema verifica su rol.
15. El estudiante visualiza únicamente los pacientes derivados hacia él.

---

## 12.6 Seguridad de la Arquitectura

La arquitectura considera los siguientes mecanismos:

- HTTPS/TLS para la comunicación.
- RBAC para el control de acceso.
- Cifrado de datos sensibles.
- Validación de entradas.
- Sanitización de información.
- Protección contra inyección SQL.
- Protección contra XSS.
- Bitácora de auditoría.
- Permisos a nivel de base de datos.
- Restricciones jerárquicas entre Coordinadores.
- Principio de mínimo privilegio.

---

## 12.7 Diagrama de Arquitectura

![Diagrama de Arquitectura](./images/arquitectura.png)

### Flujo General

**Usuarios → Internet → HTTPS/TLS → Servidor de Aplicación → Base de Datos Relacional**

El servidor de aplicación contiene los módulos de:

- Portal público.
- Gestión de solicitudes.
- Derivaciones.
- Vista del estudiante.
- Reportes.
- Autenticación.
- Autorización/RBAC.
- Validación y sanitización.
- Cifrado de datos.
- Auditoría.
- Administración.

---

# 13. Artefactos

## 13.1 Artefactos de Documentación

| Artefacto | Descripción | Estado |
| --- | --- | --- |
| Documento de inscripción | Documento inicial que define el proyecto, problema y objetivos. | Completado |
| Wiki del proyecto | Documentación central del proyecto. | En desarrollo |
| Requerimientos | Definición de requerimientos funcionales y no funcionales. | Completado |
| Matriz de roles | Definición de permisos y responsabilidades. | Completado |
| Arquitectura | Diagrama de arquitectura y nodos del sistema. | En desarrollo |

## 13.2 Artefactos de Diseño

- Diagrama de arquitectura.
- Diagrama de nodos.
- Diagrama de casos de uso.
- Diagrama entidad-relación.
- Modelo de base de datos.
- Diseño de interfaces.
- Modelo de roles y permisos.
- Flujos del sistema.

## 13.3 Artefactos de Desarrollo

- Código fuente.
- Scripts de base de datos.
- Configuración de la aplicación.
- Configuración de seguridad.
- Pruebas del sistema.
- Evidencias de funcionamiento.

## 13.4 Artefactos de Gestión

- Product Backlog.
- User Stories.
- Issues.
- Tasks.
- Sprint Backlog.
- Registro de avances.
- Evidencias de pruebas.
- Registro de errores.
- Asignación de responsables.
- Planificación de fechas.
- Registro de carga de trabajo.

---

# 14. Relación entre Requerimientos y Funcionalidades

| Requerimiento | Funcionalidad |
| --- | --- |
| REQ-01 | Módulo de Ingreso de Pacientes |
| REQ-02 | Módulo de Ingreso de Pacientes |
| REQ-03 | Motor de Seguridad y Auditoría |
| REQ-04 | Módulo de Coordinación y Derivación |
| REQ-05 | Módulo de Coordinación y Derivación |
| REQ-06 | Módulo del Estudiante |
| REQ-07 | Motor de Seguridad y Auditoría |
| REQ-08 | Motor de Seguridad y Auditoría |
| REQ-09 | Motor de Seguridad y Auditoría |
| REQ-10 | Motor de Seguridad y Auditoría |
| REQ-11 | Motor de Seguridad y Auditoría |
| REQ-12 | Módulo de Coordinación y Derivación |
| REQ-13 | Base de Datos |
| REQ-14 | Módulo de Administración |
| REQ-15 | Seguridad de Base de Datos |
| REQ-16 | Motor de Seguridad y Auditoría |

---

# 15. Seguridad - Security by Design

La seguridad será considerada como un aspecto transversal del proyecto y no únicamente como una funcionalidad adicional.

## Confidencialidad

Protección de los datos personales y antecedentes de salud mediante cifrado y control de acceso.

## Integridad

Validación de datos y controles de permisos para evitar modificaciones no autorizadas.

## Disponibilidad

La información deberá permanecer disponible para los usuarios autorizados.

## Autenticación

Los usuarios internos deberán autenticarse antes de acceder a las funcionalidades restringidas.

## Autorización

El sistema determinará qué información y acciones están disponibles para cada usuario mediante RBAC.

## Auditoría

Las acciones relevantes serán registradas para permitir la trazabilidad.

## Mínimo Privilegio

Cada usuario deberá contar únicamente con los permisos necesarios para realizar sus funciones.

---

# 16. Trazabilidad del Proyecto

La planificación del proyecto deberá mantener una relación directa entre sus diferentes elementos.

La trazabilidad será:

**Requerimiento → User Story → Task → Sprint → Responsable → Fecha → Resultado**

Por ejemplo:

**REQ-01 → US-01 Registrar solicitud → TASK-01 Diseñar formulario → Sprint 1 → Developer → Fecha planificada → Formulario implementado**

Esta estructura permitirá demostrar la relación entre la documentación de la Wiki y el trabajo gestionado mediante Azure DevOps.

---

# 17. Resumen de la Solución

La plataforma propuesta permitirá transformar el actual proceso presencial y manual de ingreso y derivación de pacientes en un flujo digital centralizado.

El paciente podrá registrar una solicitud mediante un portal público, mientras que los coordinadores podrán administrar, priorizar y derivar las solicitudes desde un panel centralizado. Los estudiantes tendrán acceso restringido únicamente a los pacientes que les hayan sido asignados.

La solución incorporará mecanismos de seguridad como HTTPS/TLS, RBAC, cifrado de datos sensibles, validación de entradas, auditoría y permisos a nivel de base de datos.

El desarrollo y seguimiento del proyecto se realizará mediante Azure DevOps, utilizando Wiki, Boards, Backlogs, Work Items, Sprints y Repos para mantener la trazabilidad entre los requerimientos, historias de usuario, tareas, responsables y resultados.

---