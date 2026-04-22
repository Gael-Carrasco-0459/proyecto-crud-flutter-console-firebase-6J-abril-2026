Trabajar con **Flutter** y **Firebase** requiere un puente de comunicación que se gestiona principalmente a través de herramientas de línea de comandos (CLI). Para que todo funcione, el "motor" que permite instalar estas herramientas es **Node.js** junto con su gestor de paquetes **npm**.

Aquí tienes la guía paso a paso para configurar tu entorno desde cero.

---

## 1. Verificar si Node.js y npm están instalados

Antes de instalar nada, comprueba si ya los tienes en tu sistema abriendo una terminal (PowerShell en Windows, Terminal en macOS/Linux):

* **Comando para Node.js:** `node -v`
* **Comando para npm:** `npm -v`

> Si obtienes un número de versión (ej. `v20.x.x` o `10.x.x`), **ya está instalado**. Si recibes un error como "comando no encontrado", procede al siguiente paso.

---

## 2. Instalación de Node.js y npm (Paso a paso)

Si no los tienes, la forma más sencilla es descargar el instalador oficial:

1.  **Descarga:** Ve a [nodejs.org](https://nodejs.org/) y descarga la versión **LTS** (es la más estable y recomendada).
2.  **Ejecución:** Abre el instalador descargado.
3.  **Configuración:** Haz clic en "Next" en todas las opciones. **Importante:** Asegúrate de que la casilla que dice *"Automatically install the necessary tools"* esté marcada (esto configurará las variables de entorno para que sea **global**).
4.  **Reinicio:** Una vez finalizado, **reinicia tu terminal** o tu computadora para que los cambios surtan efecto.

---

## 3. Instalar Firebase CLI de manera Global

Una vez que `npm` funciona, instalaremos las herramientas de Firebase. El parámetro `-g` indica que la instalación es **global**, por lo que podrás usar el comando `firebase` en cualquier carpeta de tu equipo.

Ejecuta este comando en tu terminal:
```bash
npm install -g firebase-tools
```

* **Para verificar la instalación:** `firebase --version`

---

## 4. Comandos esenciales de Firebase CLI

### Acceder a Firebase con tu cuenta de Google
Para vincular tu terminal con tu consola de Firebase, usa:
```bash
firebase login
```
* Esto abrirá una ventana en tu navegador.
* Selecciona tu cuenta de Google y otorga los permisos.
* Al terminar, la terminal dirá: *"Success! Logged in as [tu-email]"*.

### Implementar Firebase en un proyecto (Inicialización)
Para conectar tu proyecto local con un proyecto en la nube, debes estar dentro del **directorio raíz de tu proyecto de Flutter**.

1.  **Navega a tu carpeta:** `cd ruta/de/tu/proyecto_flutter`
2.  **Inicializa el proyecto:**
    ```bash
    firebase init
    ```
3.  **Configuración:** Se abrirá un menú interactivo:
    * Usa las flechas y la barra espaciadora para seleccionar qué servicios quieres (ej. Firestore, Hosting, Storage).
    * Selecciona **"Use an existing project"** si ya lo creaste en la consola web, o **"Create a new project"** para hacerlo desde la CLI.
    * Sigue las instrucciones para configurar los archivos `.json` o reglas de seguridad.

---

## 5. El toque final para Flutter: FlutterFire CLI

Aunque ya tengas Firebase CLI, Flutter usa una herramienta específica llamada **FlutterFire CLI** para automatizar la configuración de archivos como `firebase_options.dart`.

1.  **Instala la herramienta de Flutter:**
    ```bash
    dart pub global activate flutterfire_cli
    ```
2.  **Configura tu app de Flutter:**
    ```bash
    flutterfire configure
    ```
    *Este comando detectará tus apps de Android, iOS y Web y generará automáticamente los archivos de configuración necesarios en tu código.*

---

### Resumen de comandos rápidos
| Objetivo | Comando |
| :--- | :--- |
| Instalar Firebase CLI | `npm install -g firebase-tools` |
| Iniciar sesión | `firebase login` |
| Vincular proyecto | `firebase init` |
| Configurar en Flutter | `flutterfire configure` |

¿Ya tienes creado el proyecto en la [Firebase Console](https://console.firebase.google.com/) o prefieres que te explique cómo crearlo desde la terminal?
