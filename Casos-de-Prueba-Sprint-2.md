# Diseño de casos de Pruebas Funcionales

## Casos de Prueba

| Tester            | Historia de usuario | Nombre de la HU              | Test ID | Nombre del Test                     | Precondiciones            | Paso | Acción                                                       | Resultado esperado                                                                 | Estatus   | Comentarios                                                     | Ambientes  |
|-------------------|--------------------|------------------------------|----------|--------------------------------------|----------------------------|------|---------------------------------------------------------------|------------------------------------------------------------------------------------|------------|-----------------------------------------------------------------|-------------|
| Sebastián Giraldo | HU6                | Ingresar cuenta institucional | #07      | Login con credenciales correctas     | Cuenta creada              | 1    | Abrir la plataforma Unibot                                   | El usuario ve la pantalla de login                                                | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU6                | Ingresar cuenta institucional | #07      | Login con credenciales correctas     | Cuenta creada              | 2    | Ingresar usuario y contraseña correctos                      | El sistema redirige a la vista según el rol (admin o estudiante)                  | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU6                | Ingresar cuenta institucional | #07      | Login con credenciales incorrectas   | Cuenta creada              | 3    | Ingresar usuario o contraseña incorrecta                     | El sistema muestra un mensaje de error indicando credenciales inválidas           | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU6                | Ingresar cuenta institucional | #07      | Acceso sin credenciales              | Ninguna                    | 4    | Intentar acceder sin credenciales                            | La plataforma no permite el acceso                                                | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU9                | Asignar nivel de importancia  | #10      | Asignar importancia a un asunto      | Asunto creado              | 1    | Acceder al formulario de creación/modificación de asunto     | Se muestra el campo de nivel de importancia                                       | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU9                | Asignar nivel de importancia  | #10      | Asignar importancia a un asunto      | Asunto creado              | 2    | Seleccionar un nivel (Verde, Amarillo, Rojo)                 | El nivel de importancia se guarda correctamente en la base de datos               | Aprobado   | Validar confirmación visual                                    | Computador |
| Sebastián Giraldo | HU9                | Asignar nivel de importancia  | #10      | Intentar guardar sin nivel asignado  | Asunto creado              | 3    | Intentar guardar asunto sin seleccionar nivel                | El sistema muestra mensaje de notificación solicitando asignar un nivel           | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU11               | Crear nuevo asunto            | #11      | Registrar nuevo asunto               | Ninguna                    | 1    | Abrir interfaz de agregar asunto                             | Se despliega el formulario de creación de asunto                                  | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU11               | Crear nuevo asunto            | #11      | Registrar nuevo asunto               | Ninguna                    | 2    | Completar formulario con todos los datos del asunto          | El sistema guarda correctamente el asunto en la base de datos                     | Aprobado   | Validar mensaje de confirmación visual                          | Computador |
| Sebastián Giraldo | HU11               | Crear nuevo asunto            | #11      | Intentar guardar con campos vacíos   | Ninguna                    | 3    | Intentar guardar asunto con campos vacíos                    | El sistema muestra mensaje de validación indicando los campos obligatorios        | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU13               | Asignar etiqueta de asunto    | #12      | Etiquetar un asunto                  | Asunto creado              | 1    | Acceder a la interfaz de modificación del asunto             | Se muestra el campo para asignar etiquetas                                       | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU13               | Asignar etiqueta de asunto    | #12      | Etiquetar un asunto                  | Asunto creado              | 2    | Asignar una o varias etiquetas al asunto                     | Las etiquetas se guardan correctamente en la base de datos                        | Aprobado   | Validar filtrado por etiquetas                                 | Computador |
| Sebastián Giraldo | HU13               | Asignar etiqueta de asunto    | #12      | Guardar sin etiquetas                | Asunto creado              | 3    | No asignar etiquetas y guardar                               | El sistema guarda el asunto sin etiquetas y muestra confirmación                  | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU16               | Modificar asuntos             | #13      | Actualizar un asunto existente       | Asunto creado              | 1    | Acceder a la interfaz de modificación                        | Se despliega el formulario con los datos actuales del asunto                      | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU16               | Modificar asuntos             | #13      | Actualizar un asunto existente       | Asunto creado              | 2    | Modificar los campos y guardar                               | El sistema actualiza correctamente la información en la base de datos             | Aprobado   | Validar confirmación visual y que los datos se reflejen correctamente | Computador |
| Sebastián Giraldo | HU22               | Dashboard de administrador    | #14      | Visualizar dashboard y funcionalidades | Admin logueado             | 1    | Acceder al dashboard                                         | Se despliega correctamente la interfaz del dashboard                             | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU22               | Dashboard de administrador    | #14      | Visualizar dashboard y funcionalidades | Admin logueado             | 2    | Ver botones de crear/modificar asunto                        | Los botones están disponibles y funcionales                                      | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU22               | Dashboard de administrador    | #14      | Visualizar dashboard y funcionalidades | Admin logueado             | 3    | Ver gráficos y procesos pendientes                           | Se muestran al menos dos gráficos y la sección de procesos pendientes             | Aprobado   | Validar que la información se actualice dinámicamente            | Computador |
| Sebastián Giraldo | HU23               | Llenar triaje inteligente     | #15      | Registrar solicitud de triaje         | Ninguna                    | 1    | Abrir formulario de triaje inteligente                       | Se muestra la interfaz del formulario con todos los campos obligatorios           | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU23               | Llenar triaje inteligente     | #15      | Registrar solicitud de triaje         | Ninguna                    | 2    | Completar todos los campos obligatorios y enviar             | El sistema valida los campos y almacena correctamente la solicitud                | Aprobado   | Validar mensaje de confirmación visual                          | Computador |
| Sebastián Giraldo | HU23               | Llenar triaje inteligente     | #15      | Registrar solicitud de triaje         | Ninguna                    | 3    | No completar campos obligatorios y enviar                    | El sistema bloquea el envío y muestra mensaje de validación                       | Aprobado   | Ninguno                                                         | Computador |
| Sebastián Giraldo | HU23               | Llenar triaje inteligente     | #15      | Registrar solicitud de triaje         | Ninguna                    | 4    | Adjuntar documentos y enviar                                 | Los archivos se guardan correctamente y pueden ser accedidos                      | Aprobado   | Validar acceso a archivos posteriormente                       | Computador |
| Sebastián Giraldo | HU23               | Llenar triaje inteligente     | #15      | Registrar solicitud de triaje         | Ninguna                    | 5    | No aceptar tratamiento de datos y enviar                     | El sistema no permite enviar la solicitud                                         | Aprobado   | Ninguno                                                         | Computador |

# Reporte de Validación – Plataforma Unibot

**Proyecto:** Unibot  
**Tester:** Sebastián Giraldo  

---

## Resumen General

| Estado | Cantidad |
|---|---|
| Casos ejecutados | 19 |
| Casos aprobados | 19 |
| Casos reprobados | 0 |
| Observaciones | 1 |

La funcionalidad probada corresponde a módulos clave como autenticación, creación y modificación de asuntos, asignación de atributos (prioridad, etiquetas), dashboard administrativo y triaje inteligente.

No se identificaron fallas funcionales durante las pruebas.

---

## Funcionalidades Validadas

| Módulo | Resultado | Observación |
|---|---|---|
Login institucional | ✅ Correcto | Manejo adecuado de credenciales correctas e incorrectas |
Asignar nivel de importancia | ✅ Correcto | Confirmación visual recomendada para mejor UX |
Crear nuevo asunto | ✅ Correcto | Mensajes de validación funcionan |
Asignar etiquetas | ✅ Correcto | Filtrado recomendado para futura validación |
Modificar asuntos | ✅ Correcto | Datos se actualizan correctamente |
Dashboard administrador | ✅ Correcto | Gráficos y botones funcionales |
Triaje inteligente | ✅ Correcto | Validaciones completas y manejo de archivos |

---

## Observación General (sin impacto crítico)

**ID:** OBS-004  
**Funcionalidad:** Etiquetas - HU13  
**Descripción:**  
Se recomienda validar el funcionamiento de filtrado por etiquetas en futuras pruebas, asegurando que las etiquetas asignadas sean visibles como criterio de búsqueda.

**Severidad:** Baja  
**Impacto:** Usabilidad / Validación futura  
**Estado:** Recomendación  

---

## Conclusión

El sistema cumple con los criterios funcionales evaluados según los casos de prueba ejecutados.  
No se identificaron defectos en esta ronda.

> La plataforma se encuentra estable para continuar pruebas adicionales o pasar a ambiente superior.

---

**Fin del reporte**

