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
---
### HU-05. Nombre: Visualización del Trayecto de una Ruta

Como usuario móvil
quiero visualizar el trayecto completo de una ruta en el mapa
para conocer por dónde pasa antes de utilizarla.

## Contexto.
El usuario selecciona una ruta específica y desea conocer su recorrido geográfico.

## Descripción.
La aplicación debe mostrar en un mapa el trayecto completo de la ruta seleccionada mediante coordenadas.

## Criterios de aceptación.

El sistema muestra el recorrido de la ruta en el mapa.

El trayecto se visualiza de forma clara y continua.

El mapa se ajusta automáticamente al recorrido.

El sistema muestra un mensaje si no hay coordenadas disponibles.

## Reglas de negocio.

Las coordenadas deben estar previamente registradas en el sistema.

El mapa solo muestra información de la ruta seleccionada.

---

### HU-06. Nombre: Seguimiento de Ruta en Tiempo Real

Como usuario móvil
quiero visualizar en tiempo real la ubicación de una ruta
para estimar mejor mi tiempo de espera.

## Contexto.
El usuario ha seleccionado una ruta y desea conocer su ubicación actual mientras se encuentra en operación.

## Descripción.
La aplicación debe permitir mostrar en el mapa la ubicación en tiempo real de la ruta simulada o activa.

## Criterios de aceptación.

El sistema muestra la ubicación actual de la ruta en el mapa.

La posición se actualiza automáticamente en intervalos definidos.

El sistema indica cuando la ruta no está en servicio.

## Reglas de negocio.

La ubicación solo se muestra si la ruta está activa.

La información en tiempo real depende del backend.

## HU-07. Nombre: Autenticación de Conductores

**Como** conductor
**quiero** iniciar sesión con mi número de teléfono
**para** acceder a la aplicación y compartir mi ubicación.

## Contexto.
El conductor ya fue registrado por el administrador y desea acceder a la aplicación móvil para comenzar su jornada laboral.

## Descripción
El sistema permitirá a los conductores autenticarse mediante su número de teléfono y credenciales válidas.

## Criterios de aceptación:
 - El conductor puede ingresar su número de teléfono y contraseña.
 - El sistema valida las credenciales ingresadas.
 - El sistema muestra mensajes de error cuando los datos son incorrectos.
 - El conductor puede cerrar sesión correctamente.
 - El sistema mantiene la sesión activa hasta que el usuario cierre sesión.

## Reglas de negocio.
 - Solo conductores registrados pueden iniciar sesión.
 - El número de teléfono debe ser único por conductor.
 - La información debe almacenarse cifrada.

----

## HU-08. Nombre: Ingreso de Origen y Destino

**Como** usuario
**quiero** ingresar mi punto de origen y destino
**para** obtener opciones de transporte público disponibles.

## Contexto.
El usuario abre la aplicación y desea conocer cómo desplazarse entre dos ubicaciones específicas.

## Descripción
La aplicación permitirá ingresar direcciones manualmente o mediante geolocalización.

## Criterios de aceptación:
 - El usuario puede ingresar origen y destino manualmente.
 - El usuario puede seleccionar ubicación actual mediante GPS.
 - El sistema valida que los campos no estén vacíos.
 - El sistema muestra errores si la ubicación no es válida.

## Reglas de negocio.
 - La geolocalización debe solicitar permiso al usuario.
 - El sistema debe usar servicios de mapas externos para validar ubicaciones.
 



