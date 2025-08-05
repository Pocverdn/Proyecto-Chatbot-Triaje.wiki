# 1. Definición del Producto:
## 1. 1. Generalidades del Proyecto
### 1. 1. 1. Descripción del problema y su solución software
Día a día, la Escuela de Ciencias Aplicadas e Ingeniería de la Universidad EAFIT recibe solicitudes académicas que esperan ser atendidas por el área correspondiente. Sin embargo, el proceso se encuentra actualmente saturado, ya que solo una persona fue designada para gestionar todas las solicitudes. Como solución, proponemos implementar un software de triaje con un chatbot incorporado que realice seguimiento personalizado a cada petición y responda, de manera confiable y eficiente, las dudas más comunes de los usuarios.

### 1. 1. 2. Personas y roles del proyecto
| Integrante | Rol | Correo Institucional |
|--------------|--------------|--------------|
| Sebastián Giraldo Álvarez | Programador / Tester | sgiraldoa7@eafit.edu.co |
| Santiago Sánchez Carvajal | ScrumMaster / Programador | ssanchezc5@eafit.edu.co |
| Maximiliano Sánchez Lara | Arquitecto / Programador | msanchezl2@eafit.edu.co |
| Samuel Veléz Gaviria | Programador / Tester | svelezg8@eafit.edu.co |
| Kenia Margarita Toscano Vásquez | UX | kmtoscanov@eafit.edu.co |

### 1. 1. 3. Público objetivo y contexto

<img width="1004" height="613" alt="image" src="https://github.com/user-attachments/assets/8d740f70-0a1f-481a-898a-e32e3565ab42" />

* Eafitense: Usuarios principales del sistema. Registran solicitudes académicas, hacen consultas frecuentes y reciben seguimiento automatizado por parte del chatbot. Envían solicitudes, hacen preguntas al chatbot, reciben respuestas y seguimiento.

* Jefe de pregrado: Personal docente o administrativo que puede requerir canalización de solicitudes o consultar el estado de procesos académicos. Envían solicitudes o revisan el estado de las mismas.

* Gestor de solicitudes: Persona encargada actualmente de procesar las solicitudes. Con el nuevo sistema, se apoya en el software para clasificación automática y seguimiento. Consulta el panel de solicitudes triadas, responde manualmente solicitudes especiales y revisa métricas del sistema.

* Área de TI: Encargada del mantenimiento e integración del sistema con la infraestructura institucional. Realiza soporte técnico, actualizaciones y control de acceso al sistema.

### 1. 1. 4. Descripción del proceso de interacción

**Eafitense:**

<img width="274" height="821" alt="image" src="https://github.com/user-attachments/assets/32ee8bbd-9112-4f0d-923c-9df6332183b4" />

**Jefe de pregrado:**

<img width="301" height="767" alt="image" src="https://github.com/user-attachments/assets/5504cd3f-3aa7-4a15-b29b-c68455826c01" />

**Gestor de solicitudes:**

<img width="331" height="405" alt="image" src="https://github.com/user-attachments/assets/fdf8db29-08e7-40c0-8ab7-c1518edfdc5d" />

### 1. 1. 5. Glosario de términos

**Chatbot:** Programa de inteligencia artificial que simula una conversación con el usuario, ofreciendo asistencia automática para resolver dudas frecuentes o guiar en procesos.

**Solicitud Académica:** Petición realizada por un estudiante, profesor o personal académico para realizar un trámite o requerimiento dentro de la institución.

**Triaje:** Proceso automatizado de clasificación de solicitudes según su tipo, urgencia o prioridad, para optimizar la atención.

**Usuario Final:** Persona que interactúa directamente con el sistema (estudiantes, profesores, gestores).

**Gestor de Solicitudes:** Persona encargada de atender y responder las solicitudes que no puedan ser resueltas automáticamente por el sistema.

**Bandeja de Entrada:** Sección del sistema donde el gestor visualiza y organiza las solicitudes recibidas.

**Base de Datos:** Conjunto de información estructurada donde se almacenan solicitudes, respuestas, usuarios y estados.

**Autenticación:** Proceso por el cual se verifica la identidad del usuario para permitirle el acceso al sistema.

**Interfaz de Usuario:** Parte visible del sistema que permite al usuario interactuar con las funciones del software.

**Notificación:** Mensaje automático enviado al usuario para informarle sobre el estado o avance de su solicitud.

**Seguimiento:** Función del sistema que permite monitorear en tiempo real el estado y evolución de una solicitud.

**Prioridad:** Nivel de urgencia asignado a una solicitud, que influye en el orden de atención.

**Panel Administrativo:** Módulo del sistema destinado al personal gestor para administrar solicitudes, responderlas y generar reportes.

**Escalada:** Acción de derivar una solicitud a un nivel superior o a otra dependencia cuando no puede ser resuelta en el nivel actual.

**Sistema Académico:** Plataforma institucional que gestiona la información académica del estudiante (matrículas, notas, historial, etc.).

**Correo Institucional:** Medio oficial por el cual el sistema comunica estados y respuestas a los usuarios.

**Métrica de Desempeño:** Indicador que mide la eficiencia del sistema (por ejemplo, tiempo promedio de respuesta, número de solicitudes resueltas, etc.).


## 1. 2. Determinación de necesidades
### 1. 2. 1. Requisitos funcionales
Backlog: https://github.com/users/Pocverdn/projects/9/views/1

### 1. 2. 2. Exploración de antecedentes
En la brusquedad de programas parecidos encontramos:
Programas de third party que se podian poner embed en paginas ya existentes.

Que solucionaban 85% de las dudas de atención al cliente.

Con la capacidad de redirigir preguntas.

Con (supuestamente) servicio disponible las 24 horas.

Algunos de estos ya vienen con un sistema de triaje integrado, y otros se pueden integrar a triajes existentes.

Los triajes que podemos encontrar tienen la capacidad de manejar varios niveles, mandan notificaciones cuando un problema pasa de un nivel a otro y tienen settings que hacen que solo ciertos empleados puedan ver una parte del triaje.

## 1. 3. User Story Mapping y Backlog del Producto
### 1. 3. 1. Story Mapping

<img width="1682" height="746" alt="image" src="https://github.com/user-attachments/assets/7e396670-34cc-4e48-8d81-27c18c4efdf8" />

### https://miro.com/app/board/uXjVJYeyxko=

### 1. 3. 2. Backlog

### https://github.com/users/Pocverdn/projects/9/views/1

### 1. 3. 3. Sprint 1 Planning

### https://github.com/users/Pocverdn/projects/9/views/1

# 2. Diseño de la Arquitectura
## 2. 1. Alcance

## 2. 2. Dimensiones del sistema y Requisitos no funcionales

* La latencia de extremo a extremo para el procesamiento de trabajos debe ser aceptable dentro de una ventana de 1 a 3 minutos bajo carga normal.
* El sistema debe manejar miles de solicitudes por día sin degradación en la capacidad de respuesta.
* La computación por lotes debe priorizar las instancias Spot para minimizar los costos de procesamiento.
* Los costos de computación inactivos deben ser minimizados.
* Solo los servicios esenciales deben estar siempre en funcionamiento.
* Los servicios solo para administradores deben estar aislados mediante políticas de IAM o tokens de acceso limitados.
* Cada trabajo de trabajador debe ejecutarse en un entorno de computación aislado con permisos de IAM restringidos.
* Cada servicio (API, autenticación, procesamiento) debe estar aislado y ser desplegable de forma independiente (por ejemplo, utilizando contenedores o paquetes sin servidor).
* Todo acceso a datos y procesamiento de trabajos debe ser registrado con marcas de tiempo y contexto de usuario/servicio.
* El sistema debe soportar entornos de preparación con servicios de Batch/Lambda simulados para pruebas de integración.
* El sistema debe soportar conexiones https de punto a punto.

## 2. 3. Modelado del dominio
<img width="762" height="492" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/b28b15ec-988e-4986-ab86-f2b21898cc4d" />

## 2. 4. Descripción de los componentes
Route 53:
Servicio de DNS (Sistema de Nombres de Dominio) de AWS que se encarga de dirigir el tráfico entrante a los recursos apropiados. En esta arquitectura, Route 53 gestiona el dominio y enruta las solicitudes al API Gateway, asegurando alta disponibilidad y resolución rápida de nombres.
#
API Gateway:
Punto de entrada principal para las solicitudes externas (HTTP). Recibe las peticiones desde los clientes y las redirige a los servicios backend. Permite controlar el acceso, aplicar validaciones, limitar el tráfico y gestionar versiones de las APIs. Puede funcionar de forma síncrona o asincrónica.
#
Certificate Manager:
Servicio que gestiona y proporciona certificados SSL/TLS para habilitar la comunicación segura (HTTPS). Se integra automáticamente con otros servicios como API Gateway y ELB, garantizando que el tráfico esté cifrado y sea confiable.
#
Batch:
Servicio de procesamiento por lotes que permite ejecutar tareas de forma eficiente en contenedores gestionados o nodos EC2. Se utiliza para procesar cargas de trabajo pesadas o en segundo plano sin saturar la capa de API, escalando automáticamente según la demanda.
#
Nodos/Nodes:
Instancias de cómputo (EC2 u otros recursos) que ejecutan las tareas asignadas por AWS Batch. Estos nodos pueden escalar automáticamente según la cantidad de trabajos pendientes y pueden estar configurados para tareas específicas de procesamiento intensivo.
#
Dynamo DB:
Base de datos NoSQL completamente gestionada que se utiliza para almacenar de forma rápida y confiable el estado de las tareas, resultados procesados o información de control. Es altamente escalable y adecuada para arquitecturas orientadas a eventos o microservicios.
#
Elastic load balancer(ELB):
Balanceador de carga que distribuye el tráfico de red de manera uniforme entre múltiples nodos o servicios backend. Asegura alta disponibilidad, tolerancia a fallos y escalabilidad de la arquitectura, especialmente cuando se conectan servicios que procesan peticiones de forma directa.
## 2. 5. Diagrama de componentes del sistema
<img width="1721" height="1131" alt="Diagrama_arquitectura drawio" src="https://github.com/user-attachments/assets/89201dfb-d6a1-440a-83dd-57915bbfb2a8" />

# 3. Diseño de Interfaces
## 3. 1. Prototipo

## 3. 2. Prueba de prototipo