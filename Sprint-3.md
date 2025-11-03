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

# Casos de usabilidad  
## Prueba 2 – Traversabilidad de Menús (Participante: Hugo Alejandro)

##  Preguntas:
##  ¿Cuánto te demoraste en llegar a la parte de la página a la que querías ir?
##  ¿Cuántos clics hiciste para llegar allí?

Respuesta del participante (Hugo):

“La verdad fue muy fácil moverme entre los menús. No tuve que pensar demasiado. Entré, vi los botones, y literalmente en el primer intento llegué a la sección que quería. No sentí pérdida ni confusión. Diría que fueron como 2 clics para llegar a donde necesitaba.”

###  Comentario adicional / percepción personal:

“Algo que se agradece es que visualmente está ordenado — entonces no me toca estar adivinando rutas ni rebuscando dónde está cada cosa. Como todo está agrupado y etiquetado, la navegación se siente natural. Uno simplemente hace clic y ya está.”

Conclusión:
Hugo percibe la traversabilidad como muy fluida.
No tuvo barreras cognitivas ni pasos innecesarios.
Tiempo de llegada corto + pocos clics = navegación “sin fricción”.
### Link: 


#  Prueba 3 – Claridad de Menús (Participante: Valeria )

##  Pregunta:
##  ¿Cuántos intentos te tomó llegar al lugar al que querías acceder en la página?

Respuesta del participante:

“Me tomó solamente 1 intento. Los menús están visualmente muy claros y entendí de manera inmediata qué botón llevaba a cada sección. No sentí confusión al navegar.”

###  Comentario adicional de la participante:

“Encontré solo un detalle: hay un botón que casi no se alcanza a ver porque queda muy camuflado con el color del fondo. Funciona, pero visualmente podría mejorarse el contraste o el tamaño para que resalte mejor.”

Conclusión:
Valeria percibe la claridad de menús como alta, no tuvo problemas para identificar rutas dentro de la interfaz, pero sugiere un ajuste en visibilidad de uno de los botones para mejorar aún más la claridad visual del sistema.
### Link: 


