## 5.2.4. Sprint 4

## 5.2.4.1. Sprint Planning 4.

| **Campo**                            | **Descripción**                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|:-------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Número**                           | Sprint 4                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Sprint Planning Background**       | Continuación del desarrollo del proyecto GreenDream, avanzando en la implementación de la aplicación web CultivaTech mediante el desarrollo de sus principales bounded contexts, la integración de servicios backend y la documentación técnica del proyecto.                                                                                                                                                                                                           |
| **Date**                             | 2026-11-28                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Time**                             | 10:00 a.m. - 12:00 p.m.                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Location**                         | Plataforma Google Meet                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Prepared by**                      | Jorge Manuel Retuerto Rodriguez                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Attendees**                        | Jean Pierre Condor Sandoval, Maria Luisa Munayco Apolaya, Renzo Piero Santos Minaya, Jorge Manuel Retuerto Rodriguez, Rosangela Karen Silva Hualpa                                                                                                                                                                                                                                                                                                                      |
| **Sprint n-3 Review Summary**        | Durante el Sprint 3 se implementaron en el Front End las vistas de los bounded contexts Community, Analytics y Commercial. En paralelo se inició el Back End, con los endpoints REST de Profile, Inventory, Notification, IAM, Community y Monitoring. El Front End seguía consumiendo datos simulados (mocks), pues los servicios del Back End aún no estaban integrados.                                                                                              |
| **Sprint n-3 Retrospective Summary** | Durante la retrospectiva del Sprint 3 se identificó la necesidad de mejorar la organización y trazabilidad del trabajo mediante una distribución más clara de las tareas y el uso de buenas prácticas de desarrollo para la integración de las funcionalidades del proyecto.                                                                                                                                                                                            |
| **Sprint 4 Goal**                    | Nuestro objetivo es ofrecer CultivaTech como un producto implementado y de acceso público (frontend, backend y base de datos) en la nube. Creemos que proporciona una experiencia integral y funcional a agricultores, clientes y proveedores, sin necesidad de configuración local. Esto se confirmará cuando un usuario pueda iniciar sesión desde el frontend implementado y los datos sean servidos por el backend y la base de datos MySQL implementados en Azure. |
| **Sprint 4 velocity**                | 72 Story Points (SP)                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Sum of Story Points**              | 143 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

## 5.2.4.2. Aspect Leaders and Collaborators

En este sprint, se definieron roles de liderazgo y colaboración para las diferentes áreas del proyecto.

| Team member | Github username | IAM / Profile | Responsability | Monitoring | Stock | Notifications | Documentation |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |:-------------:|
| Jean Pierre Condor Sandoval | `jeanpcs` | C | C |C  | C |L  |       C       |
| Jorge Manuel Retuerto Rodriguez | `Calin1407` | L |C|C  | C |C  |       L       |
| Maria Luisa Munayco Apolaya | `malumunayco` | - |L|C  | - |-  |       -       |
| Renzo Piero Santos Minaya | `RSSint` | C | C |C  | C |C  |       C       |
| Rosangela Karen Silva Hualpa | `amazcoffee2` | - |-|-  | - |-  |       C       |

## 5.2.4.3. Sprint Backlog 4

| User Story ID | User Story Title                       | Work-item / Task ID | Task Title | Estimation (Hours) | Assigned to                      | Status |
| :--- |:---------------------------------------| :--- | :--- |:------------------:|:---------------------------------|:-------|
| TS10 | Endpoint de Analytics                  | Task TS10.1 | Implementar aggregates AnalyticsReport, HarvestRecord y HarvestProjection |         5          | Santos Minaya, Renzo Piero       | Done   |
| TS10 | Endpoint de Analytics                  | Task TS10.2 | Implementar Commands y Queries de reportes, estadísticas de sensores y registros de cosecha |         6          | Santos Minaya, Renzo Piero       | Done   |
| TS10 | Endpoint de Analytics                  | Task TS10.3 | Implementar algoritmo de proyección y simulación de cosecha a partir de datos históricos |         6          | Santos Minaya, Renzo Piero       | Done   |
| TS10 | Endpoint de Analytics                  | Task TS10.4 | Implementar AnalyticsController y adaptador de telemetría desde Monitoring |         4          | Santos Minaya, Renzo Piero       | Done   |
| TS02 | Endpoint del Commercial                | Task TS02.1 | Implementar aggregates Product y Order con estados de pedido |         4          | Munayco Apolaya, Maria Luisa     | Done   |
| TS02 | Endpoint del Commercial                | Task TS02.2 | Implementar servicio de catálogo de productos y consulta del productor |         4          | Munayco Apolaya, Maria Luisa     | Done   |
| TS02 | Endpoint del Commercial                | Task TS02.3 | Implementar creación de pedidos y actualización de estado |         4          | Munayco Apolaya, Maria Luisa     | Done   |
| TS02 | Endpoint del Commercial                | Task TS02.4 | Implementar CommercialController con endpoints REST |         3          | Munayco Apolaya, Maria Luisa     | Done   |
| US24 | Visualización de Catálogo de Productos | Task 24.1 | Integrar listado de catálogo con la API de Commercial |         3          | Retuerto Rodriguez, Jorge Manuel | Done   |
| US25 | Visualización de Detalle de Producto   | Task 25.1 | Integrar detalle de producto y consulta del productor con la API |         3          | Retuerto Rodriguez, Jorge Manuel | Done   |
| US36 | Visualización de Indicadores Agrícolas | Task 36.4 | Reemplazar datos simulados por la API de Analytics en el dashboard |         4          | Retuerto Rodriguez, Jorge Manuel | Done   |
| US37 | Proyección de Cosechas                 | Task 37.4 | Reemplazar datos simulados por la API de proyecciones de cosecha |         4          | Retuerto Rodriguez, Jorge Manuel | Done   |
| TS13 | Despliegue en Azure Container Apps     | Task TS13.1 | Crear el servidor flexible de Azure Database for MySQL y configurar variables de entorno |         5          | Retuerto Rodriguez, Jorge Manuel | Done   |
| TS13 |  Despliegue en Azure Container Apps    | Task TS13.2 | Desplegar el Back End en Azure Container Apps |         4          | Condor Sandoval, Jean Pierre | Done   |
| TS13 | Despliegue en Azure Container Apps     | Task TS13.3 | Desplegar el Front End en Azure Container Apps y apuntarlo al Back End desplegado |         4          | Silva Hualpa, Rosangela Karen | Done   |
| TS13 | Despliegue en Azure Container Apps     | Task TS13.4 | Documentar evidencia de despliegue del Back End y documentación Swagger |         4          | Condor Sandoval, Jean Pierre     | Done   |
| TS13 | Despliegue en Azure Container Apps     | Task TS13.5 | Documentar evidencia de despliegue y ejecución del Front End |         3          | Silva Hualpa, Rosangela Karen    | Done   |

\newpage

## 5.2.4.6. Services Documentation Evidence for Sprint Review


Durante el sprint se desarrollo del Front End, se dirigio a la solución de la deuda tecnica encontrada en el sprint 2, y se implementaron nuevas views para los bounded Community, Analytics y Commercial.

Se hace observacion que se sigue usando Mocks para la representacion de
informacion de los servicios Back End. Debido a que el desarrollo de los endpoints REST del Back End siguen en proceso de implementacion, y se espera que para el siguiente sprint se pueda integrar los servicios del Back End al Front End.

Asimismo, se comenzo el desarrollo del Back End, implementando los endpoints REST de los bounded contexts de Profile, Inventory, Notification, IAM, Community y Monitoring. Implementando buenas practicas de Clean Architecture y Domain Driven Design para la implementacion de los bounded contexts.

A continuación se presentan los endpoints desarrollados durante el sprint 3, junto con sus respectivas evidencias de documentación.

- IAM
