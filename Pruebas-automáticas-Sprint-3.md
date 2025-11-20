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