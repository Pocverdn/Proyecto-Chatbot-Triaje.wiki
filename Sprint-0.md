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

<img width="1420" height="883" alt="image" src="https://github.com/user-attachments/assets/ad7a5e95-c81e-4fce-be84-916a1b15cd0a" />


### 1. 1. 4. Descripción del proceso de interacción

### 1. 1. 5. Glosario de términos

## 1. 2. Determinación de necesidades
### 1. 2. 1. Requisitos funcionales

### 1. 2. 2. Exploración de antecedentes

## 1. 3. User Story Mapping y Backlog del Producto
### 1. 3. 1. Story Mapping

### 1. 3. 2. Backlog

### 1. 3. 3. Sprint 1 Planning

# 2. Diseño de la Arquitectura
## 2. 1. Alcance

## 2. 2. Dimensiones del sistema y Requisitos no funcionales
* El sistema debe escalar automáticamente los recursos de computación utilizando AWS Batch en respuesta a la demanda de carga de trabajo.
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