# 🐍 Python Packager GUI (Compiler)

Una interfaz gráfica de usuario (GUI) avanzada para empaquetar aplicaciones Python, construida con PyQt6. Esta herramienta actúa como un frontend para **`PyInstaller`** y **`pygbag`**, facilitando la creación de ejecutables para Windows, Linux y paquetes para la web (HTML5).


*(Reemplaza la URL de arriba con una captura de pantalla de tu aplicación para que se vea genial)*

---

## ✨ Características Principales

- **Interfaz Intuitiva:** Configura y compila tus proyectos sin necesidad de memorizar comandos complejos.
- **Soporte Multiplataforma:**
  - Genera ejecutables para **Windows** (`.exe`).
  - Genera binarios para **Linux**.
  - Crea paquetes **Web/HTML5** usando `pygbag`.
- **Gestión Automática de Entorno:**
  - Al primer uso, crea automáticamente un entorno virtual (`venv`) llamado `Compiler`.
  - Instala y gestiona `pyinstaller` y `pygbag` dentro de este entorno para evitar conflictos y asegurar que todo funcione correctamente.
- **Opciones Completas de PyInstaller:**
  - Modo de un solo archivo (`--onefile`) o un directorio (`--onedir`).
  - Ocultar o mostrar la ventana de la consola (`--noconsole`).
  - Añadir un ícono personalizado al ejecutable.
  - Incluir archivos y carpetas adicionales (`--add-data`).
  - Especificar importaciones ocultas, metadatos de versión, autor y más.
- **Log en Tiempo Real:** Visualiza el proceso de compilación en una ventana de log detallada para depurar y ver el progreso.
- **Tema Oscuro:** Interfaz moderna y agradable a la vista, diseñada para ser cómoda durante largas horas de trabajo.

---

## 🚀 Cómo Empezar

### Requisitos

Para ejecutar el programa, solo necesitas un sistema operativo compatible:
- **Windows 7, 8, 10, 11**

### Uso

1.  Descarga la última versión del programa (el archivo `.exe` o `.zip`) desde la sección de "Releases" de este repositorio.
2.  Si lo descargaste como un `.zip`, descomprímelo en una carpeta.
3.  Haz doble clic en el archivo `Compiler.exe` (o como se llame el ejecutable) para iniciar la aplicación.

#### Primera Ejecución

La primera vez que ejecutes el programa, este realizará una configuración automática:
- Creará una carpeta llamada `Compiler` en el mismo directorio donde se encuentra el `.exe`.
- Dentro de esa carpeta, instalará un entorno virtual aislado con las herramientas de compilación (`pyinstaller` y `pygbag`).

Este proceso solo ocurre una vez y puede tardar un par de minutos. En los usos posteriores, la aplicación se abrirá instantáneamente.

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.
*(Puedes crear un archivo LICENSE si lo deseas, o eliminar esta sección).*
