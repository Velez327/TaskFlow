# Presentación escrita de TaskFlow

## 1. Presentación del proyecto

TaskFlow es una aplicación móvil desarrollada con Flutter y Dart como parte de las actividades prácticas realizadas durante el curso. Su propósito es facilitar la organización y gestión de tareas, permitiendo consultar actividades, identificar cuáles están pendientes o completadas y realizar operaciones como crear, editar y eliminar.

La aplicación está pensada para cualquier persona que necesite llevar un control de sus actividades, ya sean personales, académicas o laborales. Durante su desarrollo se fueron incorporando diferentes funcionalidades, desde la consulta de tareas mediante una API hasta la implementación de formularios, búsqueda, filtros y almacenamiento de preferencias.

El proyecto se encuentra publicado en GitHub, donde se puede revisar su código fuente, la documentación y los avances realizados durante las sesiones.

**Repositorio:** https://github.com/Velez327/TaskFlow

**Aplicación Android:** Se generó el archivo `app-release.apk` en modo release, con un tamaño aproximado de 51,6 MB. Este archivo se entrega por separado para su instalación.

**Historial del proyecto:** El repositorio cuenta con 16 commits publicados en GitHub, correspondientes a los avances realizados durante el curso y la preparación de la entrega final.

## 2. Resultados obtenidos

A continuación, se presentan cuatro capturas de TaskFlow funcionando en un dispositivo Android. Estas permiten observar algunas de las principales funcionalidades implementadas.

### Listado de tareas

![Listado de tareas](capturas/01-lista.jpeg)

En la pantalla principal se muestran las tareas obtenidas desde la API, incluyendo su título, prioridad y estado. También se incorporaron herramientas de búsqueda y filtrado, que permiten encontrar tareas por su título o visualizar únicamente aquellas que están pendientes.

### Detalle de una tarea

![Detalle de una tarea](capturas/02-detalle.jpeg)

Al seleccionar una tarea del listado, se puede consultar información más detallada, como su título, descripción, prioridad, estado y usuario. Desde esta pantalla también es posible cambiar su estado, editar el título o eliminar la tarea.

### Creación de tareas

![Formulario de creación](capturas/03-formulario.jpeg)

Se implementó un formulario que permite ingresar el título, la descripción y la prioridad de una nueva tarea. Además, se incorporaron validaciones para evitar que se guarden títulos vacíos o demasiado cortos.

Durante las pruebas de la versión final se comprobó que, al realizar correctamente la operación de creación, la aplicación muestra un mensaje de confirmación y agrega la tarea al listado.

### Manejo de errores

![Manejo de errores](capturas/04-error.jpeg)

Durante las pruebas se desactivó temporalmente la conexión a internet para comprobar cómo respondía la aplicación. TaskFlow mostró un mensaje indicando el problema de conexión y ofreció la opción de reintentar la consulta.

Después de restablecer la conexión y pulsar el botón «Reintentar», las tareas volvieron a cargarse correctamente, sin necesidad de cerrar la aplicación.

## 3. Funcionamiento de TaskFlow

Para desarrollar TaskFlow se utilizó una arquitectura organizada por capas, con el objetivo de separar la interfaz, la lógica de funcionamiento y el acceso a los datos.

El flujo principal de la aplicación es:

**View → ViewModel → Repository → TaskApiService → API**

Las pantallas se encargan de mostrar la información y recibir las acciones del usuario. El ViewModel administra los estados y los cambios de la aplicación, mientras que los repositorios y el servicio de API permiten realizar las consultas y operaciones correspondientes.

Para trabajar con datos remotos se utilizó **JSONPlaceholder**, una API pública de práctica disponible en https://jsonplaceholder.typicode.com.

La aplicación consulta principalmente el recurso `/todos?userId=1` mediante el método GET. Además, se implementaron operaciones POST, PATCH y DELETE para simular la creación, actualización y eliminación de tareas.

Una de las limitaciones de JSONPlaceholder es que no almacena permanentemente los cambios realizados. Aunque TaskFlow muestra las modificaciones en su interfaz, al consultar nuevamente la API pueden recuperarse los datos originales.

También se debe considerar que las tareas recibidas desde el servicio no incluyen algunos campos utilizados por la aplicación, como descripción y prioridad, por lo que se asignan valores predeterminados.

Además de las operaciones principales, se incorporaron otras funcionalidades, como la búsqueda por título, el filtro de tareas pendientes, los mensajes de error y el almacenamiento local del nombre del usuario mediante `SharedPreferencesAsync`.

Esta última funcionalidad permite conservar el nombre configurado incluso después de cerrar y volver a abrir la aplicación, sin utilizar un sistema de autenticación.

## 4. Pruebas y verificación final

Antes de realizar la entrega se ejecutaron diferentes comprobaciones para verificar el funcionamiento de TaskFlow y revisar la calidad del código.

Primero se utilizaron las herramientas de formato y análisis de Flutter. Posteriormente, se ejecutaron las pruebas automatizadas desarrolladas durante el curso.

Los resultados obtenidos fueron:

- **`dart format lib test`:** 21 archivos revisados, sin cambios necesarios.
- **`flutter analyze`:** no se encontraron problemas.
- **`flutter test`:** las cinco pruebas automatizadas finalizaron correctamente.

Estas pruebas permitieron comprobar aspectos del modelo de datos, el comportamiento del ViewModel y algunos elementos de la interfaz, utilizando datos simulados para no depender de una conexión real con la API.

Después de completar las verificaciones, se generó el archivo APK mediante el comando `flutter build apk --release`.

El APK fue instalado en un dispositivo físico con Android 15, donde se comprobó que la aplicación iniciara correctamente, cargara las tareas desde la API y permitiera consultar sus detalles.

También se realizó una prueba de creación de tareas y se verificó el manejo de errores de conexión. Al restablecer internet y utilizar la opción «Reintentar», la aplicación recuperó el listado correctamente.

Finalmente, se publicó la presentación escrita junto con las cuatro capturas seleccionadas en el repositorio de GitHub, que cuenta con los 16 commits requeridos para la entrega final del curso.