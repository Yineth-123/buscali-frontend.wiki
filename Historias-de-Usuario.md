# 🧩 Historias de Usuario

## HU-01.  Nombre:  Gestión de Conductores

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
- El sistema muestra mensajes de error cuando los datos son incorrectos o incompletos.
- El usuario puede cerrar sesión correctamente.
- El sistema debe permitir al administrador editar los datos de cada usuario.
- El sistema debe permitir al usuario eliminar usuarios.
- Todo usuario debe tener un número de teléfono celular.


### Reglas de negocio.
- validar que solo exista un usuario por cedula.
- El sistema debe crear una contraseña temporal para cada nuevo usuario.
- Los datos personales deben almacenarse cumpliendo estándares de seguridad y confidencialidad.

---

## HU-02. **Nombre: ** Gestión de Usuarios

**Como** Usuario
**quiero** registrarme en la app movil  
**para** conservar mis datos.

### Contexto.
El usuario desea crear una cuenta en la aplicación móvil para almacenar sus datos personales y poder acceder a las funcionalidades del sistema. El registro debe garantizar seguridad, unicidad y facilidad de uso.

### Descripción
El sistema permitirá que cualquier usuario interesado se registre en la aplicación móvil, almacenando sus datos personales de forma segura y validando que no exista duplicidad en la información.

### Criterios de aceptación:

- El usuario puede registrarse ingresando sus datos personales obligatorios.
- El sistema valida que el usuario no esté previamente registrado.
- El sistema muestra mensajes de error cuando los datos son incorrectos o incompletos.
- El usuario puede iniciar sesión con credenciales válidas después del registro.
- El usuario puede cerrar sesión correctamente.
- El sistema debe permitir al usuario editar sus datos personales.
- El sistema debe permitir al usuario eliminar su cuenta.
- Todo usuario debe registrar un número de teléfono celular.


### Reglas de negocio.
- validar que solo exista un usuario por cedula.
- El sistema debe crear una contraseña temporal para cada nuevo usuario.
- Los datos personales deben almacenarse cumpliendo estándares de seguridad y confidencialidad.
---

## HU-03. **Nombre: ** Seguimiento en Tiempo Real  

**Como** usuario autenticado  
**quiero** visualizar en el mapa la ubicación en tiempo real de las busetas disponibles  
**para** saber dónde se encuentran y estimar mejor mi tiempo de espera.  

### Contexto.  
El usuario ya ingresó su origen y destino y desea conocer no solo la ruta, sino también la ubicación actual de los vehículos que cubren ese trayecto. Los conductores registrados están compartiendo su ubicación desde la aplicación móvil.  

### Descripción  
La aplicación debe permitir al usuario visualizar en el mapa la ubicación en tiempo real de los conductores activos dentro de la ruta seleccionada.  

### Criterios de aceptación.  
- El sistema muestra en el mapa los vehículos disponibles.  
- La ubicación se actualiza automáticamente en intervalos definidos.  
- El usuario solo puede visualizar vehículos asociados a su trayecto.  
- El sistema indica cuando no hay vehículos disponibles en la ruta seleccionada.  
- Los vehículos se representan con marcadores visibles en el mapa.  

### Reglas de negocio.  
- Solo los conductores autenticados pueden compartir su ubicación.  
- La ubicación se transmite únicamente cuando el conductor tiene sesión activa.  
- La transmisión de ubicación se detiene cuando el conductor cierra sesión.  

---

## HU-04. **Nombre: ** Historial de Búsquedas  

**Como** usuario autenticado  
**quiero** consultar mis búsquedas recientes  
**para** acceder rápidamente a trayectos frecuentes sin tener que ingresarlos nuevamente.  

### Contexto.  
El usuario utiliza la aplicación de forma frecuente para desplazarse entre puntos habituales (ejemplo: casa – universidad, casa – trabajo) y necesita acceder rápidamente a rutas ya consultadas.  

### Descripción  
La aplicación debe almacenar las búsquedas realizadas por el usuario y permitir su consulta posterior desde una sección de historial.  

### Criterios de aceptación.  
- El sistema guarda automáticamente las búsquedas realizadas por el usuario.  
- El usuario puede visualizar una lista de sus búsquedas recientes.  
- El usuario puede seleccionar una búsqueda anterior para recalcular la ruta.  
- El usuario puede eliminar búsquedas individuales del historial.  
- El sistema muestra fecha y hora de cada búsqueda.  

### Reglas de negocio.  
- El historial está asociado a cada usuario autenticado.  
- Solo el usuario propietario puede visualizar su historial.  
- El sistema debe establecer un límite máximo de búsquedas almacenadas por usuario.  


HU-05. Nombre: Calificación del Servicio

Como usuario autenticado
quiero calificar el servicio recibido
para aportar información sobre la calidad del transporte.

Contexto.
Después de usar el transporte, el usuario desea evaluar su experiencia.

Descripción
El sistema permitirá registrar calificaciones y comentarios sobre el servicio.

Criterios de aceptación:
El usuario puede calificar con una escala (por ejemplo 1 a 5 estrellas).
El usuario puede agregar un comentario opcional.
El sistema guarda la calificación correctamente.
El usuario puede ver sus calificaciones anteriores.

Reglas de negocio.
Solo usuarios autenticados pueden calificar.
Cada viaje puede tener una única calificación por usuario.
Las calificaciones deben almacenarse de forma segura.

HU-06. Nombre: Administración de Rutas

Como administrador
quiero registrar y gestionar rutas de transporte
para mantener actualizada la información del sistema.

Contexto.
El administrador necesita crear nuevas rutas o modificar rutas existentes en el sistema web.

Descripción
El sistema permitirá la gestión completa de rutas desde el panel administrativo.

Criterios de aceptación:
El administrador puede crear rutas.
El administrador puede editar rutas existentes.
El administrador puede eliminar rutas.
El sistema valida que no existan rutas duplicadas.
El sistema muestra mensajes de confirmación.

Reglas de negocio.
Solo usuarios con rol administrador pueden gestionar rutas.
Cada ruta debe tener un identificador único.
Las rutas eliminadas no deben afectar historiales existentes.