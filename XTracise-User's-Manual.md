![gym](https://github.com/user-attachments/assets/1fe69a87-79e6-4d15-a637-c34d9508c71c)


# Manual de Usuario

## Introducción
Bienvenido al manual de usuario de **XTracise**. Esta aplicación está desarrollada en **Java 21** y está diseñada para que los entrenadores personales (usuarios de la aplicación) puedan gestionar los workouts (compuestos de ejercicios) de sus clientes.

## Requisitos del Sistema
Para ejecutar esta aplicación, asegúrate de cumplir con los siguientes requisitos (los requisitos de memoria RAM y espacio en Disco son recomendaciones, la aplicación podría configurarse incluso con menos capacidad que la indicada, pero no se recomienda para una ejecución óptima de la aplicación):

- **Java 21** o superior instalado.
- Sistema operativo: Windows, macOS o Linux.
- IDE para JAVA: Eclipse, Netbeans, IntelliJ, etc. 
- Memoria RAM: Mínimo 4GB.
- Espacio en disco: Al menos 500MB libres.


## Instalación

1. Abre una terminal, línea de comandos o Git Bash (recomendado para usuarios de Windows).
2. Navega hasta la carpeta donde deseas clonar el proyecto, utilizando el comando:
   ```bash
   cd ruta/a/la/carpeta
3. Ejecuta el siguiente comando para clonar el repositorio:  
   ```bash
   git clone https://github.com/aaronsouthcombe-cifp/xtracise.git

Nota: la aplicación necesita de las siguientes dependencias, pero en condiciones normales no será necesario hacer nada al respecto al tratarse de un proyecto Maven y tener las dependencias correctamente configuradas en el fichero de configuración (pom.xml)
* miglayout-swing version 11.4.2
* flatlaf version 3.2.1
* bcrypt version 0.10.2
* mssql-jdbc version 12.4.2.jre11

## Ejecución
Abrir y ejecutar el proyecto clonado desde un IDE de Java.

## Uso de la Aplicación

### Inicio
Al abrir la aplicación, verás la pantalla principal con el botón de Login:
![image](https://github.com/user-attachments/assets/c1339972-5efe-4492-b673-e08d5fc0bb54)

### Login con datos del usuario
Al hacer click en el botón "login" de la pantalla inicial, se nos abre la pantalla modal que vemos en pantalla , introducimos usuario y contraseña y pulsamos en Login.
![image](https://github.com/user-attachments/assets/698c07c8-5f0b-42cf-ba68-d2e71d50928c)

### Login incorrecto
![image](https://github.com/user-attachments/assets/9875e9c5-8a85-46f9-83c8-c994b93c87de)


### Login correcto
Al haber introducido una combinación de usuario y contraseña correctos, recibimos un mensaje de bienvenida y , de inmediato, pasamos a la siguiente pantalla, que es cuando pasamos a tener ya a disposición las funcionalidades esenciales de la aplicación:
1. selección de cliente/usuario
2. vista de workouts (y los ejercicios de cada uno) del usuario seleccionado
3. posibilidad de añadir, editar o eliminar un workout  (y los ejercicios de este)
4. Log out para salir de la aplicación  (o para entrar posteriormentecon otro usuario)
![image](https://github.com/user-attachments/assets/c85d6a47-c706-4f3a-8358-88ffb807f368)

### Selección de usuario y de workout y vista de ejercicios.
Al seleccionar un usuario  (lista Clients) , nos aparecen todos los workouts del cliente seleccionado (tabla Workouts que se encuentra a la derecha de los clientes).
Si hacemos click para seleccionar  uno de los workouts, pasaremos a ver en la tabla Exercises, cuales son los ejercicios que componen ese workout.
![image](https://github.com/user-attachments/assets/8c6192bb-4eca-4e21-9607-ca7bc2f66652)

### Crear(Añadir) un workout y ejercicios asociados
Entramos en este diálogo al pulsar en "Create"
![image](https://github.com/user-attachments/assets/0f8a5f03-37dd-4507-a87e-fe46434a8369)

Tenemos la posibilidad de definir una fecha para el workout  (fecha por defecto la fecha actual) y seleccionar los ejercicios que contendrán ese workout.
Para seleccionar más de un ejercicio, hay que mantener presionada la tecla <Ctrl> antes de cada click sobre un workout a seleccionar  
![image](https://github.com/user-attachments/assets/98b4f1a8-ef1c-4388-9439-feeb99ba598d)

Nota: Si en la creación del workout no conocemos aun todos los ejercicios, no habría inconveniente  pues se introduce únicamente la fecha y un único ejercicio, tendremos posteriormente la opción de añadir más ejercicios. Un ejercicio sí que hay que introducirlo como mínimo al introducir el workout,la aplicación así lo requiere.  Si no introducimos ese mínimo, recibimos este aviso:
![image](https://github.com/user-attachments/assets/f5f0e189-a55d-4e62-be56-f619cfc66b90)


### Editar(Modificar) un workout y ejercicios asociados
La pantalla de edición del workout es prácticamente idéntica a la de Crear. Tenga en cuenta lo que se explica sobre la pantalla. 

Se ha detectado un bug: al editar un workout no vemos los datos que contenía el workout hasta el momento.
![image](https://github.com/user-attachments/assets/1c45fc67-054c-4802-bc6e-132d02b963c4)
[Video sobre el mencionado bug](https://github.com/user-attachments/assets/c0c773d7-ef07-471c-9062-2d1053f8bf76) <br>
[Issue solicitado al desarrolador sobre dicho  bug, a la espera de resolución](https://github.com/aaronsouthcombe-cifp/xtracise/issues/5)


Tener en cuenta también el siguiente bug detectado en la página de edición: si cerramos la página de edición , no recibimos ningún aviso pero se elimina de la base de datos el workout en edición.
![image](https://github.com/user-attachments/assets/23a607c5-a8a8-4fb0-a58f-3ba2c7645b99)

Se puede ver el proceso completo del error causado por el bug comentado en el siguiente video:
[video accidental delete of workout when editing](https://github.com/user-attachments/assets/2039b9f2-ba7c-48d5-bd16-cc52dfc5042b)

Y aquí el issue publicado sobre el citado bug a la espera de resolución:
[Issue bug accidental delete](https://github.com/aaronsouthcombe-cifp/xtracise/issues/3)

### Eliminar un workout y sus ejercicios asociados
Al pulsar en "Delete" recibirá un mensaje de confirmación. En caso de pulsar "No" queda sin efecto el proceso de eliminación.
En caso de confirmar ("Si") Se borra en el mismo proceso tanto el workout como sus ejercicios asociados.
![image](https://github.com/user-attachments/assets/147a9c48-972c-474d-8909-64cfc3209543)

### Logout
El "Logout" sería para salir de la aplicación definitivamente o para acceder posteriormente con otro usuario.
![image](https://github.com/user-attachments/assets/13fbbfca-ae47-4ee1-85b2-29b271818f01)

![image](https://github.com/user-attachments/assets/e1a90af0-a268-4a4e-8bac-cc7f4147b49b)



## Solución de Problemas

### Error: "Problemas al ejecutar la aplicación"
Si la aplicación no se ejecuta después de importar el proyecto, verifica lo siguiente:

Revisa la configuración de Run Configuration en tu IDE.

Asegúrate de que el archivo principal (**main**) esté correctamente configurado.

Ejecuta el proyecto desde el menú **Run > Run Project**.

### Otros errores
Para cualquier otro problema, revisa la documentación o [Ir al apartado de Contacto](#contacto)


## Bugs detectados pendientes de resolución
En el apartado de Edición de Workout , en la sección de 'Uso de la aplicación" se han descrito dos bugs:
1. Al entrar en la pantalla de edición del workout no aparecen los datos actuales del workout
2. Al cerrar la pantalla de edición del workout , sin guardar, (haciendo click en el "aspa" para cerrar la pantalla), se elimina el workout sin dar ningún tipo de aviso.

Más detalle, accediendo al apartado mencionado  [Ir a 'Editar un workout'](#editarmodificar-un-workout-y-ejercicios-asociados)

Los bugs se resolverán en la próxima versión que se publique de la aplicación.

## Quieres Contribuir?
Entonces te recomendamos seguir los siguientes pasos: 
###      1. Haz un Fork del Repositorio
1. Ve al repositorio en GitHub.
2. Haz clic en el botón **Fork** (ubicado en la parte superior derecha de la página).
3. Esto creará una copia del repositorio en tu cuenta de GitHub.

###      2. Clona tu Fork Localmente
1. Abre tu terminal o línea de comandos.
2. Clona tu fork en tu máquina local con el siguiente comando:  
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git

## Contacto

Si tienes preguntas, encuentras problemas o deseas colaborar con el desarrollo de esta aplicación, no dudes en ponerte en contacto con nosotros:

- **Repositorio de GitHub**: Visita nuestro repositorio para más información, reportar problemas o explorar la documentación: [[Repositorio de XTracise]](https://github.com/aaronsouthcombe-cifp/xtracise.git)
- **Issues en GitHub**: Si has encontrado un error o tienes alguna sugerencia, abre un [Issue aquí](https://github.com/aaronsouthcombe-cifp/xtracise/issues).

También estamos disponibles para cualquier feedback o comentarios que tengas sobre el proyecto. ¡Tu participación es muy importante para nosotros!
