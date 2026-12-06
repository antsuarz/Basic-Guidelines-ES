# Python-Guidelines-ES
En esta guía vamos a crear un proyecto de Python desde cero y a preparar un entorno virtual para instalar sus dependencias sin afectar al resto del ordenador.

> [!IMPORTANT]
> Acordaros de hacer PULL cada vez que vayáis a editar vuestro código.

>[!NOTE]
>En está guía vais a encontrar:
>
>[Comprobar que Python está instalado🐍](#1-comprobar-que-python-está-instalado-)
>
>[Crear el proyecto y el entorno virtual 🆕](#2-crear-el-proyecto-y-el-entorno-virtual-)
>
>[Activar el entorno vitual 🔋](#3-activar-el-entorno-virtual-)
>
>[Instala las dependencias del proyecto 🗒️](#4-instalar-dependencias-️)
>
>[Guarda tu proyecto en Github 👷🏻](#5-no-subir-dependencias-a-github-)
>
>[Desactiva el entorno ❌](#6-desactivar-el-entorno-virtual-)



### 1. Comprobar que Python está instalado 🐍

Importantísimo que verifiquemos la instalación de Python antes de empezar.
Abre una terminal e introduce:

```bash
py --version
```

En Windows también puedes probar `python --version`. En macOS o Linux, normalmente se utiliza:

```bash
python --version
```

Si ninguno de esos comandos muestra una versión, instala Python desde [python.org](https://www.python.org/downloads/) y vuelve a abrir la terminal. 

> [!IMPORTANT]
>En Windows, durante la instalación, marca la opción para añadir Python al `PATH` si aparece.

### 2. Crear el proyecto y el entorno virtual 🆕

Elige dónde guardar el proyecto y crea una carpeta. En los siguientes ejemplos se llamará `mi_proyecto_py`:

```text
mkdir mi_proyecto_py
cd mi_proyecto_py
```

> [!NOTE]
>También puedes abrir una terminal directamente en la carpeta que quieras usar. En Windows puedes escribir `cmd` en el explorador de archivos

Desde dentro de la carpeta del proyecto, vamos a crear un entorno virtual al que llamaremos `.venv` (es el nombre por defecto que se les suele dar):

```powershell
py -m venv .venv
```

> [!IMPORTANT]
>Si el comando `py` no está disponible pero `python --version` sí funciona, usa:
>
>```powershell
>python -m venv .venv
>```

La carpeta `.venv` se crea dentro del proyecto; normalmente no se sube a Git porque se puede volver a generar.

### 3. Activar el entorno virtual 🔋

Dependiendo de tu terminal, tendrás que utilizar uno de estos comandos para activar el entorno virtual:

| Sistema o terminal | Comando |
| --- | --- |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows CMD | `.venv\Scripts\activate.bat` |
| macOS o Linux (bash/zsh) | `source .venv/bin/activate` |

Sabrás que se ha activado cuendo veas `(.venv)` al principio de la línea de comandos. 

>[!IMPORTANT]
>A partir de ahora, las instalaciones con `python -m pip` se harán dentro de este entorno.

### 4. Instalar dependencias 🔧🛠️

Para instalar un paquete dentro del entorno virtual, utiliza `python -m pip`. Por ejemplo:

```text
python -m pip install requests
```

#### Fichero Requirements.txt 🗒️

Cuando descargas o clonas un proyecto de otra persona, el código fuente está ahí, pero **las librerías que importa no vienen incluidas**. El `requirements.txt` le dice a Python exactamente qué paquetes tiene que descargar para que ese código funcione.


Se pueden instalar las dependencias registadas en el `requirements.txt` con el siguiente comando:

```text
python -m pip install -r requirements.txt
```

Para generar nuestro propio `requirements.txt`:

```text
python -m pip freeze > requirements.txt
```


### 5. No subir dependencias a GitHub 👷🏻

Crea un archivo llamado `.gitignore` en la carpeta del proyecto y añade:

```gitignore
.venv/
__pycache__/
*.py[cod]
```

Así Git ignorará el entorno virtual y algunos archivos generados por Python. Sí debes guardar en el repositorio los archivos del proyecto, como `main.py` y `requirements.txt`.

La estructura puede quedar así:

```text
mi_proyecto/
   .venv/
   .gitignore
   main.py
   requirements.txt
```

### 6. Desactivar el entorno virtual ❌

Cuando termines de trabajar, puedes desactivar el entorno virtual con:

```text
deactivate
```

>[!IMPORTANT]
>Para volver a trabajar en el proyecto, abre una terminal en su carpeta y **repite el paso 4**. Si necesitas reconstruir el entorno, créalo de nuevo y reinstala las dependencias desde `requirements.txt`.
