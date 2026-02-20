# 🧩 Historias de Usuario

## HU-01. **Nombre: ** Gestión de Conductores

**Como** Administrador 
**quiero** registrar desde el servidor nuevos conductores  
**para** que compartan su ubicación.

### Contexto.
El administrador ya ha ingresado al servicio web de la app y desea agregar nuevos conductores para que estos empiecen a compartir su ubicación para alimentar las rutas. En esta HU (conductor = usuario).

### Descripción
El servicio web debe permitir al administrador de la empresa registrar sus conductores.

### Criterios de aceptación:

- El administrador puede registrar Conductores por sus datos personales.
- El sistema valida que el Conductor no este anteriormente registrado.
- El usuario puede iniciar sesión con credenciales válidas.
- El sistema muestra mensajes de error cuando los datos son incorrectos.
- El usuario puede cerrar sesión correctamente.
- El sistema debe permitir al administrador editar los datos de cada usuario.
- El sistema debe permitir al usuario eliminar usuarios.
- Todo usuario debe tener un número de teléfono celular.


### Reglas de negocio.
- validar que solo exista un usuario por cedula.
- El sistema debe crear una contraseña temporal para cada nuevo usuario.


---

## HU-02. Gestión de Rutas

**Nombre:** Visualización de rutas óptimas  

**Como** usuario autenticado  
**quiero** ingresar mi ubicación y destino  
**para** conocer la ruta de transporte público más rápida y eficiente.

### Criterios de aceptación:

- El usuario puede ingresar el origen y el destino.
- El sistema muestra la ruta en el mapa.
- El sistema muestra el tiempo estimado del recorrido.
- El sistema resalta la mejor alternativa disponible.
- El sistema lista rutas adicionales.
