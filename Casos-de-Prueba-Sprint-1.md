# Diseño de casos de Pruebas Funcionales

## Casos de Prueba

| Tester             | Historia de usuario | Nombre de la HU                    | Test ID | Nombre del Test                          | Precondiciones | Paso | Acción                                                                 | Resultado esperado                                                                                  | Estatus    | Comentarios                                                                                     | Ambientes  |
|--------------------|-------------------|-----------------------------------|---------|-----------------------------------------|----------------|------|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------|------------|
| Sebastián Giraldo  | HU1               | Búsqueda de asuntos               | #01     | Búsqueda con coincidencia               | Ninguna        | 1    | Ingresar a la plataforma Unibot                                       | El usuario se redirecciona a la página de inicio de la plataforma                                    | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 2    | Ubicar la barra de navegación y dar click en la opción "Buscar"        | El usuario se redirecciona a la página de búsqueda                                                   | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 3    | Completar el nombre de una solicitud existente y dar click en búsqueda | La plataforma despliega las coincidencias existentes                                                 | Aprobado   | El buscador distingue el uso de las tildes, por lo que se deben incluir durante la búsqueda      | Computador |
| Sebastián Giraldo  | HU1               | Búsqueda de asuntos               | #02     | Búsqueda sin resultados                 | Ninguna        | 1    | Ingresar a la plataforma Unibot                                       | El usuario se redirecciona a la página de inicio de la plataforma                                    | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 2    | Ubicar la barra de navegación y dar click en la opción "Buscar"        | El usuario se redirecciona a la página de búsqueda                                                   | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 3    | Escribir una solicitud no existente y dar click en el icono de búsqueda | La plataforma muestra un mensaje de notificación informando que no se encontraron coincidencias      | Reprobado  | La plataforma despliega un menú vacío y no avisa al usuario el resultado fallido de la búsqueda | Computador |
| Sebastián Giraldo  | HU5               | Guardar asunto                    | #03     | Guardar solicitud importante           | Ninguna        | 1    | Ingresar a la plataforma Unibot                                       | El usuario se redirecciona a la página de inicio de la plataforma                                    | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 2    | Ubicar la barra de navegación y dar click en la opción "Buscar"        | El usuario se redirecciona a la página de búsqueda                                                   | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 3    | Ubicar una solicitud y dar click en el botón "Guardar Asunto"          | La solicitud se almacena correctamente en la bandeja principal del usuario para su posterior consulta | Reprobado  | El asunto es marcado como “favorito” pero no se puede consultar                                 | Computador |
| Sebastián Giraldo  | HU4               | Visualización de detalle          | #04     | Visualización de asunto                | Ninguna        | 1    | Ingresar a la plataforma Unibot                                       | El usuario se redirecciona a la página de inicio de la plataforma                                    | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 2    | Ubicar la barra de navegación y dar click en la opción "Buscar"        | El usuario se redirecciona a la página de búsqueda                                                   | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 3    | Seleccionar un asunto de la lista y abrir su detalle                   | Se despliega la tarjeta del asunto mostrando título, descripción, color y botones "Guardar Asunto" y "Link" | Aprobado   | Se valida que toda la información se muestre de forma clara y sin errores visuales              | Computador |
| Sebastián Giraldo  | HU2               | Filtrar asuntos                   | #05     | Filtrar por categoría                  | Ninguna        | 1    | Ingresar a la plataforma Unibot                                       | El usuario se redirecciona a la página de inicio de la plataforma                                    | Aprobado   | Ninguno                                                                                         | Computador |
|                    |                   |                                   |         |                                         |                | 2    | Ubicar la barra de navegación y dar click en la opción "Buscar"        | El usuario se redirecciona a la página de búsqueda                                                   | Aprobado   | Ninguno                                                                                         | Computador |

# Reporte de Errores – Plataforma Unibot

**Proyecto:** Unibot  
**Tester:** Sebastián Giraldo   

---

## Error 1 — Búsqueda sin resultados

**ID del Error:** BUG-001  
**Historia de Usuario:** HU1 – Búsqueda de asuntos  
**Caso de Prueba:** #02 – Búsqueda sin resultados  

**Descripción:**  
Al realizar una búsqueda con una palabra que no existe, la plataforma no muestra ningún mensaje informativo, dejando el espacio vacío y sin retroalimentación al usuario.

**Resultado Esperado:**  
Debe mostrarse un mensaje indicando que no se encontraron coincidencias.

**Resultado Obtenido:**  
La plataforma muestra una página vacía sin mensaje.

**Impacto:** Medio  
**Severidad:** Media  
**Estado:** Pendiente por corrección  

---

## Error 2 — Error al guardar asunto

**ID del Error:** BUG-002  
**Historia de Usuario:** HU5 – Guardar asunto  
**Caso de Prueba:** #03 – Guardar solicitud importante  

**Descripción:**  
Al intentar guardar un asunto desde los resultados de búsqueda, este se marca como favorito, pero no es posible visualizarlo o acceder después desde la bandeja principal.

**Resultado Esperado:**  
El asunto debería guardarse correctamente y poder consultarse posteriormente.

**Resultado Obtenido:**  
El asunto queda marcado pero no se puede consultar.

**Impacto:** Alto  
**Severidad:** Alta  
**Estado:** Pendiente por corrección  

---

## Observación — Sensibilidad a tildes en búsqueda

**ID del Hallazgo:** OBS-003  
**Historia de Usuario:** HU1 – Búsqueda de asuntos  
**Caso de Prueba:** #01 – Búsqueda con coincidencia  

**Descripción:**  
El buscador es sensible a tildes. Solo devuelve resultados si el usuario escribe correctamente las tildes (ejemplo: "admisión" vs "admision").

**Resultado Esperado:**  
El sistema debería permitir búsquedas sin tildes para mejorar la experiencia del usuario.

**Impacto:** Bajo  
**Severidad:** Baja (Mejora / Usabilidad)  
**Estado:** Recomendación de mejora  

---

## Resumen

| ID | Tipo | Estatus | Severidad | Descripción Breve |
|---|------|---------|-----------|-------------------|
| BUG-001 | Error funcional | Pendiente | Media | Sin mensaje al no encontrar resultados |
| BUG-002 | Error funcional | Pendiente | Alta | Guardado de asunto falla |
| OBS-003 | Observación | Mejora | Baja | Buscador sensible a tildes |

---

**Fin del reporte**
