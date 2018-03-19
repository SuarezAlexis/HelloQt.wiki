### Ejemplos de Qt con OpenGL
En el repositorio se encuentra una solución de Visual Studio 2015 con dos proyectos, uno en cada carpeta. 
El primero es el HolaMundo de Qt. El segundo es un ejemplo sencillo con OpenGL: se muestra una sección triangular de un plano girando en el eje *y*. En la rama "Modificado" se modificó este ejemplo para convertirlo en un cubo.

### Cómo descargar y correr los ejemplos

1. Descargar Qt OpenSource: https://www.qt.io/download 

2. Instalar Qt. La instalación puede durar un par de horas, son aproximadamente 3GB por cada componente, primero los descarga y luego los instala. Se ocupan los siguientes componentes: 
   * MSVC es el compilador para VisualStudio (disponibles versiones de 32 y 64 bits), 
   * MinGW es el compilador para QtCreator (el IDE de Qt) y 
   * Sources son todos los códigos fuentes de Qt.
3. Instalar Visual Studio 2015 o 2017.
4. Instalar la extensión de Qt para VisualStudio. Hay que ir a Herramientas->Extensiones y Actualizaciones, y en la ventana que sale buscamos Qt Visual Studio Tools e instalamos la extensión.
5. Instalar la extensión de GitHub para VisualStudio. En la misma ventana ( Herramientas->Extensiones y Actualizaciones ) buscamos GitHub Extension For Visual Studio.
6. Iniciar sesión en GitHub con VisualStudio para descargar el repositorio: En VisualStudio ir a Ver->Explorador de Equipo (o Team Explorer). Ahí debe aparecer el login de GitHub si la extensión fue instalada correctamente.
7. Clonar el repositorio. En la ventana de TeamExplorer, donde dice LocalGitRepositories, le dan en Clone y ahí ponen la liga del repositorio https://github.com/SuarezAlexis/HelloQt

