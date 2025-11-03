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

Las ventajas que encontramos con el despliegue manual usando EKS

* Escalado horizontal según la demanda.
* Asegura disponibilidad y tolerancia a fallas.

<img width="1908" height="964" alt="image" src="https://github.com/user-attachments/assets/5a36a6a4-2c16-4034-9856-193836378a27" />

