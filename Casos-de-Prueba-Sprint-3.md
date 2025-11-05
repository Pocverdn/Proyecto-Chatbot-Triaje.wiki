# Diseño de casos de Pruebas Funcionales

## Casos de Prueba

| Tester            | Historia de usuario | Nombre de la HU                        | Test ID | Nombre del Test                            | Precondiciones                  | Paso | Acción                                                    | Resultado esperado                                                                                       | Estatus  | Comentarios                                      | Ambientes  |
|-------------------|--------------------|----------------------------------------|----------|---------------------------------------------|---------------------------------|------|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------|--------------------------------------------------|-------------|
| Sebastián Giraldo | HU7                | Registrar historial de procesos        | #08     | Guardar proceso de estudiante               | Usuario logueado                | 1    | Acceder al historial de procesos                          | La interfaz permite registrar un nuevo proceso                                                          | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU7                | Registrar historial de procesos        | #08     | Guardar proceso de estudiante               | Usuario logueado                | 2    | Completar los campos del proceso y guardar                | El sistema almacena correctamente el proceso en la base de datos                                         | Aprobado  | Validar confirmación de registro                | Computador |
| Sebastián Giraldo | HU8                | Acceder historial de procesos          | #09     | Visualizar procesos registrados             | Procesos existentes              | 1    | Acceder al historial de procesos                          | El sistema muestra la lista de procesos registrados por los usuarios                                    | Aprobado  | Validar que toda la información se muestre correctamente | Computador |
| Sebastián Giraldo | HU8                | Acceder historial de procesos          | #09     | Visualizar detalles del proceso             | Procesos existentes              | 2    | Seleccionar un proceso para ver detalles                  | Se despliega la información completa del proceso seleccionado                                           | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU14               | Responder procesos                     | #10     | Enviar respuesta a proceso                  | Administrador logueado           | 1    | Acceder al módulo de triaje y seleccionar un proceso       | Se muestra el detalle del proceso con los datos del estudiante                                          | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU14               | Responder procesos                     | #10     | Enviar respuesta a proceso                  | Administrador logueado           | 2    | Escribir y enviar una respuesta                            | El sistema envía el correo al estudiante y actualiza el estado del caso a “Respondido”                  | Aprobado  | Validar envío y actualización de estado          | Computador |
| Sebastián Giraldo | HU15               | Recibir notificación de proceso respondido | #09     | Notificación al usuario por correo          | Proceso respondido               | 1    | Responder un proceso desde la vista del administrador      | El usuario recibe un correo en su dirección registrada informando la respuesta                         | Aprobado  | Validar contenido y tiempo de envío              | Computador |
| Sebastián Giraldo | HU15               | Recibir notificación de proceso respondido | #09     | Notificación al usuario por correo          | Proceso respondido               | 2    | Revisar correo recibido                                    | El correo incluye mensaje claro sobre la actualización del caso                                        | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU17               | Obtener información de contacto         | #07     | Visualizar ubicación de la administradora   | Usuario logueado                 | 1    | Abrir la aplicación                                       | Se muestra texto con la ubicación física de la administradora en la parte inferior                     | Aprobado  | Verificar visibilidad del texto                  | Computador |
| Sebastián Giraldo | HU17               | Obtener información de contacto         | #07     | Visualizar ubicación de la administradora   | Usuario logueado                 | 2    | Revisar el contenido del texto                            | El texto contiene la dirección correcta y no interfiere con otros elementos de la interfaz              | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU18               | Recibir notificación proceso creado     | #06     | Notificación a administradora               | Caso creado por un estudiante    | 1    | Crear un proceso en el triaje                             | La administradora recibe un correo automático notificando el nuevo caso                                 | Aprobado  | Validar correo y dirección de destino            | Computador |
| Sebastián Giraldo | HU18               | Recibir notificación proceso creado     | #06     | Notificación a administradora               | Caso creado por un estudiante    | 2    | Verificar correo recibido por la administradora           | El contenido del correo indica que se ha registrado un nuevo caso                                       | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU19               | Responder encuesta de satisfacción      | #05     | Enlace de encuesta en notificación          | Caso respondido                  | 1    | Esperar correo de caso respondido                         | El correo incluye un enlace hacia la encuesta de satisfacción                                           | Aprobado  | Validar redirección del enlace                  | Computador |
| Sebastián Giraldo | HU19               | Responder encuesta de satisfacción      | #05     | Enlace de encuesta en notificación          | Caso respondido                  | 2    | Hacer clic en el enlace de la encuesta                    | El enlace redirige correctamente a la encuesta activa                                                   | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU21               | Ver estado del proceso                  | #03     | Consultar estado del proceso                | Usuario logueado con casos previos | 1    | Acceder a la sección “Mis procesos”                      | Se muestra la lista de procesos creados por el usuario con sus estados actuales                         | Aprobado  | Ninguno                                          | Computador |
| Sebastián Giraldo | HU21               | Ver estado del proceso                  | #03     | Consultar estado del proceso                | Usuario logueado con casos previos | 2    | Seleccionar un proceso para revisar detalles             | Se visualiza correctamente el estado (“En espera” o “Respondido”) del caso seleccionado                 | Aprobado  | Validar actualización dinámica del estado        | Computador |

# 🐞 Reporte de Errores – Plataforma Unibot

**Proyecto:** Unibot  
**Tester:** Sebastián Giraldo  
**Fecha:** _(colocar fecha)_  

---

## Error 1 — Fallo intermitente en notificación al estudiante

**ID del Error:** BUG-005  
**Historia de Usuario:** HU14 – Responder procesos  
**Caso de Prueba:** #10 – Enviar respuesta a proceso  

**Descripción:**  
Aunque el sistema actualiza el estado del proceso a “Respondido”, se evidencian casos donde el correo de notificación al estudiante no llega o presenta un retraso significativo.

**Resultado Esperado:**  
El estudiante debe recibir el correo inmediatamente junto con la actualización del estado del proceso.

**Resultado Obtenido:**  
El estado cambia correctamente, pero el correo no siempre llega o llega tarde.

**Impacto:** Alto  
**Severidad:** Alta  
**Estado:** Pendiente por corrección  

**Observaciones:**  
Revisar configuración SMTP/servicio de notificaciones y validar logs de correo.

---

## Error 2 — Correo a administradora llega como spam o con asunto vacío

**ID del Error:** BUG-006  
**Historia de Usuario:** HU18 – Notificación a administradora  
**Caso de Prueba:** #06 – Notificación automática al crear caso  

**Descripción:**  
Cuando el estudiante crea un proceso, el correo de notificación a la administradora se envía, pero en algunos casos se marca como spam o llega sin asunto.

**Resultado Esperado:**  
Correo visible e inmediato con asunto e información clara.

**Resultado Obtenido:**  
Correo llega a spam o con asunto vacío, afectando la notificación efectiva.

**Impacto:** Medio  
**Severidad:** Media  
**Estado:** Pendiente por corrección  

**Observaciones:**  
Verificar políticas de correo corporativo (SPF, DKIM, DMARC) y formato del asunto.

---

## Resumen

| ID | Descripción breve | Severidad | Estado |
|---|-------------------|-----------|--------|
| BUG-005 | Estudiante no recibe correo de respuesta | Alta | Pendiente |
| BUG-006 | Notificación a administradora llega como spam o sin asunto | Media | Pendiente |

---

**Fin del reporte**

