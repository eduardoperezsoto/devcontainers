# 🐳 Dev Containers

Un **Dev Container** (Contenedor de Desarrollo) es una integración entre Visual Studio Code y Docker que te permite utilizar un contenedor como tu entorno de desarrollo completo.

En lugar de instalar herramientas directamente en tu ordenador (Node, Python, bases de datos, librerías globales), todo vive aislado dentro de un contenedor Docker definido por código, **ejecutándose a través de la terminal integrada de VS Code como si fuese tu entorno local**.

### 1. Requisitos Previos
Antes de empezar, asegúrate de tener instalado:

* **Docker Desktop** (arrancado y funcionando).
* **VS Code**.
* **Extensión:** [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (de Microsoft).

### 2. Cómo añadir el Dev Container
Tienes dos formas de hacerlo:

#### Opción A: Automática (Asistente de VS Code)
Deja que VS Code genere la configuración por ti:
1.  Abre tu proyecto en VS Code.
2.  Pulsa `F1` (o `Ctrl`+`Shift`+`P`) para abrir la **Paleta de Comandos**.
3.  Escribe y selecciona: **`Dev Containers: Add Dev Container Configuration Files...`**
4.  **Sigue el asistente:**
    * Elige tu entorno (ej. *Node.js, Python 3, Go, Java*).
    * Elige la versión (ej. *3.10*).
    * (Opcional) Selecciona características extra (ej. *Git, AWS CLI*).
5.  Al finalizar, verás una nueva carpeta `.devcontainer` en tu proyecto.

#### Opción B: Manualmente
Si prefieres tener control total desde el principio:
1.  Crea una carpeta llamada `.devcontainer` en la raíz de tu proyecto.
2.  Dentro de la carpeta `.devcontainer`, crea el archivo `devcontainer.json`.  Existen dos formas de hacerlo:

    **2.1. Usar una template (Recomendado)**  
    Explora la carpeta **[`templates/`](templates/)** de este repositorio y copia la plantilla que mejor se adapte a tu proyecto.  
    *Ajusta la plantilla si es necesario.*

    **2.2. Crear el archivo desde cero**  
    Para ver los detalles de sintaxis y opciones disponibles, consulta la guía oficial:  
    🔗 **[Cómo crear un devcontainer.json (Documentación Oficial)](https://code.visualstudio.com/docs/devcontainers/create-dev-container#_create-a-devcontainerjson-file)**

    Adicionalmente, aquí tienes enlaces relevantes:
    - 📦 **[Imágenes base oficiales](https://github.com/devcontainers/images)**
    - 🧩 **[Features oficiales](https://containers.dev/features)**

3. Asegúrate de que el archivo `devcontainer.json` se encuentra dentro de la carpeta `.devcontainer`.
4. ¡Listo!
> **Nota:** Podrás crear tantos entornos como quieras organizando los archivos `devcontainer.json` por carpetas dentro de la carpeta padre `.devcontainer` (ej: `.devcontainer/backend/devcontainer.json` y `.devcontainer/frontend/devcontainer.json`).

**Importante**: Independientemente de la opción que elijas, recuerda hacer commit de la carpeta `.devcontainer` al repositorio.

### 3. Comandos Principales
Todo se maneja desde la Paleta de Comandos (`F1` o `Ctrl+Shift+P`) o haciendo clic en el **botón** en la esquina inferior izquierda de la ventana (`><`).

| Comando | Para qué sirve |
| :--- | :--- |
| **`Dev Containers: Reopen in Container`** | **El más importante.** Cierra tu VS Code local y lo abre *dentro* del contenedor Docker. |
| **`Dev Containers: Reopen Folder Locally`** | Te saca del contenedor y vuelve a abrir el proyecto usando tu máquina local (Windows/Mac/Linux). |
| **`Dev Containers: Rebuild Container`** | Úsalo si modificas el archivo `devcontainer.json`. Borra el contenedor actual y crea uno nuevo con los cambios. |

### 4. Flujo de trabajo típico
1.  Abres tu proyecto en VS Code.
2.  Verás una notificación: *"Folder contains a Dev Container configuration file. Reopen folder to develop in a container?"*.
3.  Dale a **"Reopen in Container"**. 
    * **¿No aparece el aviso?** Si la notificación no sale o la cerraste sin querer, abre la paleta de comandos (`F1` o `Ctrl+Shift+P`) y ejecuta manualmente el comando **`Dev Containers: Reopen in Container`**.
    * *Nota:* En caso de tener **más de un entorno** configurado , se abrirá un desplegable para que selecciones el que quieres abrir.
4.  Esperas a que cargue (la primera vez puede tardar un poco al descargar la imagen).
5.  ¡Listo! La terminal de VS Code ahora es tu contenedor y tienes todas las herramientas instaladas.

> **Nota:** Por defecto, cuando trabajas con Dev Containers, tu proyecto local se monta automáticamente dentro del contenedor en la ruta:  
> `/workspaces/<nombre-del-proyecto>`
>
> Esta es la carpeta que VS Code abre **dentro del contenedor** y desde la que se ejecutan los comandos en la terminal. Todo lo que modifiques dentro de esta carpeta se guarda en tu ordenador; los archivos creados fuera de ella se perderán si el contenedor se elimina.
