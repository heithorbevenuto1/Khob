# KHOB

## Acerca de
Herramienta de escritorio para la simplificación de mapas de Karnaugh y la conversión entre bases numéricas.

Su nombre proviene de **K**arnaugh - **H**exadecimal - **O**ctal - **B**inario

## Organización

### View
Aquí se encuentran los archivos que configuran las interfaces gráficas.

### Controlador

Posee un único archivo main que controla la inicialización del programa, siendo responsable de la generación del ejecutable y de la ejecución general del programa en un editor de código.

### Modelo

Carpeta donde se ubican los archivos de backend, donde se configuran las funciones que se ejecutan en el frontend.

### img-y-visuales

Guarda los sprites y archivos en markdown, archivos no relacionados con código de programación, sino con estética visual y textos largos.

## Acerca del proyecto
  - La aplicación tiene como objetivo auxiliar en el desarrollo de circuitos digitales, evitando errores

## Funcionalidades
  - Posee identificación del Karnaugh deseado y lo organiza de forma correcta según la salida
  - Ordena la tabla de verdad según la salida
  - Ofrece calculadora para conversión de bases

## Características técnicas

|Categoría|Tecnología|
|-|-|
|Lenguaje Back|Python 3.13|
|Lenguaje front|Python con CustomTkInter|
|Patrón de organización|MVC|
|Entorno de desarrollo<br>IDE|VScode<br>git bash|
|Control de versiones|Git<br>Github|

## Requisitos

El programa utiliza bibliotecas no nativas de Python, por lo que es necesaria su instalación para la ejecución del programa.

|Biblioteca|Instalación|
|:-:|:-:|
|Customtkinter|pip install customtkinter|
|PILL|pip install pillow|

# Clonar

`gh repo clone heithorbevenuto1/Khob`

`git clone https://github.com/heithorbevenuto1/Khob.git`

## Licencia
AGPL-3.0

Este proyecto está licenciado bajo la **GNU Affero General Public License v3.0 (AGPL-3.0)**.

La AGPL-3.0 es una licencia de código abierto con *copyleft* fuerte. Esto significa que usted es libre de usar, modificar y distribuir este software, siempre que **cualquier versión modificada también se distribuya bajo los mismos términos**.

**⚠️ Importante sobre el uso en red (SaaS):**
A diferencia de otras licencias (como la GPL o la MIT), la AGPL exige que, **si usted modifica este software y lo pone a disposición para la interacción de usuarios a través de una red (por ejemplo, como un servicio web o una API)**, debe poner el código fuente de su versión modificada a disposición de esos usuarios.

Para leer el texto legal completo y oficial, consulte el archivo [LICENSE](LICENSE) en este repositorio.
