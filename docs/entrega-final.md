# Presentación escrita de TaskFlow

## 1. Presentación del proyecto

TaskFlow es una aplicación móvil que desarrollé utilizando Flutter y Dart, como parte de las actividades prácticas realizadas durante el curso. Su propósito es facilitar la consulta y organización de tareas, permitiendo visualizar las actividades disponibles, revisar su información y reconocer cuáles están pendientes o completadas.

La aplicación está dirigida principalmente a estudiantes universitarios que necesitan llevar un mejor control de sus actividades académicas. Durante su desarrollo fui incorporando nuevas funcionalidades, desde la consulta de tareas hasta operaciones de creación, edición, eliminación, búsqueda y almacenamiento de preferencias.

El proyecto se encuentra disponible en GitHub, donde se puede revisar el código fuente, la documentación y el historial de los avances realizados durante las sesiones.

**Repositorio:** https://github.com/Velez327/TaskFlow

**Aplicación Android:** Se generó un archivo APK en modo release, denominado `app-release.apk`, con un tamaño aproximado de 51,6 MB. Este archivo se entrega por separado para su instalación.

**Historial del proyecto:** El repositorio incluirá al menos 16 commits publicados, correspondientes al desarrollo progresivo de la aplicación y su entrega final.

## 2. Resultados obtenidos

A continuación, presento algunas capturas de la aplicación funcionando en un dispositivo Android. Estas evidencias permiten observar las principales funcionalidades desarrolladas.

### Listado de tareas

![Listado de tareas](capturas/01-lista.jpeg)

En la pantalla principal se muestran las tareas obtenidas desde la API, incluyendo su título, prioridad y estado. También se incorporó una barra de búsqueda y un filtro que permite visualizar únicamente las tareas pendientes.

### Detalle de una tarea

![Detalle de una tarea](capturas/02-detalle.jpeg)

Al seleccionar una tarea es posible consultar su información, como el título, descripción, prioridad, estado y usuario. Desde esta misma pantalla se puede cambiar su estado, editarla o eliminarla.

### Creación de tareas

![Formulario de creación](capturas/03-formulario.jpeg)

Se implementó un formulario para registrar nuevas tareas, donde el usuario puede ingresar un título, una descripción y seleccionar la prioridad. El formulario también realiza validaciones para evitar que se guarden datos incorrectos.

### Manejo de errores

![Manejo de errores](capturas/04-error.jpeg)

Durante las pruebas desactivé la conexión a internet para comprobar cómo respondía la aplicación. TaskFlow mostró un mensaje indicando el problema de conexión y ofreció la opción de reintentar. Al restablecer internet, fue posible recuperar nuevamente las tareas.

## 3. Funcionamiento de TaskFlow

Para desarrollar la aplicación utilicé una arquitectura organizada por capas, con el objetivo de separar la interfaz de usuario, la lógica de funcionamiento y el acceso a los datos.

El flujo principal es:

**View → ViewModel → Repository → TaskApiService → API**

Las pantallas se encargan de mostrar la información y recibir las acciones del usuario. El ViewModel administra los estados de la aplicación, mientras que los repositorios y el servicio de API permiten realizar las consultas y operaciones necesarias.

Para trabajar con datos remotos utilicé **JSONPlaceholder**, una API de práctica disponible en https://jsonplaceholder.typicode.com. La aplicación consulta principalmente el recurso `/todos?userId=1` mediante el método GET.

También se implementaron operaciones POST, PATCH y DELETE para simular la creación, actualización y eliminación de tareas.

Una de las limitaciones que identifiqué es que JSONPlaceholder no guarda permanentemente estas modificaciones. Aunque la aplicación muestra los cambios realizados, al volver a consultar la API pueden recuperarse los datos originales.

Además, incorporé otras funcionalidades, como la posibilidad de guardar localmente el nombre del usuario, buscar tareas por título, filtrar las pendientes y mostrar mensajes comprensibles cuando ocurre un error.

## 4. Pruebas y verificación final

Antes de generar la versión final, realicé distintas comprobaciones para verificar que TaskFlow funcionara correctamente.

Primero ejecuté los comandos de formato y análisis del proyecto. Posteriormente, utilicé las pruebas automatizadas para comprobar algunas de las funcionalidades implementadas.

Los resultados fueron los siguientes:

- `dart format lib test`: 21 archivos revisados, sin cambios necesarios.
- `flutter analyze`: no se encontraron problemas.
- `flutter test`: las cinco pruebas automatizadas finalizaron correctamente.

Después generé el APK mediante `flutter build apk --release` y lo instalé en un dispositivo con Android 15.

Durante las pruebas pude comprobar la carga de tareas, la navegación al detalle, la creación de una nueva tarea y el manejo de errores de conexión. También verifiqué que, después de recuperar internet, la aplicación pudiera volver a mostrar las tareas.

