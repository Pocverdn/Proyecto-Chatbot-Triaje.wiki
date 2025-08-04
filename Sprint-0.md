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
1.El sistema debe escalar automáticamente los recursos de computación utilizando AWS Batch en respuesta a la demanda de carga de trabajo.
#
2.La latencia de extremo a extremo para el procesamiento de trabajos debe ser aceptable dentro de una ventana de 1 a 3 minutos bajo carga normal.
#
3.El sistema debe manejar miles de solicitudes por día sin degradación en la capacidad de respuesta.
#
4.La computación por lotes debe priorizar las instancias Spot para minimizar los costos de procesamiento.
#
5.Los costos de computación inactivos deben ser minimizados.
#
6.Solo los servicios esenciales deben estar siempre en funcionamiento.
#
7.Los servicios solo para administradores deben estar aislados mediante políticas de IAM o tokens de acceso limitados.
#
8.Cada trabajo de trabajador debe ejecutarse en un entorno de computación aislado con permisos de IAM restringidos.
#
9.Cada servicio (API, autenticación, procesamiento) debe estar aislado y ser desplegable de forma independiente (por ejemplo, utilizando contenedores o paquetes sin servidor).
#
10.Todo acceso a datos y procesamiento de trabajos debe ser registrado con marcas de tiempo y contexto de usuario/servicio.
#
11.El sistema debe soportar entornos de preparación con servicios de Batch/Lambda simulados para pruebas de integración.
#
12.El sistema debe soportar conexiones https de punto a punto.
## 2. 3. Modelado del dominio
<img width="762" height="492" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/b28b15ec-988e-4986-ab86-f2b21898cc4d" />

## 2. 4. Descripción de los componentes

## 2. 5. Diagrama de componentes del sistema
<img width="1721" height="1131" alt="Diagrama_arquitectura drawio" src="https://github.com/user-attachments/assets/89201dfb-d6a1-440a-83dd-57915bbfb2a8" />

# 3. Diseño de Interfaces
## 3. 1. Prototipo

## 3. 2. Prueba de prototipo