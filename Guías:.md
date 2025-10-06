⚙️ Configuración del entorno

Clonar el repositorio
Abre una terminal (Git Bash o CMD) y ejecuta:
git clone https://github.com/CristobalGL/EvidenciaComputacionJAVA.git
Luego ingresa a la carpeta del proyecto:
cd EvidenciaComputacionJAVA
Abrir el proyecto en tu IDE

Puedes usar NetBeans, IntelliJ IDEA o VS Code con extensión Java.

Asegúrate de tener instalado JDK 17 (o la versión que uses).

Verificar dependencias

Si el proyecto usa librerías externas, agrégalas al classpath.

En NetBeans, puedes hacerlo desde Propiedades del Proyecto → Librerías → Agregar JAR/Carpeta.
▶️ Ejecución del programa desde el IDE

Compila el código (usa el botón “Build” o javac *.java desde la terminal).

Ejecuta la clase principal (por ejemplo: Main.java o CitasConsultorio.java).

El programa se iniciará mostrando las opciones de registro y gestión de citas.
🧩 Creación del archivo JAR ejecutable

Compilar todos los archivos .java
Desde la carpeta raíz del proyecto, ejecuta:
javac -d bin src/*.java
Esto genera los .class dentro de la carpeta bin.

Crear el archivo de manifiesto
Crea un archivo llamado manifest.txt con el siguiente contenido (reemplaza con tu clase principal):
Main-Class: CitasConsultorio
Generar el archivo JAR ejecutable
Ejecuta en la terminal:
jar cfm CitasConsultorio.jar manifest.txt -C bin .
Ejecutar el JAR
Finalmente, ejecuta el programa con:
java -jar CitasConsultorio.jar
💡 Recomendaciones

Guarda el archivo .jar dentro de una carpeta llamada /dist o /build para mantener tu proyecto organizado.

Si modificas el código, vuelve a ejecutar los pasos de compilación y empaquetado.

Puedes automatizar este proceso usando las herramientas de Build de tu IDE (NetBeans o IntelliJ pueden generar el JAR automáticamente).