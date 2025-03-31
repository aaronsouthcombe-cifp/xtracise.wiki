![gym](https://github.com/user-attachments/assets/1fe69a87-79e6-4d15-a637-c34d9508c71c)


# Manual de Usuario

## Introducción
Bienvenido al manual de usuario de **XTracise**. Esta aplicación está desarrollada en **Java 21** y está diseñada para que los entrenadores personales (usuarios de la aplicación) puedan gestionar los workouts (compuestos de ejercicios) de sus clientes.

## Requisitos del Sistema
Para ejecutar esta aplicación, asegúrate de cumplir con los siguientes requisitos (los requisitos de memoria RAM y espacio en Disco son recomendaciones, la aplicación podría configurarse incluso con menos capacidad que la indicada, pero no se recomienda para una ejecución óptima de la aplicación:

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
3. Abrir y ejecutar el proyecto clonado desde un IDE.


Nota: la aplicación necesita de las siguientes dependencias, pero en condiciones normales no será necesario hacer nada al respecto al tratarse de un proyecto Maven y tener las dependencias correctamente configuradas en el fichero de configuración (pom.xml)
* miglayout-swing version 11.4.2
* flatlaf version 3.2.1
* bcrypt version 0.10.2
* mssql-jdbc version 12.4.2.jre11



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



1. Ir a **Configuración**.
2. Ajustar las preferencias según tu necesidad.
3. Guardar los cambios.

## Solución de Problemas

### Error: "Problemas al ejecutar la aplicación"
Si la aplicación no se ejecuta después de importar el proyecto, verifica lo siguiente:

Revisa la configuración de Run Configuration en tu IDE.

Asegúrate de que el archivo principal (**main**) esté correctamente configurado.

Ejecuta el proyecto desde el menú **Run > Run Project**.

### Otros errores
Para cualquier otro problema, revisa la documentación o [Ir al apartado de Contacto](#contacto)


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
