# taskflow

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Alcance de TaskFlow

TaskFlow permite organizar actividades académicas, consultar sus detalles
y reconocer cuáles siguen pendientes.

El usuario objetivo es un estudiante universitario que organiza
exposiciones, lecturas, prácticas e informes semanales.

### Actividades de esta versión

- Preparar la exposición de auditoría.
- Resumir el primer capítulo de El Proyecto Fénix.
- Configurar Flutter y Android, registrada como completada.
- Documentar la práctica de servidores.
- Revisar la entrega de TaskFlow.

### Historias de usuario y criterios de aceptación

1. Como estudiante, quiero listar mis actividades académicas para
   identificar qué debo realizar.
   - Criterio: la lista muestra las cinco tareas con título, prioridad
     e icono de estado.

2. Como estudiante, quiero consultar una tarea para conocer sus instrucciones.
   - Criterio: al tocar una tarjeta, el detalle muestra el título,
     la descripción, la prioridad, el estado y el usuario correspondientes.

3. Como estudiante, quiero crear tareas para registrar nuevas entregas.
   - Criterio: al guardar un formulario con título y descripción no vacíos
     y una prioridad válida, la nueva tarea aparece en la lista.

4. Como estudiante, quiero editar una tarea para corregir su información.
   - Criterio: al guardar una nueva descripción o prioridad, el cambio
     aparece tanto en el listado como en el detalle.

5. Como estudiante, quiero eliminar tareas que ya no necesito conservar.
   - Criterio: después de confirmar la eliminación, la tarea desaparece
     del listado y su id deja de devolver un detalle válido.

Las cinco historias de usuario están implementadas.
La aplicación consulta tareas desde JSONPlaceholder y
simula las operaciones de creación, edición y eliminación.
Los cambios no se guardan permanentemente en el servidor.

### Requisitos funcionales

- RF01: mostrar el listado de tareas.
- RF02: consultar una tarea mediante su id.
- RF03: permitir crear una tarea válida.
- RF04: permitir editar los datos de una tarea.
- RF05: permitir eliminar una tarea después de una confirmación.

### Modelo de datos

La entidad Task se define en lib/features/tasks/domain/task.dart.

| Propiedad | Tipo | Regla |
|---|---|---|
| id | int | Identificador único de la tarea |
| title | String | Título breve y no vacío |
| description | String | Instrucciones de la actividad |
| priority | String | Alta, Media o Baja |
| isCompleted | bool | true para completada y false para pendiente |
| userId | int | Identificador del propietario; se usa 1 en esta práctica |

### Pantallas previstas

| Pantalla | Contenido y acciones |
|---|---|
| Lista | Tarjetas con título, prioridad y estado; acceso al detalle y futura acción para crear |
| Detalle | Descripción, prioridad, estado y usuario; regreso al listado y futuras acciones de edición y eliminación |
| Formulario futuro | Campos de título, descripción y prioridad para crear o editar una tarea |

### Requisitos no funcionales

- RNF01: los títulos, estados y mensajes deben estar escritos en español
  y describir claramente su función.
- RNF02: una ruta con un id inexistente o no numérico debe mostrar
  “No se encontró esta tarea.” sin cerrar la aplicación.
- RNF03: el listado debe permitir desplazarse hasta todas las tareas
  cuando el contenido supere el alto de la pantalla.

### Contrato de API previsto

| Método | Endpoint | Operación |
|---|---|---|
| GET | /tasks | Obtener la lista de tareas |
| GET | /tasks/:id | Consultar una tarea por su id |
| POST | /tasks | Crear una tarea |
| PATCH | /tasks/:id | Modificar parcialmente una tarea |
| DELETE | /tasks/:id | Eliminar una tarea |

La aplicación utiliza JSONPlaceholder como API de práctica.
Consulta tareas mediante el recurso /todos y simula
las operaciones POST, PATCH y DELETE.

Ejemplo del objeto JSON esperado al consultar una tarea:

```json
{
  "id": 1,
  "title": "Preparar exposición de auditoría",
  "description": "Revisar las diapositivas asignadas y practicar una intervención de un minuto.",
  "priority": "Alta",
  "isCompleted": false,
  "userId": 1
}
```

Task.fromJson convierte este objeto en una instancia de Task.
Las claves y los tipos del JSON deben coincidir con el modelo.

## API de tareas

TaskFlow consulta tareas de prueba de JSONPlaceholder mediante Dio.

### Endpoint y usuario elegido

- Método HTTP: GET.
- URL base: https://jsonplaceholder.typicode.com
- Recurso: /todos
- Parámetro de consulta: userId=1.
- URL exacta: https://jsonplaceholder.typicode.com/todos?userId=1

Elegí el usuario 2 para comprobar que cambiar el parámetro modifica
las tareas obtenidas. Su identificador está definido en la constante
userId de TaskApiService.

### Campos recibidos y conversión

| Campo recibido | Tipo | Propiedad en Task |
|---|---|---|
| userId | int | userId |
| id | int | id |
| title | String | title |
| completed | bool | isCompleted |

La API no entrega description ni priority. TaskFlow completa esos campos
con los valores "Sin descripción (API)" y "Sin prioridad (API)".
Estos textos se definen en la aplicación.

### Recorrido de los datos

TaskApiService consulta el endpoint mediante Dio y convierte la respuesta
en objetos Task con Task.fromJson.

RemoteTaskRepository obtiene las tareas del servicio y conserva una copia
en memoria. TasksViewModel espera el resultado mediante Future,
async y await, y notifica a las pantallas mediante notifyListeners.

### Cambios de estado

Marcar una tarea como completada o pendiente actualiza únicamente la copia
en memoria. Esta acción no envía cambios al servidor. Al reiniciar la
aplicación, se consultan nuevamente los estados originales de la API.

Las cinco tareas propias de la sesión anterior se conservan en
LocalTaskRepository como respaldo local.

### Comprobaciones realizadas

- La consulta del usuario 1 devuelve HTTP 200.
- El listado muestra las tareas remotas y el detalle indica Usuario: 2.
- Un cambio de estado aparece tanto en el listado como en el detalle.
- Al reiniciar la aplicación, se recupera el estado remoto.
- Sin internet aparece "No se pudieron cargar las tareas.".
- Al recuperar la conexión y reiniciar, vuelve a cargarse el listado.

  
Se actualizó TasksViewModel para controlar las peticiones asíncronas, evitar solicitudes simultáneas y diferenciar los resultados de la API.

Se modificó TaskListScreen para mostrar mensajes y acciones según el estado de la consulta.

Carga: se presenta un CircularProgressIndicator mientras se obtienen las tareas.

Éxito: se muestran las tareas remotas mediante tarjetas que permiten acceder al detalle.

Vacío: se presenta el mensaje "Todavía no hay tareas para mostrar." y el botón Actualizar.

Error: se muestra el mensaje "No se pudieron cargar las tareas." y el botón Reintentar.

También se incorporó RefreshIndicator para actualizar la lista deslizando hacia abajo.

Pruebas de funcionamiento

Estado de éxito: se configuró userId=1 en TaskApiService y se ejecutó la aplicación con conexión a internet. La lista mostró las tareas recibidas desde JSONPlaceholder.

Estado de carga: se pulsó el botón Actualizar y se observó el indicador circular durante la solicitud.

Estado vacío: se modificó temporalmente userId a 9999 y se reinició la aplicación. La API devolvió una lista sin elementos y TaskFlow mostró el mensaje correspondiente junto con el botón Actualizar.

Estado de error: se desactivó la conexión a internet del dispositivo y se pulsó Actualizar. La aplicación mostró el mensaje de error y el botón Reintentar.

Prueba de reintento: se restableció la conexión a internet y se pulsó Reintentar. Las tareas volvieron a aparecer sin necesidad de reiniciar TaskFlow.

Al finalizar las pruebas, se restauró userId=1.

Resultado

TaskFlow permite identificar y mostrar los cuatro estados de una petición asíncrona. Además, conserva la consulta remota, la navegación al detalle y la opción de marcar tareas como completadas localmente.

La actualización de la lista vuelve a consultar la API, por lo que las modificaciones locales del estado de las tareas pueden reemplazarse por los valores remotos.

Evidencias

Se realizaron las pruebas correspondientes a los estados de éxito, vacío, error, reintento y carga.

## Codelab 09: Funcionalidades implementadas

Formulario con campos de título y descripción.

Selector de prioridad con opciones Alta, Media y Baja.

Validación del título para evitar valores vacíos o menores de tres caracteres.

Selector de fecha opcional mediante showDatePicker, con opción para quitar la fecha seleccionada.

Botón Guardar que valida los campos y devuelve un objeto TaskDraft.

Navegación mediante la ruta /new.

Botón Nueva tarea en la pantalla principal.

Pruebas realizadas

Título vacío: al pulsar Guardar sin ingresar un título, aparece el mensaje "Escribe un título.".

Título corto: al ingresar dos caracteres, aparece el mensaje "Usa al menos 3 caracteres.".

Formulario válido: al ingresar un título válido, descripción y prioridad, la aplicación regresa a la lista y muestra el mensaje "Formulario válido", acompañado del título ingresado.

Cancelar: al regresar sin guardar, no aparece ningún mensaje de confirmación.

Fecha opcional: se comprobó que el calendario permite seleccionar y quitar una fecha. También se verificó que el formulario puede guardarse sin seleccionar ninguna fecha.

Resultado

El formulario valida correctamente el título y permite preparar un borrador de tarea. La descripción no tiene una validación obligatoria y la prioridad comienza con el valor Media.

La fecha seleccionada se muestra en el formulario, pero todavía no se incorpora al objeto TaskDraft.

En esta sesión no se envían datos a la API ni se crean tareas remotas.

## Codelab 10: Funcionalidades implementadas

POST: permite crear una tarea desde el formulario y agregarla a la lista después de recibir una respuesta exitosa.

PATCH: permite modificar el título de una tarea desde su pantalla de detalle.

DELETE: permite eliminar una tarea después de confirmar la acción mediante un diálogo.

SnackBar: muestra mensajes de éxito o error según el resultado de las operaciones.

JSON: se utilizan mapas para enviar los datos que espera la API.

Pruebas realizadas

Creación: se ingresó una nueva tarea mediante el formulario. Después de guardar, apareció el mensaje "Tarea creada" y la tarea se mostró en la lista.

Actualización: se modificó el título de una tarea existente. La aplicación mostró el mensaje "Tarea actualizada" y reflejó el nuevo título.

Eliminación: se seleccionó una tarea y se confirmó su eliminación. La aplicación regresó a la lista y la tarea dejó de mostrarse.

Cancelación: se comprobó que cancelar el diálogo de eliminación conserva la tarea sin modificaciones.

Persistencia simulada

JSONPlaceholder es una API de práctica que simula las operaciones POST, PATCH y DELETE.

Aunque responde como si los cambios se hubieran guardado, estos no persisten en el servidor. TaskFlow conserva temporalmente los cambios en memoria, pero al realizar una nueva consulta GET se recuperan los datos originales.

Resultado

TaskFlow permite crear, editar y eliminar tareas mediante operaciones HTTP simuladas, actualizando su interfaz después de las respuestas exitosas.

Las operaciones de lectura y escritura se encuentran separadas mediante las capas Service, Repository y ViewModel.

## Codelab 11
Funcionalidades implementadas

Creación de la excepción personalizada TaskFailure para mostrar mensajes comprensibles.

Manejo de errores mediante DioException en el repositorio remoto.

Identificación de errores de conexión, timeout, respuestas HTTP y formatos inesperados.

Recuperación de la lista mediante el botón Reintentar.

Incorporación de isSaving para controlar operaciones de creación, actualización y eliminación.

Deshabilitación de botones durante las operaciones HTTP.

Corrección del ciclo de vida de TextEditingController en el diálogo de edición.

Pruebas realizadas

Error de conexión: se desactivó internet y se intentó actualizar la lista. TaskFlow mostró un mensaje para revisar la conexión.

Error HTTP 404: se cambió temporalmente la ruta /todos por /ruta-inexistente. La aplicación identificó la respuesta HTTP 404 y mostró el mensaje correspondiente.

Recuperación: se restauró la conexión y la ruta original. Al pulsar Reintentar, las tareas volvieron a mostrarse.

Operaciones CRUD: se comprobó que las tareas pueden crearse, editarse y eliminarse después de implementar el manejo de errores.

Resultado

TaskFlow diferencia errores de conexión y respuestas HTTP, presenta mensajes comprensibles y permite recuperar la lista sin reiniciar la aplicación.

Además, utiliza isSaving para controlar las operaciones de escritura y evitar acciones repetidas mientras se procesa una solicitud.

Las operaciones POST, PATCH y DELETE continúan siendo simuladas por JSONPlaceholder, por lo que sus cambios no persisten en el servidor.

## Codelab 12

Pruebas implementadas

Modelo Task: comprueba la conversión de datos JSON mediante Task.fromJson, incluyendo valores predeterminados para campos ausentes.

ViewModel: verifica el estado vacío y el manejo de errores simulados.

Formulario: comprueba que un título vacío muestre un mensaje de validación.

Interfaz: verifica el comportamiento de la lista y la actualización del estado de una tarea.

Fake Repository

Se implementó FakeTaskRepository para simular operaciones con tareas almacenadas en memoria.

Esto permite realizar pruebas controladas sin utilizar Dio ni consultar JSONPlaceholder.

Resultados

Se ejecutó el comando:

flutter test

Resultado: 5 pruebas aprobadas, sin errores.

También se repitió la ejecución sin conexión a internet y las cinco pruebas finalizaron correctamente.

Conclusión

Las pruebas automatizadas permiten comprobar funcionalidades esenciales de TaskFlow de manera repetible, detectando posibles errores sin depender de servicios externos.

## Codelab 13
Funcionalidades implementadas

Se creó UserPreferences para leer y guardar el nombre del usuario de manera asíncrona mediante SharedPreferencesAsync.

Se implementó una pantalla de configuración con un campo de texto y un botón para guardar el nombre.

Se agregó la ruta /settings y un botón de acceso desde la lista de tareas.

Cuando no existe un nombre guardado, la aplicación utiliza el valor predeterminado Estudiante.

El nombre se conserva al cerrar completamente la aplicación y volver a abrirla.

Seguridad

El nombre se almacena como una preferencia local no sensible. Este mecanismo no representa una sesión autenticada y no se utiliza para almacenar contraseñas ni tokens de acceso.

Prueba de persistencia

Se comprobó el funcionamiento desde un dispositivo Android:

Se ingresó un nombre en la pantalla de configuración.

Se presionó el botón Guardar.

Se cerró completamente TaskFlow.

Se volvió a abrir la aplicación.

Se verificó que el nombre continuaba almacenado.

Evidencia: dos capturas de pantalla, una antes y otra después de reiniciar la aplicación.

Resultado

TaskFlow permite guardar y recuperar el nombre del usuario mediante almacenamiento local persistente, manteniendo disponibles las funcionalidades anteriores de gestión de tareas.

## Codelab 14
Funcionalidades implementadas

Búsqueda por título: permite encontrar tareas sin distinguir mayúsculas y minúsculas.

Filtro de estado: mediante el interruptor «Solo pendientes», muestra únicamente las tareas que no están completadas.

Filtros combinados: permite utilizar simultáneamente la búsqueda y el filtro de pendientes.

Limpiar filtros: restablece el texto de búsqueda y desactiva el filtro para mostrar todas las tareas cargadas.

Sin resultados: muestra el mensaje «No hay resultados para estos filtros» cuando ninguna tarea cumple las condiciones.

Accesibilidad: incorpora etiquetas descriptivas en los botones de iconos y permite utilizar la interfaz con un tamaño de texto mayor.

Implementación

Se agregaron query, onlyPending y visibleTasks al ViewModel. La lista visible se calcula a partir de las tareas originales, sin eliminarlas ni realizar nuevas consultas a la API al cambiar los filtros.

Se creó el widget TaskSearchControls, utilizando un TextEditingController para conservar el texto durante las reconstrucciones de la interfaz.

Verificaciones

Se ejecutaron satisfactoriamente los comandos:

dart format lib

flutter analyze — Sin errores.

flutter test — 5 pruebas aprobadas.

Evidencias

Capturas de pantalla de TaskFlow con los filtros activos y después de limpiarlos.

Resultado

TaskFlow permite buscar y filtrar tareas de forma dinámica, recuperar la lista completa y mantener las funcionalidades desarrolladas en los codelabs anteriores.

## Guía del proyecto TaskFlow

### Descripción

TaskFlow es una aplicación móvil desarrollada con Flutter y Dart para consultar y gestionar tareas académicas.

Está orientada a estudiantes que necesitan organizar actividades, revisar detalles, identificar pendientes y realizar operaciones básicas sobre tareas.

### Funcionalidades

- Consultar una lista de tareas desde una API REST.
- Visualizar los detalles de cada tarea.
- Crear, editar y eliminar tareas mediante operaciones HTTP simuladas.
- Marcar tareas como completadas o pendientes.
- Mostrar estados de carga, error y lista vacía.
- Buscar tareas por título y filtrar únicamente las pendientes.
- Limpiar los filtros para recuperar la lista original.
- Guardar localmente el nombre mostrado mediante `SharedPreferencesAsync`.
- Mostrar mensajes de error comprensibles y permitir reintentos.

### Requisitos

Para ejecutar TaskFlow se necesita:

- Flutter SDK compatible con el proyecto.
- Dart SDK compatible con la versión indicada en `pubspec.yaml`.
- Android SDK y un teléfono Android o emulador configurado.
- Conexión a internet para consultar JSONPlaceholder.

### Instalación y ejecución

1. Clonar el repositorio:

   `git clone https://github.com/Velez327/TaskFlow.git`

2. Ingresar al directorio:

   `cd TaskFlow`

3. Instalar las dependencias:

   `flutter pub get`

4. Comprobar los dispositivos disponibles:

   `flutter devices`

5. Ejecutar la aplicación:

   `flutter run`

### Arquitectura

TaskFlow utiliza una organización por capas:

**Presentación:** contiene las pantallas de lista, detalle, formulario y los controles de búsqueda. `TasksViewModel` administra el estado y notifica los cambios a la interfaz.

**Dominio:** contiene el modelo `Task`, que representa los datos de una tarea.

**Datos:** contiene el contrato `TaskRepository`, sus implementaciones local y remota y `TaskApiService`, que realiza las solicitudes HTTP mediante Dio.

**Componentes centrales:** incluyen el tema visual, el manejo de errores y las preferencias locales.

### Estructura principal

```text
lib/
├── main.dart
├── app/
│   └── taskflow_app.dart
├── core/
│   ├── app_theme.dart
│   ├── settings_screen.dart
│   ├── task_failure.dart
│   └── user_preferences.dart
└── features/
    └── tasks/
        ├── data/
        │   ├── local_task_repository.dart
        │   ├── remote_task_repository.dart
        │   ├── task_api_service.dart
        │   └── task_repository.dart
        ├── domain/
        │   └── task.dart
        └── presentation/
            ├── tasks_view_model.dart
            ├── task_detail_screen.dart
            ├── task_form_screen.dart
            ├── task_list_screen.dart
            └── task_search_controls.dart
```

### API y limitaciones

TaskFlow utiliza JSONPlaceholder como API REST de práctica.

URL base: `https://jsonplaceholder.typicode.com`

Recurso principal: `/todos`

Las consultas permiten obtener tareas de prueba. JSONPlaceholder simula las operaciones POST, PATCH y DELETE, pero **no guarda permanentemente los cambios**.

Las modificaciones se reflejan temporalmente en la aplicación y pueden perderse al actualizar los datos desde la API.

Los campos `description` y `priority` no están presentes en las tareas originales de JSONPlaceholder; TaskFlow utiliza valores predeterminados.

El nombre configurado por el usuario se guarda como una preferencia local. No constituye una sesión autenticada.

### Pruebas y calidad

Para verificar el proyecto, ejecutar desde la raíz:

```shell
dart format lib test
flutter analyze
flutter test
```

En la revisión del Codelab 15, `flutter analyze` finalizó sin problemas y las cinco pruebas automatizadas terminaron correctamente.

### Evidencias

El trabajo académico incluye capturas de la lista, detalle, formulario, manejo de errores, persistencia del nombre y búsqueda con filtros activos y desactivados.

### Historial de desarrollo

Los apartados anteriores del README documentan los avances realizados desde el Codelab 8 hasta el Codelab 14.