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

Durante el Sprint 4 se consolidó la integración final de los módulos de CultivaTech, con la implementación de los bounded contexts de Commercial (catálogo y pedidos) y Analytics (reportes, registros de cosecha y proyecciones) en el Back End, la compatibilidad del Front End con los servicios reales y el despliegue de la solución en Microsoft Azure. Estas implementaciones permiten a los agricultores consultar indicadores y proyecciones de cosecha, y a los clientes revisar el catálogo y realizar pedidos desde una URL pública.

| Team member | Github username | IAM / Profile | Responsability | Monitoring | Stock | Notifications | Documentation |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |:-------------:|
| Jean Pierre Condor Sandoval | `jeanpcs` | C | C |C  | C |L  |       C       |
| Jorge Manuel Retuerto Rodriguez | `Calin1407` | L |C|C  | C |C  |       L       |
| Maria Luisa Munayco Apolaya | `malumunayco` | - |L|C  | - |-  |       -       |
| Renzo Piero Santos Minaya | `RSSint` | C | C |C  | C |C  |       C       |
| Rosangela Karen Silva Hualpa | `amazcoffee2` | - |-|-  | - |-  |       C       |

## 5.2.4.3. Sprint Backlog 4

El objetivo principal de este Sprint es completar los servicios del Back End con los bounded contexts de Commercial (catálogo y pedidos) y Analytics (reportes, registros de cosecha y proyecciones), lograr la compatibilidad del Front End con los servicios reales del Back End y desplegar la solución completa en Microsoft Azure. Con ello, los agricultores pueden consultar indicadores y proyecciones de cosecha, los clientes pueden revisar el catálogo y realizar pedidos, y todos los usuarios acceden a CultivaTech desde una URL pública, sin instalaciones locales. A continuación se presenta el tablero del Sprint y la tabla de User Stories y tareas asignadas a cada integrante.

![screenshot](assets/chapter-05/sprint04-backlog.png){width=600px}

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

Trello: [https://trello.com/invite/b/68e2e3b5363e912eb6169b31/ATTI8996e7c25d0f30c436c9d391b2be57a3F8D1FA0B/product-backlog](https://trello.com/b/ihR2D0Jj)

## 5.2.4.4. Development Evidence for Sprint Review

Registro de commits representativos del trabajo realizado durante el Sprint 4 en los repositorios de la organización.

![evidence](assets/chapter-05/s4-commit01.png){width=600px}

![evidence](assets/chapter-05/s4-commit02.png){width=600px}

![evidence](assets/chapter-05/s4-commit03.png){width=600px}

![evidence](assets/chapter-05/s4-commit04.png){width=600px}

![evidence](assets/chapter-05/s4-commit05.png){width=600px}

![evidence](assets/chapter-05/s4-commit06.png){width=600px}

## 5.2.4.5. Execution Evidence for Sprint Review

Durante el Sprint 4 se realizó la integración del Front End de CultivaTech con los servicios REST del Back End, reemplazando los datos simulados utilizados en los sprints anteriores. Asimismo, se realizó el despliegue de la aplicación web en Azure Container Apps.

A continuación, se presentan las evidencias de ejecución de la aplicación web desplegada.

- Visualización del dashboard principal del agricultor, donde se presentan los terrenos registrados, dispositivos activos, productos publicados, alertas y el gráfico de evolución de la humedad del suelo.

![evidence](assets/chapter-05/s4-front01.png){width=600px}

- Monitoreo de dispositivos y visualización de lecturas de sensores agrícolas.

![evidence](assets/chapter-05/s4-front02.png){width=600px}

- Consulta del historial de lecturas de sensores agrícolas.

![evidence](assets/chapter-05/s4-front03.png){width=600px}

- Visualización de indicadores agrícolas y análisis estadístico de las lecturas de sensores mediante el bounded context Analytics, incluyendo la media, varianza, desviación estándar y gráficos de tendencias de humedad y nutrientes del suelo.

![evidence](assets/chapter-05/s4-front04.png){width=600px}

- Visualización del catálogo de productos agrícolas del módulo Commercial. Durante la prueba de ejecución, el catálogo no presentó productos disponibles para la cuenta de cliente utilizada.

![evidence](assets/chapter-05/s4-front06.png){width=600px}

- Visualización de la interfaz de inicio de sesión de CultivaTech, que permite a los usuarios autenticarse y acceder a las funcionalidades de la plataforma según el rol asignado.

![evidence](assets/chapter-05/s4-front07.png){width=600px}

## 5.2.4.6. Services Documentation Evidence for Sprint Review


Durante el Sprint 4 se completaron los RESTful Web Services con los bounded contexts de Commercial y Analytics, y la documentación OpenAPI generada con springdoc quedó publicada junto con el Back End desplegado en Azure Container Apps. La documentación puede consultarse en Swagger UI, donde cada endpoint puede ejecutarse con datos de muestra.

Swagger UI desplegado: [https://cultivatech-backend.salmonsand-1033f96b.mexicocentral.azurecontainerapps.io/swagger-ui/index.html]

Repositorio de Web Services: [https://github.com/OpenSource-GreenDream/CultivaTech-BackEnd.git]

Seguridad de los endpoints. El Back End usa autenticación con JWT. Los endpoints POST /api/v1/authentication/sign-up, POST /api/v1/authentication/sign-in y GET /api/v1/roles son públicos, igual que Swagger UI. Los endpoints GET /api/v1/users, POST /api/v1/roles y sus variantes requieren el rol ADMIN. El resto de endpoints requiere un token válido en el encabezado Authorization: Bearer <accessToken>. En Swagger UI el token se registra con el botón Authorize.


A continuación se presentan los endpoints desarrollados durante el sprint 4, junto con sus respectivas evidencias de documentación.

- Authentication

| Method | Path | Success | Declared errors |
|---|---|---------|-----------------|
| POST | `/api/v1/authentication/sign-up` | 201     | 400, 409        |
| POST | `/api/v1/authentication/sign-in` | 200     | -               |

- Analytics

| Method  | Path | Success | Declared errors |
|---------|---|---------|-----------------|
| POST    | `/api/v1/devices/{deviceId}/reports` | 201     | 400, 404        |
| GET     | `/api/v1/devices/{deviceId}/reports` | 200     | 404             |
| GET     | `/api/v1/devices/{deviceId}/statistics` | 200     | 400             |
| POST    | `/api/v1/harvest-records` | 201     | 400, 404        |
| GET     | `/api/v1/fields/{fieldId}/harvest-records` | 200     | 404             |
| POST    | `/api/v1/fields/{fieldId}/harvest-projections` | 201     | 400, 404        |
| GET     | `/api/v1/fields/{fieldId}/harvest-projections` | 200     | 404             |
| POST    | `/api/v1/fields/{fieldId}/harvest-simulations` | 200     | 400, 404        |

- Commercial

| Method | Path | Success | Declared errors |
|--------|---|---------|-----------------|
| GET    | `/api/v1/products` | 200     | -               |
| GET    | `/api/v1/products/{id}` | 200     | 404             |
| GET    | `/api/v1/products/{id}/producer` | 200     | 404             |
| POST   | `/api/v1/products` | 201     | 400             |
| PUT    | `/api/v1/products/{id}` | 200     | 400, 404        |
| DELETE   | `/api/v1/products/{id}` | 204     | 404             |
| GET    | `/api/v1/orders` | 200     | -               |
| GET   | `/api/v1/orders/{id}` | 200     | 404             |
| POST   | `/api/v1/orders` | 201     | 400, 404        |
| PATCH    | `/api/v1/orders/{id}/status` | 200     | 400             |

## 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se realizó el despliegue del Front End y Back End de CultivaTech mediante Azure Container Apps, permitiendo el acceso a la aplicación web y a los servicios de la API desde un entorno en la nube. A continuación, se presentan las evidencias del despliegue, los registros de ejecución de ambos contenedores y la validación del servicio de autenticación mediante Swagger.

**Implementación completada en Microsoft Azure**

![evidence](assets/chapter-05/s4-deployment01.jpeg){width=600px}

**Back End desplegado en Azure Container Apps**

![evidence](assets/chapter-05/s4-deployment02.jpeg){width=600px}

**Registros de ejecución del Back End**

![evidence](assets/chapter-05/s4-deployment03.jpeg){width=600px}

**Front End desplegado en Azure Container Apps**

![evidence](assets/chapter-05/s4-deployment04.jpeg){width=600px}

**Registros de ejecución del Front End**

![evidence](assets/chapter-05/s4-deployment05.jpeg){width=600px}

**Validación del endpoint de autenticación mediante Swagger**

![evidence](assets/chapter-05/s4-deployment06.jpeg){width=600px}

La prueba de autenticación realizada mediante Swagger obtuvo una respuesta HTTP 200 OK, evidenciando la disponibilidad del servicio de autenticación en el entorno desplegado.

**Enlaces de despliegue**

**Front End Deployment:**

https://cultivatech-frontend.salmonsand-1033f96b.mexicocentral.azurecontainerapps.io/

**Back End Swagger Deployment:**

https://cultivatech-backend.salmonsand-1033f96b.mexicocentral.azurecontainerapps.io/swagger-ui/index.html


## 5.2.4.8. Collaboration Insights during Sprint

**Front End – Contributors**

![Front End Contributors](assets/chapter-05/s4-collaboration01.png){width=600px}


**Back End – Contributors**

![Back End Contributors](assets/chapter-05/s4-collaboration02.png){width=600px}

## 5.3. Validation Interviews.

En esta sección se registran y explican las actividades de entrevistas de validación realizadas durante el proyecto. Las sesiones de validación consisten en entrevistas a usuarios de los segmentos objetivo que interactúan con la aplicación web de CultivaTech, manifestando sus observaciones y apreciaciones sobre las tareas asignadas.

## 5.3.1. Diseño de Entrevistas.

Para cada segmento objetivo se definieron los elementos a incluir en la sesión de validación, los cuales comprenden la aplicación web. A continuación se detallan las preguntas de introducción comunes a los tres segmentos y las preguntas de tarea correspondientes a cada uno de ellos.

### Preguntas de introducción (aplicables a los tres segmentos)

1. Buenos días/tardes, gracias por su tiempo. Desarrollamos CultivaTech, una web que conecta a productores agrícolas con compradores. ¿Nos autoriza a grabar la sesión con fines académicos?
2. ¿Podría decirnos su nombre completo, su edad y el distrito donde reside?

### Segmento 1: Agricultores

**Preguntas de tarea:**

1. ¿A qué cultivos se dedica y cómo controla hoy el estado de su terreno?
2. Al ver la pantalla principal, ¿qué comprende que puede hacer aquí?
3. Al registrarse e iniciar sesión, ¿qué pasos le resultaron claros y cuáles le generaron dudas?
4. Al registrar su perfil y un lote, ¿qué información le pidió el sistema y cuál le resultó difícil de completar?
5. En la sección de monitoreo, ¿cómo interpreta los valores de humedad y temperatura que se muestran para su lote?
6. Al configurar los umbrales de humedad y temperatura, ¿entendió para qué sirven y qué valores colocaría?
7. Al revisar las notificaciones, ¿le quedó claro qué alerta recibió y qué debía hacer?
8. Al consultar los indicadores y la proyección de cosecha, ¿qué información le resultó útil para planificar su siembra y cuál faltó?
9. Al registrar un insumo o actualizar su stock, ¿cómo fue la experiencia y qué mejoraría?
10. ¿Qué textos, íconos o botones le generaron dudas o le parecieron difíciles de entender?
11. ¿Cómo fue su experiencia al moverse entre secciones y regresar a vistas anteriores?
12. ¿Qué tan fácil le resultó usar la aplicación desde su celular o computadora, y qué ayuda (guías, ejemplos, mensajes) necesitaría para usarla sin temor a equivocarse?
13. ¿Qué elementos le darían más confianza en que los datos de sus sensores son reales y confiables?
14. ¿Qué funcionalidad agregaría para facilitar el cuidado de sus cultivos y por qué?

**User flows a validar:**

- Registro e inicio de sesión del agricultor.
- Creación del perfil y registro de un lote.
- Consulta del monitoreo de sensores por zona y configuración de umbrales de alerta.
- Consulta de notificaciones y alertas.
- Consulta de indicadores agrícolas y proyección de cosecha.
- Registro y actualización de stock de insumos.

### Segmento 3: Clientes B2B

**Preguntas de tarea:**

1. ¿A qué se dedica y qué productos agrícolas compra para su trabajo?
2. ¿Cómo elige a sus proveedores y qué dificultades tiene para conocer la procedencia de lo que compra?
3. Al ver esta pantalla principal, ¿qué comprende que puede hacer aquí?
4. ¿Cómo describiría la organización del catálogo y cómo encontró un producto?
5. Al revisar el detalle de un field o producto, ¿qué información de procedencia, trato o impacto ambiental le resultó útil y cuál faltó?
6. ¿De qué manera las calificaciones y comentarios de otros compradores influirían en su decisión de compra?
7. Al publicar un comentario o calificación, ¿cómo fue la experiencia y qué mejoraría?
8. ¿Qué filtros o formas de búsqueda necesitaría para encontrar productos más rápido?
9. ¿Qué textos, etiquetas o botones le generaron dudas?
10. ¿Cómo fue su experiencia al moverse entre secciones y regresar a vistas anteriores?
11. ¿Qué elementos le darían más confianza en que la información mostrada es real y verificable?
12. ¿Qué funcionalidad agregaría para facilitar su proceso de compra y por qué?

**User flows a validar:**

- Registro e inicio de sesión del cliente.
- Exploración del catálogo y búsqueda de productos.
- Revisión del detalle de un producto y su información de procedencia.
- Visualización de calificaciones y comentarios de otros compradores.
- Publicación de un comentario o calificación.

\newpage

## 5.3.2. Registro de Entrevistas.

* **Segmento 1: Agricultores**

    * **Entrevista 1:**

        * **Nombres:** Jairo Mathias
        * **Apellidos:** Santiago Atanacio
        * **Edad:** 20
        * **Distrito:** Miraflores, Lima
        * **Screenshot:**
          ![screenshot](assets/chapter-05/53.customer-interview1-1.png){width=600px}
        * **Video URL:** [https://upcedupe-my.sharepoint.com/:f:/g/personal/u202418405_upc_edu_pe/IgAE1h9M3LtJS5Gcd5CuAFUZATo9czMERWTdpNH0-yM6KGM?tdid=5ba91765-c696-4a5c-92c8-20f8691c585d](https://upcedupe-my.sharepoint.com/:f:/g/personal/u202418405_upc_edu_pe/IgAE1h9M3LtJS5Gcd5CuAFUZATo9czMERWTdpNH0-yM6KGM?tdid=5ba91765-c696-4a5c-92c8-20f8691c585d)
        * **Resumen:**
            * El entrevistado se dedica a los frutales y cultivos de campaña, que requieren bastante inversión de agua y abono. Hoy controla el estado de su terreno por experiencia, tocando la tierra para evaluar la humedad y observando las hojas, ya que enviar muestras al laboratorio le resulta costoso, por lo que suele notar los problemas cuando la planta ya se está perdiendo. Comprendió la pantalla principal como un espacio para controlar dispositivos, registros de cultivos y alertas recientes. Consideró claros el inicio de sesión, el registro del perfil y del lote, la interpretación de los valores de humedad y temperatura, la configuración de umbrales, las notificaciones y los indicadores de cosecha, y destacó la opción de cambiar el idioma a español. En el registro de insumos le pareció completo y sencillo el formulario, y solo tuvo una duda inicial con el campo de la URL de la imagen, que resolvió gracias al ejemplo mostrado. Valoró la navegación mediante el menú lateral, así como los ejemplos y mensajes de ayuda, y manifestó que usaría la aplicación. No consideró que hiciera falta algo adicional para confiar en los datos de los sensores, y como mejora propuso ver el estado de sus cultivos en tiempo real, por ejemplo con actualizaciones cada hora.
    
    * **Entrevista 2:**

        * **Nombres:** Gonzalo
        * **Apellidos:** Quintanilla
        * **Edad:** 21
        * **Distrito:** San Juan de Miraflores, Lima
        * **Screenshot:** 
          ![screenshot](assets/chapter-05/validation0102.png){width=600px}
        * **Video URL:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQCpp2p_UJusQo2XfU2TcSKbAYPyAdHUTzVyDfsMXPAINOQ](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQCpp2p_UJusQo2XfU2TcSKbAYPyAdHUTzVyDfsMXPAINOQ)
        * **Resumen**
          * Durante la entrevista de validación, se contactó con Gonzalo Quintanilla para evaluar el diseño, la usabilidad y las funcionalidades de la aplicación web CultivaTech. El entrevistado identificó como oportunidad de mejora la falta de un canal de comunicación directa con los agricultores, debido a que la interacción comercial depende únicamente del número de contacto proporcionado. Asimismo, destacó positivamente los gráficos generados a partir de las lecturas de dispositivos IoT, por facilitar la interpretación de los datos y el monitoreo de los campos de cultivo. En conclusión, la entrevista permitió identificar fortalezas de la plataforma y oportunidades de mejora en la experiencia del usuario.
    
* **Segmento 2: Proveedores**

    * **Entrevista 1:**

        * **Nombres:** Javier
        * **Apellidos:** Nuñez
        * **Edad:** 24
        * **Distrito:** San Martin, Lima
        * **Screenshot:** 
          ![screenshot](assets/chapter-05/interview0201.png){width=600px}
        * **Video URL:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQBw-044OVzCS5wvs-ptALx6Ac4409ongqtqowHZXhUm9NQ](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQBw-044OVzCS5wvs-ptALx6Ac4409ongqtqowHZXhUm9NQ)
        * **Resumen**
          * Durante la entrevista de validación, se contactó con Gonzalo Quintanilla para evaluar el diseño, la usabilidad y las funcionalidades de la aplicación web CultivaTech. El entrevistado identificó como oportunidad de mejora la falta de un canal de comunicación directa con los agricultores, debido a que la interacción comercial depende únicamente del número de contacto proporcionado. Asimismo, destacó positivamente los gráficos generados a partir de las lecturas de dispositivos IoT, por facilitar la interpretación de los datos y el monitoreo de los campos de cultivo. En conclusión, la entrevista permitió identificar fortalezas de la plataforma y oportunidades de mejora en la experiencia del usuario.

* **Segmento 3: Clientes B2B**

    * **Entrevista 1:**

        * **Nombres:** Carlos Alonso
        * **Apellidos:** Vargas Gamarra
        * **Edad:** 29
        * **Distrito:** Rimac, Lima
        * **Screenshot:**
          ![screenshot](assets/chapter-05/53.customer-interview1.png){width=600px}
        * **Video URL:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231c995_upc_edu_pe/IQDWegcI9g8gSZa-lxSRYmnIAfypTsW9RLMeH_BkM4uZN00?e=72vb52](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231c995_upc_edu_pe/IQDWegcI9g8gSZa-lxSRYmnIAfypTsW9RLMeH_BkM4uZN00?e=72vb52)
        * **Timing:**
        * **Resumen:**
            * El entrevistado se dedica a la compra de productos agrícolas para su negocio de distribución. Mencionó que le resulta difícil verificar la procedencia de los productos y que valora mucho las calificaciones y comentarios de otros compradores. Encontró intuitiva la organización del catálogo, pero sugirió agregar más filtros de búsqueda y mejorar la visibilidad de la información sobre el impacto ambiental de los productos. La experiencia al publicar un comentario fue positiva, aunque recomendó simplificar el proceso.


## 5.4. Video About-the-Product

El equipo GreenDream desarrolló el Video About-the-Product con el propósito de presentar CultivaTech, una plataforma web de agricultura inteligente que integra dispositivos IoT y herramientas de análisis de datos para facilitar la gestión de cultivos.

El video está dirigido principalmente a pequeños y medianos agricultores, así como a los visitantes de la Landing Page interesados en conocer la propuesta de valor y las principales funcionalidades de la solución.

![AboutTheProduct](assets/chapter-05/s4-figura1.png){width=600px}

**URL de Microsoft Stream:**

https://sl1nk.com/zha0gqi

**URL de YouTube:**

https://youtu.be/nFCuss6RHkA

**Timing:** 00:01:49 (1 minuto y 49 segundos).

## 5.5 About The Team

El Equipo GreenDream desarrollo el video About The Team con la finalidad de documentar la experiencia durante el desarrollo, destancando la participacion de sus miembros junto a retos a los que se enfrentaron durante el desarrollo del trabajo.

**URL de Microsoft Stream:**

[https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQA2sKabGgOOTaJS2WmPN6QfAfVHD_qdfCLTIj-2bZ_SI10?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JuhgUX](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318612_upc_edu_pe/IQA2sKabGgOOTaJS2WmPN6QfAfVHD_qdfCLTIj-2bZ_SI10?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JuhgUX)

**URL de YouTube:**

[https://youtu.be/8MVdQ_KMQMM](https://youtu.be/8MVdQ_KMQMM)