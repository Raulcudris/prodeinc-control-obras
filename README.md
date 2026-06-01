# Prodeinc Control Obras

**Prodeinc Control Obras** 

El proyecto busca centralizar en una sola plataforma los procesos operativos, administrativos y documentales de una empresa dedicada a la construcción de obras de ingeniería civil. Su propósito es mejorar la trazabilidad de la información, reducir procesos manuales, controlar el avance real de las obras y facilitar la toma de decisiones.

---

## 1. Descripción del proyecto

Actualmente, muchas empresas del sector de obras civiles gestionan su información mediante archivos de Excel, carpetas físicas, mensajes de WhatsApp, fotografías dispersas, reportes manuales y documentos independientes.

Esta forma de trabajo puede generar pérdida de información, poca trazabilidad, dificultad para consultar avances, retrasos en la toma de decisiones y falta de control sobre documentos, maquinaria, reportes y novedades de obra.

**Prodeinc Control Obras** propone una solución centralizada para administrar los procesos principales de una obra civil, permitiendo controlar:

* Órdenes de servicio.
* Sitios o puntos de trabajo.
* Planes de trabajo proyectados.
* Planes semanales.
* Reportes diarios.
* Novedades de obra.
* Evidencias fotográficas y documentales.
* Equipos y maquinaria.
* Proveedores.
* Documentos legales y técnicos.
* Vencimientos documentales.
* Indicadores de avance.
* Notificaciones y alertas.

---

## 2. Objetivo general

Desarrollar una plataforma web tipo ERP especializada en obras civiles, que permita gestionar, controlar y consultar información clave de los proyectos ejecutados por la empresa.

El sistema debe ayudar a responder preguntas como:

* ¿Qué órdenes de servicio están activas?
* ¿Dónde se está ejecutando cada trabajo?
* ¿Qué actividades fueron planeadas?
* ¿Qué debía ejecutarse durante la semana?
* ¿Qué se ejecutó diariamente?
* ¿Qué novedades ocurrieron en campo?
* ¿Qué evidencias respaldan el avance?
* ¿Qué maquinaria está asignada a cada trabajo?
* ¿Qué documentos están vencidos o próximos a vencer?
* ¿Cuál es el avance planeado frente al avance ejecutado?

---

## 3. Alcance inicial 

El MVP se enfocará en los módulos esenciales para controlar la operación diaria de una obra civil.

### Módulos iniciales

1. Control de obras.
2. Equipos y maquinaria.
3. Documentos de obra.
4. Evidencias.
5. Dashboard administrativo.
6. Usuarios básicos.
7. Reportes iniciales.

### Flujo principal del sistema

```text
Orden de servicio
   ↓
Sitio o punto de trabajo
   ↓
Plan de trabajo proyectado
   ↓
Plan semanal
   ↓
Reporte diario
   ↓
Novedades y evidencias
   ↓
Indicadores de avance
```

---

## 4. Arquitectura general

El sistema está planteado bajo una arquitectura de microservicios, usando Spring Boot para el backend y Next.js para el frontend.

```text
prodeinc-control-obras
├── backend
│   ├── msvc-config
│   ├── msvc-eureka
│   ├── msvc-gateway
│   ├── msvc-control-obras
│   ├── msvc-equipos-maquinaria
│   ├── msvc-documentos-obra
│   └── msvc-evidencias
├── frontend
│   └── dashboard-control-obras
└── docs
    ├── 01-contexto-proyecto.md
    ├── 02-arquitectura-general.md
    ├── 03-microservicios.md
    ├── 04-modelo-base-datos.md
    ├── 05-endpoints.md
    ├── 06-dashboard.md
    └── 07-despliegue.md
```

---

## 5. Microservicios iniciales

### `msvc-config`

Microservicio encargado de centralizar la configuración de los demás servicios mediante Spring Cloud Config.

#### Responsabilidades

* Leer configuración desde `config-data`.
* Exponer configuración por nombre de microservicio.
* Facilitar cambios de configuración sin modificar directamente cada servicio.

#### Puerto sugerido

```text
8089
```

---

### `msvc-eureka`

Microservicio encargado del descubrimiento y registro de servicios.

#### Responsabilidades

* Registrar microservicios activos.
* Permitir comunicación mediante nombres lógicos.
* Integrarse con Spring Cloud Gateway.

#### Puerto sugerido

```text
8761
```

---

### `msvc-gateway`

Microservicio encargado de exponer un punto único de entrada para el frontend.

#### Responsabilidades

* Enrutar peticiones hacia los microservicios.
* Gestionar CORS.
* Aplicar filtros de autenticación.
* Consumir servicios registrados en Eureka.

#### Puerto sugerido

```text
8088
```

#### Rutas iniciales

```text
/api/control-obras/**
/api/equipos-maquinaria/**
/api/documentos-obra/**
/api/evidencias/**
```

---

### `msvc-control-obras`

Microservicio principal del sistema.

#### Responsabilidades

* Órdenes de servicio.
* Sitios de trabajo.
* Planes de trabajo.
* Planes semanales.
* Reportes diarios.
* Novedades.
* Avance planeado vs. ejecutado.

#### Puerto sugerido

```text
6091
```

---

### `msvc-equipos-maquinaria`

Microservicio encargado del control de equipos y maquinaria.

#### Responsabilidades

* Tipos de equipos.
* Inventario de equipos.
* Maquinaria amarilla.
* Vehículos.
* Herramientas.
* Asignación de equipos.
* Estado operativo.
* Disponibilidad.

#### Puerto sugerido

```text
6092
```

---

### `msvc-documentos-obra`

Microservicio encargado de la gestión documental.

#### Responsabilidades

* Documentos legales.
* Documentos técnicos.
* Categorías documentales.
* Fechas de expedición.
* Fechas de vencimiento.
* Alertas documentales.
* Descarga y consulta de documentos.

#### Puerto sugerido

```text
6093
```

---

### `msvc-evidencias`

Microservicio encargado de administrar evidencias de obra.

#### Responsabilidades

* Fotos.
* Videos.
* Archivos.
* Evidencias asociadas a reportes diarios.
* Evidencias asociadas a novedades.
* URLs de almacenamiento.
* Metadatos.
* Ubicación GPS.

#### Puerto sugerido

```text
6094
```

---

## 6. Microservicios futuros

A medida que el sistema crezca, se podrán agregar los siguientes microservicios:

```text
msvc-proveedores
msvc-reportes-obra
msvc-catalogos-obra
msvc-usuarios-obra
msvc-notificaciones-obra
```

### `msvc-proveedores`

Gestionará proveedores de maquinaria, materiales y servicios.

### `msvc-reportes-obra`

Gestionará reportes consolidados, indicadores y tableros gerenciales.

### `msvc-catalogos-obra`

Gestionará catálogos como tipos de novedades, unidades de medida, estados de obra y tipos de documentos.

### `msvc-usuarios-obra`

Gestionará usuarios, roles, permisos y asignaciones.

### `msvc-notificaciones-obra`

Gestionará alertas por vencimientos, retrasos, novedades críticas y reportes pendientes.

---

## 7. Tecnologías utilizadas

### Backend

* Java 17.
* Spring Boot.
* Spring Cloud Config.
* Spring Cloud Netflix Eureka.
* Spring Cloud Gateway.
* Spring Data JPA.
* MySQL.
* Gradle.
* Docker.
* Actuator.
* HikariCP.

### Frontend

* React.
* Next.js.
* TypeScript.
* Axios.
* Material UI o Tailwind CSS.
* Dashboard administrativo.

### Infraestructura

* Docker Compose.
* GitHub.
* Configuración centralizada.
* API Gateway.
* Base de datos MySQL.
* Almacenamiento externo para archivos, como Firebase Storage, AWS S3 o equivalente.

---

## 8. Estructura recomendada por microservicio

Cada microservicio funcional debe mantener una estructura modular similar:

```text
src/main/java/com/system/modules/nombremodulo
├── api
├── dto
├── entity
├── repository
├── mapper
└── usecase
```

Ejemplo para `msvc-control-obras`:

```text
com.system.modules.controlobras
├── api
│   ├── OrdenServicioController.java
│   ├── SitioTrabajoController.java
│   ├── PlanTrabajoController.java
│   ├── PlanSemanalController.java
│   ├── ReporteDiarioController.java
│   └── NovedadObraController.java
│
├── dto
│   ├── EntyOrdenServicioDto.java
│   ├── EntySitioTrabajoDto.java
│   ├── EntyPlanTrabajoDto.java
│   ├── EntyPlanSemanalDto.java
│   ├── EntyReporteDiarioDto.java
│   ├── EntyNovedadObraDto.java
│   └── EntyControlObraResponse.java
│
├── entity
│   ├── EntyOrdenservicioma.java
│   ├── EntySitiotrabajomd.java
│   ├── EntyPlantrabajoma.java
│   ├── EntyPlansemanalmd.java
│   ├── EntyReportediarioma.java
│   └── EntyNovedadobrama.java
│
├── repository
│   ├── EntyOrdenservicioRepository.java
│   ├── EntySitiotrabajoRepository.java
│   ├── EntyPlantrabajoRepository.java
│   ├── EntyPlansemanalRepository.java
│   ├── EntyReportediarioRepository.java
│   └── EntyNovedadobraRepository.java
│
├── mapper
│   └── ControlObrasMapper.java
│
└── usecase
    ├── OrdenServicioService.java
    ├── SitioTrabajoService.java
    ├── PlanTrabajoService.java
    ├── PlanSemanalService.java
    ├── ReporteDiarioService.java
    └── NovedadObraService.java
```

---

## 9. Base de datos

Para la fase inicial se pueden manejar dos alternativas.

### Opción 1: Base de datos única

```text
db_prodeinc_obras
```

Con prefijos por módulo:

```text
obr_  -> control de obras
maq_  -> equipos y maquinaria
doc_  -> documentos de obra
evi_  -> evidencias
```



Esta opción es más cercana a una arquitectura de microservicios independiente, pero requiere mayor control de integración y despliegue.

Para iniciar el MVP se recomienda comenzar con una base única y separar posteriormente si el sistema crece.

---

## 10. Tablas iniciales sugeridas

### Control de obras

```text
obr_ordenservicio_ma
obr_sitiotrabajo_md
obr_plantrabajo_ma
obr_plansemanal_md
obr_reportediario_ma
obr_novedadobra_ma
```

### Equipos y maquinaria

```text
maq_tipoequipo_ma
maq_equipo_ma
maq_asignacionequipo_md
maq_estadoequipo_ma
```

### Documentos de obra

```text
doc_categoriadocumento_ma
doc_tipodocumento_ma
doc_documentoobra_ma
doc_vencimientodocumento_md
```

### Evidencias

```text
evi_tipoevidencia_ma
evi_evidencia_ma
evi_referencia_md
```

---

## 11. Endpoints iniciales sugeridos

### Control de obras

```text
POST   /api/control-obras/ordenes/create
GET    /api/control-obras/ordenes/pages
PUT    /api/control-obras/ordenes/update
PATCH  /api/control-obras/ordenes/changestatus

POST   /api/control-obras/sitios/create
GET    /api/control-obras/sitios/pages

POST   /api/control-obras/planes/create
GET    /api/control-obras/planes/pages
GET    /api/control-obras/planes/detail/{id}

POST   /api/control-obras/planes/semanas/create
GET    /api/control-obras/planes/semanas/by-plan/{planId}

POST   /api/control-obras/reportes/diarios/create
GET    /api/control-obras/reportes/diarios/by-week/{weekId}

POST   /api/control-obras/novedades/create
GET    /api/control-obras/novedades/by-report/{reportId}
```

### Equipos y maquinaria

```text
POST   /api/equipos-maquinaria/equipos/create
GET    /api/equipos-maquinaria/equipos/pages
PUT    /api/equipos-maquinaria/equipos/update
PATCH  /api/equipos-maquinaria/equipos/changestatus

POST   /api/equipos-maquinaria/tipos/create
GET    /api/equipos-maquinaria/tipos/pages

POST   /api/equipos-maquinaria/asignaciones/create
GET    /api/equipos-maquinaria/asignaciones/by-equipo/{equipoId}
```

### Documentos de obra

```text
POST   /api/documentos-obra/documentos/create
GET    /api/documentos-obra/documentos/pages
PUT    /api/documentos-obra/documentos/update
PATCH  /api/documentos-obra/documentos/changestatus

POST   /api/documentos-obra/categorias/create
GET    /api/documentos-obra/categorias/pages

GET    /api/documentos-obra/vencimientos/proximos
GET    /api/documentos-obra/vencimientos/vencidos
```

### Evidencias

```text
POST   /api/evidencias/create
GET    /api/evidencias/pages
GET    /api/evidencias/by-reference
PATCH  /api/evidencias/changestatus
```

---

## 12. Dashboard administrativo

El dashboard será la interfaz principal para usuarios administradores, supervisores y usuarios operativos.

### Vistas principales

```text
Panel principal
Órdenes de servicio
Sitios de trabajo
Planes de trabajo
Plan semanal
Reportes diarios
Novedades
Equipos y maquinaria
Asignaciones
Proveedores
Documentos de obra
Vencimientos
Evidencias
Reportes e indicadores
Usuarios y roles
Catálogos
Notificaciones
```

### Flujo visual principal

```text
Orden de servicio
   ↓
Sitio de trabajo
   ↓
Plan de trabajo
   ↓
Plan semanal
   ↓
Reporte diario
   ↓
Novedades + Evidencias
   ↓
Reportes de avance
```

---

## 13. Roles iniciales del sistema

```text
Administrador
Director de obra
Ingeniero residente
Supervisor
Operador
Auxiliar administrativo
Interventor
Usuario de consulta
```

### Administrador

Tiene acceso total al sistema.

### Director de obra

Consulta y supervisa planes, avances, novedades y reportes.

### Supervisor

Revisa reportes diarios, novedades y evidencias.

### Operador

Registra reportes diarios, novedades y evidencias.

### Usuario de consulta

Solo consulta indicadores y reportes autorizados.

---

## 14. Comandos Git iniciales

Crear estructura inicial del repositorio:

```bash
git clone https://github.com/TU_USUARIO/prodeinc-control-obras.git
cd prodeinc-control-obras

mkdir backend
mkdir frontend
mkdir config-data
mkdir docker
mkdir docs

git add .
git commit -m "chore: crear estructura inicial del proyecto"
git push origin main
```

Crear rama de desarrollo:

```bash
git checkout -b dev
git push -u origin dev
```

Crear rama para el primer microservicio:

```bash
git checkout -b feature/msvc-control-obras
```

---

## 15. Estrategia de ramas

El proyecto manejará una estrategia sencilla de ramas para facilitar el desarrollo inicial.

```text
main       -> versión estable
dev        -> integración de desarrollo
feature/*  -> nuevas funcionalidades
hotfix/*   -> correcciones urgentes
```

Ejemplos:

```text
feature/msvc-control-obras
feature/msvc-equipos-maquinaria
feature/dashboard-ordenes-servicio
feature/docker-compose-inicial
```

---

## 16. Orden recomendado de construcción

```text
1. Crear repositorio en GitHub.
2. Crear estructura de carpetas.
3. Crear documentación inicial.
4. Crear config-data.
5. Crear msvc-eureka.
6. Crear msvc-config.
7. Crear msvc-gateway.
8. Probar Eureka y Gateway.
9. Crear msvc-control-obras.
10. Crear entidad OrdenServicio.
11. Crear CRUD básico de OrdenServicio.
12. Registrar msvc-control-obras en Eureka.
13. Agregar ruta en Gateway.
14. Probar endpoint desde Gateway.
15. Crear SitioTrabajo.
16. Crear PlanTrabajo.
17. Crear PlanSemanal.
18. Crear ReporteDiario.
19. Crear NovedadObra.
20. Crear msvc-equipos-maquinaria.
21. Crear msvc-documentos-obra.
22. Crear msvc-evidencias.
23. Integrar frontend dashboard.
```

---

## 17. Primer objetivo técnico

El primer objetivo técnico es lograr la comunicación completa entre el cliente, el Gateway, Eureka, el microservicio principal y la base de datos.

```text
Frontend o Postman
   ↓
Gateway :8088
   ↓
Eureka
   ↓
msvc-control-obras :6091
   ↓
MySQL
```

Endpoint inicial sugerido:

```text
GET http://localhost:8088/api/control-obras/ordenes/pages
```

Si este flujo funciona, la base de la arquitectura estará correctamente implementada.

---

## 18. Variables de entorno sugeridas

```env
SERVER_PORT=6091

CONFIG_ENABLED=false
CONFIG_SERVER_URL=http://localhost:8089
CONFIG_FAIL_FAST=false

EUREKA_ENABLED=true
EUREKA_REGISTER=true
EUREKA_FETCH=true
EUREKA_DEFAULT_ZONE=http://localhost:8761/eureka/

DB_HOST=localhost
DB_PORT=3306
DB_NAME=db_prodeinc_obras
DB_USERNAME=root
DB_PASSWORD=

JPA_DDL_AUTO=update
JPA_SHOW_SQL=false
JPA_FORMAT_SQL=false
```

---

## 19. Estado actual del proyecto

El proyecto se encuentra en fase inicial de análisis, diseño y estructuración técnica.

Hasta el momento se han definido:

* Contexto funcional.
* Tipo de sistema.
* Alcance inicial.
* Microservicios del MVP.
* Arquitectura base.
* Flujo principal de obra.
* Vistas principales del dashboard.
* Estructura sugerida por microservicio.
* Endpoints iniciales.
* Estrategia de repositorio.
* Paso a paso de construcción.

---

## 20. Conclusión

**Prodeinc Control Obras** es un sistema tipo ERP vertical orientado a empresas de construcción de obras civiles.

Su principal valor es centralizar el control operativo, documental y administrativo de las obras, permitiendo mejorar la trazabilidad, reducir procesos manuales y facilitar el seguimiento del avance real de los proyectos.

La estrategia recomendada es iniciar con un MVP basado en cuatro microservicios principales:

* `msvc-control-obras`
* `msvc-equipos-maquinaria`
* `msvc-documentos-obra`
* `msvc-evidencias`

Posteriormente, el sistema podrá evolucionar hacia módulos más avanzados como proveedores, reportes gerenciales, usuarios, catálogos y notificaciones.

El desarrollo debe avanzar de forma progresiva, iniciando por la infraestructura base y luego construyendo primero el microservicio `msvc-control-obras`, ya que representa el núcleo funcional del sistema.
