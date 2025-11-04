# Casos de usabilidad  

## Prueba 1 – Responsividad del chatbot (Participante: Maximiliano Alvarez)

##  Preguntas:
* ¿Crees que el chatbot se demora mucho en enviar una respuesta?

### Respuesta del participante (Maximiliano):

"El inicio fue rápido y sencillo, pero la segunda pregunta que realicé fue muy lenta, deberían poner un mensaje de "Pensando..." para saber que la página no se bloqueó"

### Comentario adicional / percepción personal:

"Debería haber compatibilidad con el botón enter, para no estar peleando con el ratón cada vez que quiero hacer una pregunta"

### Conclusión:

* El programa debe de ser optimizado para generar las respuestas en un menor tiempo.
* Algunos, elementos de QOL deben ser añadidos para mejorar la experiencia de los usuarios.
* Debemos mejorar la precisión de las respuestas para el usuario.

### Link: https://youtu.be/6cIhrNvgVH8

## Prueba 2 – Traversabilidad de Menús (Participante: Hugo Alejandro)

##  Preguntas:
* ¿Cuánto te demoraste en llegar a la parte de la página a la que querías ir?
* ¿Cuántos clics hiciste para llegar allí?

### Respuesta del participante (Hugo):

“La verdad fue muy fácil moverme entre los menús. No tuve que pensar demasiado. Entré, vi los botones, y literalmente en el primer intento llegué a la sección que quería. No sentí pérdida ni confusión. Diría que fueron como 2 clics para llegar a donde necesitaba.”

###  Comentario adicional / percepción personal:

“Algo que se agradece es que visualmente está ordenado — entonces no me toca estar adivinando rutas ni rebuscando dónde está cada cosa. Como todo está agrupado y etiquetado, la navegación se siente natural. Uno simplemente hace clic y ya está.”

### Conclusión:
* Hugo percibe la traversabilidad como muy fluida.
* No tuvo barreras cognitivas ni pasos innecesarios.
* Tiempo de llegada corto + pocos clics = navegación “sin fricción”.

### Link: https://youtube.com/shorts/oHj5D0tpGvM 


##  Prueba 3 – Claridad de Menús (Participante: Valeria )

##  Pregunta:
* ¿Cuántos intentos te tomó llegar al lugar al que querías acceder en la página?

### Respuesta del participante:

“Me tomó solamente 1 intento. Los menús están visualmente muy claros y entendí de manera inmediata qué botón llevaba a cada sección. No sentí confusión al navegar.”

###  Comentario adicional de la participante:

“Encontré solo un detalle: hay un botón que casi no se alcanza a ver porque queda muy camuflado con el color del fondo. Funciona, pero visualmente podría mejorarse el contraste o el tamaño para que resalte mejor.”

### Conclusión:
* Valeria percibe la claridad de menús como alta, no tuvo problemas para identificar rutas dentro de la interfaz, pero sugiere un ajuste en visibilidad de uno de los botones para mejorar aún más la claridad visual del sistema.

### Link: https://youtube.com/shorts/EklNG9r8yms?feature=share 

## Prueba 4 – Llegada de Notificaciones del Triaje (Participante: Miguel Ángel Díaz)

### Preguntas:
* ¿Cuántas notificaciones perdidas o no vistas has tenido?
* ¿Cuántas veces las notificaciones te han obligado a detener lo que estabas haciendo?

### Respuesta del participante:

“En mi caso, no tuve notificaciones perdidas. Todas me aparecieron en el momento correcto. Además, las notificaciones no se sintieron intrusivas; no me bloquearon la pantalla ni me obligaron a detener lo que estaba haciendo. Simplemente aparecían y yo las veía de inmediato cuando llegaban.”

### Comentario adicional del participante:

“Me pareció muy buena la aplicación en general. Visualmente el diseño está bien logrado y la experiencia es intuitiva. Las notificaciones están integradas de una forma que no molestan, pero sí cumplen su función de informar.”

### Conclusión:
* Miguel percibe que las notificaciones del sistema llegan a tiempo, cumplen su propósito de informar y no interrumpen la experiencia. Además, no reporta notificaciones perdidas ni un comportamiento intrusivo.

### Link: https://youtube.com/shorts/yfQUp15brzg?feature=share 
### Link: https://youtube.com/shorts/sWOSoG-vGkA 

# Manual de usuario

### Manual de la plataforma: https://drive.google.com/file/d/1bQaeK9h8yvNFbknS0eoCbXMhGjjkQYv2/view?usp=sharing
### Manual del chatbot: https://drive.google.com/file/d/1qNmD0J3PZpXdwZWi4i5Ofimm5VInb_VP/view?usp=sharing

# Pruebas automáticas
## Caso de Prueba – Responder Asunto (Administrador)

###  Objetivo:
Validar que el administrador pueda ingresar al sistema, visualizar los procesos pendientes y responder un asunto, cambiando su estado correctamente.

###  Precondiciones:

- El usuario administrador existe y tiene credenciales válidas

- Existe al menos un asunto en estado pendiente

- El sistema está publicado y conectado a la fuente de datos 

<img width="1916" height="1079" alt="image" src="https://github.com/user-attachments/assets/f6fa165f-4e60-4efc-925a-b9bfd00389f5" />

## Caso de Prueba - Usuario normal completa Triaje Inteligente

### Objetivo: 
Registrar un caso por Triaje Inteligente con adjunto, enviarlo y validar que aparece en Seguimiento.

### Precondiciones:

- Usuario registrado y con credenciales válidas. 

- Existe conexión a Internet y permisos de archivos para adjuntar .zip/.rar.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/41c09167-d297-4caf-9046-564e44800e44" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/8c81bca3-c7fa-4d7d-b44c-e61f7b050a67" />

## Caso – Crear Asunto (Administrador)

### Objetivo:
Registrar un nuevo asunto que quede visible para los usuarios.

### Precondiciones:

- Existe usuario admin con credenciales válidas.

- App publicada y con conectividad.

- En Dashboard está disponible el botón Crear Asunto. 
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/164713ab-e414-4429-9634-d5a47f6a41ed" />
<img width="1919" height="229" alt="image" src="https://github.com/user-attachments/assets/2de6d424-8083-45c5-9bb8-f76ad02bb36e" />

## Caso de Prueba – Comenzar chat con LLM

### Precondiciones:

- Existe usuario

- App Desplegada

<img width="1419" height="454" alt="image" src="https://github.com/user-attachments/assets/963d0594-8314-4d13-b955-760dcde00137" />


# Despliegue de la aplicación

Nuestro proyecto cuenta con dos despliegues principales:

* La aplicación desarrollada en Power Apps, cuyo despliegue se realiza de manera automática.

* El chatbot, la cual se despliega manualmente por medio de AWS.

## Despliegue en Power Apps

El despliegue de la aplicación en Power Apps se realiza de forma automática mediante las herramientas de la plataforma. Microsoft gestiona el proceso de publicación, por lo que los cambios se actualizan en tiempo real para todos los usuarios, sin requerir intervenciones manuales adicionales.

Los pasos del despliegue se pueden consultar en la documentación de Microsoft: https://learn.microsoft.com/es-es/power-apps/maker/canvas-apps/save-publish-app

Algunas ventajas que encontramos al utilizar el servicio de despliegue automático son:

* Actualización continua según los cambios realizados.
* Integración con otras herramientas de Microsoft como Outlook o Teams.
* Entornos controlados para realizar pruebas (Estas fueron muy importantes para los protocolos de usabilidad).
* El sistema asegura la disponibilidad por lo que garantizamos que el sistema es deplegable.

## Despliegue en chatbot

El despliegue del componente del chatbot se realiza de forma manual utilizando contenedores Docker y el servicio EKS de AWS. Existen un total de cuatro servicios los cuales utilizaremos para la aplicación:

* rabbitmq: se encarga de la gestión de mensajería entre los distintos módulos del sistema.
* nextjs: contiene la interfaz de usuario desarrollada en Next.js, la cual se comunica con el backend a través del productor.
* producer: servicio intermedio que gestiona la lógica de envío y recepción de mensajes.
* worker: servicio encargado de procesar las tareas enviadas por el productor.

Para construir y ejecutar los contenedores se utiliza el siguiente comando: `docker-compose up --build -d`

Las ventajas que encontramos con el despliegue manual usando contenedores

* Escalado horizontal según la demanda.
* Asegura disponibilidad y tolerancia a fallas.

<img width="1908" height="964" alt="image" src="https://github.com/user-attachments/assets/5a36a6a4-2c16-4034-9856-193836378a27" />


