# Sistema de Ingreso y Derivación de Pacientes — Facultad de Odontología UdeC
 
## 1. Descripción del Proyecto
 
El proyecto consiste en el desarrollo de un **prototipo de plataforma web segura** para digitalizar el proceso de ingreso y derivación de solicitudes de atención de pacientes en la Facultad de Odontología de la Universidad de Concepción.
 
Actualmente, el proceso de solicitud de atención se realiza de forma presencial, exclusivamente los días lunes a las 8:00 AM, sin diferenciación de urgencia ni especialidad requerida. Además, la derivación del paciente a un estudiante es completamente manual: el coordinador revisa cada caso, determina la especialidad y asigna un estudiante sin ningún sistema centralizado que respalde la decisión ni deje trazabilidad de ella.
 
La solución propuesta permitirá que los pacientes registren su solicitud mediante un portal web disponible en cualquier momento. Los coordinadores podrán revisar, filtrar y priorizar las solicitudes recibidas, para luego derivarlas formalmente a un estudiante según la especialidad correspondiente.
 
Dado que el sistema manejará información personal y antecedentes de salud, la seguridad se incorpora desde el diseño mediante control de acceso basado en roles, cifrado de datos sensibles, comunicación HTTPS/TLS, validación/sanitización de entradas y una bitácora de auditoría.
 
**Tipo de proyecto:** Prototipo académico, desarrollado con datos ficticios de prueba (nunca información real de pacientes).
 
## 2. Objetivo General
 
Desarrollar e implementar un prototipo de plataforma web segura para la gestión del ingreso y derivación de solicitudes de atención de pacientes en una facultad de odontología, garantizando el control de acceso basado en roles, la protección de los datos personales y de salud recopilados, y la trazabilidad de cada derivación, con el fin de reemplazar el actual proceso presencial y manual por un flujo digital, eficiente y seguro (*Security by Design*).
 
## 3. Objetivos Específicos
 
1. Digitalizar el ingreso de solicitudes de atención mediante un portal web disponible en cualquier momento.
2. Permitir la selección de la especialidad odontológica requerida al momento de solicitar atención.
3. Centralizar las solicitudes recibidas en un panel de gestión para los coordinadores, permitiendo filtrarlas y priorizarlas.
4. Implementar un mecanismo formal de derivación de pacientes hacia estudiantes, con registro de responsable y fecha.
5. Restringir el acceso de cada estudiante únicamente a los pacientes que le fueron derivados.
6. Implementar control de acceso basado en roles (Coordinador, Estudiante, Super Administrador).
7. Proteger los datos personales y antecedentes de salud mediante cifrado a nivel de campo.
8. Asegurar las comunicaciones entre cliente y servidor mediante HTTPS/TLS.
9. Validar y sanitizar toda la información ingresada por los usuarios para prevenir inyección SQL y XSS.
10. Registrar las acciones relevantes del sistema en una bitácora de auditoría de solo lectura.
11. Generar reportes de gestión (listado simple, estadístico con gráfico, y con filtros) sobre las solicitudes recibidas.
12. Implementar permisos a nivel del motor de base de datos mediante sentencias `GRANT`, además del control de acceso a nivel de aplicación.
## 4. Cliente Objetivo
 
**Cliente:** Facultad de Odontología de la Universidad de Concepción.
 
**Tipo de proyecto:** Cliente interno — Prototipo académico.
 
**Rubro:** Educación superior — Formación clínica odontológica.
 
**Área beneficiada:** Clínica odontológica docente de la Facultad, donde estudiantes en formación atienden pacientes bajo supervisión.
 
**Necesidades del cliente:**
- Recibir solicitudes de atención en cualquier momento, no solo los lunes.
- Centralizar y priorizar las solicitudes por especialidad.
- Formalizar la derivación de pacientes a estudiantes, con trazabilidad de quién derivó a quién y cuándo.
- Proteger los datos personales y de salud que se recopilan.
**Beneficio esperado:** Reducir la dependencia del proceso presencial, bajar la carga administrativa del coordinador y dar trazabilidad completa a cada derivación.
 
## 5. Usuarios de la Solución
 
| Rol | Tipo | Autenticación |
|---|---|---|
| **Paciente** | Usuario externo/público | No requiere cuenta |
| **Estudiante** | Usuario interno | Requiere login |
| **Coordinador** | Usuario interno | Requiere login |
| **Super Administrador** | Usuario interno con privilegios | Requiere login |
 
### Paciente
Registra su solicitud de atención indicando datos personales, motivo de consulta, especialidad requerida y antecedentes de salud. No necesita crear cuenta.
 
### Estudiante
Inicia sesión y consulta únicamente los pacientes que le fueron derivados por un Coordinador. No puede ver el listado general ni pacientes de otros estudiantes.
 
### Coordinador
Revisa, filtra y prioriza las solicitudes pendientes, y deriva formalmente cada una a un estudiante según especialidad. Un Coordinador no puede modificar ni eliminar acciones de otro Coordinador — esa facultad es exclusiva del Super Administrador.
 
### Super Administrador
Gestiona usuarios, roles y el catálogo de especialidades. Supervisa la bitácora de auditoría.
 
**Matriz de permisos:**
 
| Funcionalidad | Paciente | Estudiante | Coordinador | Super Admin |
|---|---|---|---|---|
| Registrar solicitud | ✓ | — | — | — |
| Iniciar sesión | — | ✓ | ✓ | ✓ |
| Ver solicitudes generales | — | — | ✓ | ✓ |
| Derivar pacientes | — | — | ✓ | ✓ |
| Ver pacientes derivados | — | ✓ (solo los propios) | ✓ | ✓ |
| Generar reportes | — | — | ✓ | ✓ |
| Gestionar usuarios/roles | — | — | — | ✓ |
| Modificar acciones de otro Coordinador | — | — | — | ✓ |
 
## 6. Requerimientos
 
### Requerimientos Funcionales
 
| ID | Descripción |
|---|---|
| REQ-01 | Registro público de solicitud (nombre, fecha de nacimiento, RUT, teléfono, motivo de consulta, especialidad, experiencia previa, antecedentes de salud personales y familiares), sin necesidad de cuenta. |
| REQ-02 | Selección de especialidad odontológica desde un listado predefinido: caries, periodoncia, operatoria, endodoncia, prótesis fija, prótesis removible, ortodoncia, implantología, cirugía. |
| REQ-03 | Autenticación segura para Coordinadores, Estudiantes y Super Administrador. |
| REQ-04 | Listado de solicitudes pendientes, filtrable por especialidad, fecha y estado. |
| REQ-05 | Derivación formal de una solicitud a un estudiante, registrando responsable y fecha/hora. |
| REQ-06 | El estudiante solo visualiza las solicitudes que le fueron derivadas. |
| REQ-07 | Control de acceso basado en roles (RBAC). |
| REQ-08 | Cifrado de datos sensibles (RUT, antecedentes de salud) en la base de datos. |
| REQ-09 | Comunicación cifrada mediante HTTPS/TLS. |
| REQ-10 | Validación y sanitización de entradas contra SQL Injection y XSS. |
| REQ-11 | Bitácora de auditoría de solo lectura (usuario, fecha, hora, acción). |
| REQ-12 | Reportes: listado simple, estadístico con gráfico, y con filtros. |
| REQ-13 | Persistencia de toda la información en una base de datos relacional. |
| REQ-14 | Panel de administración para gestionar usuarios, roles y especialidades. |
| REQ-15 | Seguridad a nivel de motor de BD mediante sentencias `GRANT` (el rol estudiante no tiene acceso general a todas las solicitudes). |
| REQ-16 | Restricción jerárquica: un Coordinador no puede modificar acciones de otro Coordinador. |
 
### Requerimientos No Funcionales
 
| ID | Descripción |
|---|---|
| RNF-01 | Seguridad incorporada desde el diseño (Security by Design). |
| RNF-02 | Confidencialidad de los datos personales y de salud. |
| RNF-03 | Integridad de los datos almacenados. |
| RNF-04 | Trazabilidad mediante bitácora de auditoría. |
| RNF-05 | Control de acceso según rol. |
| RNF-06 | Comunicaciones seguras (HTTPS/TLS). |
| RNF-07 | Datos sensibles almacenados cifrados. |
| RNF-08 | Validación y sanitización de entradas. |
| RNF-09 | Disponibilidad de la información para usuarios autorizados. |
| RNF-10 | Mantenibilidad: código organizado de forma modular (apps de Django separadas por dominio). |
 
## 7. Funcionalidades
 
### 7.1 Módulo de Ingreso de Pacientes
Formulario web público donde el paciente registra su solicitud y selecciona la especialidad. Los datos se validan en el servidor y viajan cifrados.
**Requerimientos relacionados:** REQ-01, REQ-02, REQ-09, REQ-10.
 
### 7.2 Módulo de Coordinación y Derivación
Panel del Coordinador: listado de solicitudes, filtros, priorización, selección de estudiante y registro de la derivación. Incluye generación de reportes.
**Requerimientos relacionados:** REQ-03, REQ-04, REQ-05, REQ-07, REQ-11, REQ-12.
 
### 7.3 Módulo del Estudiante
Panel restringido donde el estudiante ve solo sus pacientes derivados, con motivo de consulta y antecedentes relevantes.
**Requerimientos relacionados:** REQ-06, REQ-07.
 
### 7.4 Módulo de Administración
Panel del Super Administrador para gestionar usuarios, roles y catálogo de especialidades.
**Requerimientos relacionados:** REQ-14, REQ-15, REQ-16.
 
### 7.5 Motor de Seguridad
Componentes transversales usados por todos los módulos: autenticación, RBAC, cifrado, HTTPS/TLS, validación/sanitización y auditoría.
**Requerimientos relacionados:** REQ-07, REQ-08, REQ-09, REQ-10, REQ-11.
 
## 8. Tecnologías
 
Todas las tecnologías listadas son gratuitas o quedan cubiertas por el crédito de la cuenta **Azure for Students** del equipo — ninguna requiere pago adicional durante el semestre.
 
| Categoría | Tecnología concreta | Propósito / Justificación |
|---|---|---|
| **Backend** | Django (Python), versión 5.x | Framework con ORM incluido (protege automáticamente contra inyección SQL con consultas parametrizadas), sistema de autenticación y permisos ya construido, y panel de administración incorporado (Django Admin) que acelera el Módulo de Administración. |
| **Frontend** | Django Templates + HTML5/CSS3 + Bootstrap 5 (vía CDN) | Un solo proyecto Django renderiza sus propias vistas, sin necesidad de una API separada ni un framework de frontend adicional. El escape automático de Django en templates ayuda a prevenir XSS. |
| **Base de datos (desarrollo)** | MySQL Community Server (local, instalado con XAMPP o Docker) | 100% gratis, sin límites ni riesgo de costo durante el desarrollo y las pruebas con datos ficticios. |
| **Base de datos (producción)** | Azure Database for MySQL – Flexible Server | Cubierto por el crédito gratuito de Azure for Students; el nivel más básico (B1ms) tiene un costo bajo que el crédito del semestre cubre sin problema. |
| **Conector Django ↔ MySQL** | `mysqlclient` (pip install mysqlclient) | Driver oficial recomendado por Django para conectarse a MySQL. |
| **Cifrado de datos sensibles** | `django-encrypted-model-fields` (campo `EncryptedCharField`) | Cifra automáticamente el RUT y los antecedentes de salud antes de guardarlos en la BD. La clave de cifrado se guarda como variable de entorno, nunca en el código fuente. |
| **Comunicación cifrada** | HTTPS/TLS vía Azure App Service | Certificado SSL gratuito incluido de forma nativa al desplegar en Azure App Service. |
| **Control de acceso (RBAC)** | Grupos y permisos de `django.contrib.auth` | Se definen los grupos Coordinador, Estudiante y Super Administrador, reforzados con decoradores personalizados por vista (`@login_required` + verificación de grupo). |
| **Auditoría** | Modelo Django `AuditLog` + `signals` (`post_save`) | Registra automáticamente creación, lectura y derivación de solicitudes, usando solo herramientas ya incluidas en Django. |
| **Seguridad a nivel de motor de BD** | Sentencias `GRANT` en MySQL, ejecutadas como script SQL independiente | Django no administra permisos del motor, por lo que este script se corre una vez durante el despliegue para crear el usuario `estudiante` con permisos `SELECT` limitados. |
| **Reportes con gráfico** | Chart.js (vía CDN, renderizado en el template) | Más simple de integrar con Django templates que una librería de gráficos en Python, sin dependencias adicionales del lado del servidor. |
| **Hosting** | Azure App Service (tier básico, cubierto por crédito estudiante) | Despliegue del proyecto Django con SSL y pipeline de CI/CD desde Azure DevOps. |
| **CI/CD** | Azure DevOps Pipelines | Automatiza build y despliegue hacia Azure App Service. |
 
## 9. Arquitectura
 
La plataforma sigue una arquitectura **web monolítica de tres capas**, simple y suficiente para el alcance del prototipo:
 
1. **Capa de Cliente:** navegador web de cada usuario (Paciente, Coordinador, Estudiante, Super Admin), que se comunica con el servidor exclusivamente mediante HTTPS/TLS.
2. **Capa de Aplicación (Django):** contiene toda la lógica de negocio, organizada en apps internas de Django:
   - `pacientes` (Módulo de Ingreso)
   - `coordinacion` (Módulo de Coordinación y Derivación)
   - `estudiantes` (Módulo del Estudiante)
   - `administracion` (Módulo de Administración)
   - `seguridad` (autenticación, RBAC, cifrado, auditoría — usado de forma transversal)
3. **Capa de Datos:** base de datos relacional MySQL, que almacena usuarios, roles, especialidades, solicitudes, derivaciones y la bitácora de auditoría, con permisos `GRANT` configurados por rol.
**Flujo principal:**
1. El paciente completa el formulario público → los datos se validan y sanitizan → se guardan cifrados en la base de datos.
2. El coordinador inicia sesión → el sistema valida sus permisos vía RBAC → consulta, filtra y prioriza solicitudes → deriva un paciente a un estudiante → la acción queda en la bitácora de auditoría.
3. El estudiante inicia sesión → el sistema verifica su rol → visualiza únicamente los pacientes que le fueron derivados.
```
Usuarios (navegador) → HTTPS/TLS → Servidor Django (lógica + RBAC + auditoría) → MySQL (datos cifrados)
```
 
## 10. Herramientas
 
| Herramienta | Uso en el proyecto |
|---|---|
| **Azure DevOps Boards** | Gestión del Product Backlog, Issues (REQ-01 a REQ-16) y Tasks, con responsables, prioridad y esfuerzo asignados. |
| **Azure DevOps Sprints** | Organización del trabajo en sprints, cada uno con fecha de inicio/término, capacity y responsables definidos. |
| **Azure DevOps Wiki** | Documentación central del proyecto (este documento). |
| **GitHub** | Repositorio de código fuente y control de versiones, conectado a Azure Boards mediante la app "Azure Boards", permitiendo enlazar commits y Pull Requests a los work items (`AB#<id>`). |
| **GitHub Rulesets** | Protección de la rama `main`: exige Pull Request con al menos 1 aprobación antes de mergear, bloquea force-push y push directo. |
| **Django** | Framework principal de desarrollo backend y frontend. |
| **Azure App Service** | Hosting de la aplicación en producción, con despliegue vía pipeline CI/CD. |
 
## 11. Trazabilidad del Proyecto
 
La planificación mantiene una relación directa entre todos sus elementos:
 
**Requerimiento → Issue → Task → Sprint → Responsable → Fecha → Resultado**
 
Ejemplo:
`REQ-13 (Persistencia de datos) → Issue "REQ-13: Persistencia en base de datos relacional" → Task "Aprovisionar MySQL en Azure" → Sprint 1 → [Responsable] → Formulario e infraestructura de datos disponibles.`
 
Esta estructura permite verificar que cada línea escrita en esta Wiki tiene su equivalente exacto en el trabajo gestionado en Azure Boards y en el código del repositorio.
 
## 12. Limitaciones del Prototipo
 
- El paciente no puede modificar una solicitud ya enviada; debe generar una nueva o contactar a coordinación.
- No se contempla carga de archivos (radiografías, imágenes) en esta primera versión.
- El proyecto corresponde a un prototipo académico: para las pruebas se utilizan datos ficticios, nunca información de pacientes reales.