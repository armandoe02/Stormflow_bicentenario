# StormFlow · Red de alcantarillado de Ciudad Bicentenario

Aplicación de escritorio (Python, PySide6 y ModernGL) para simular una red de alcantarillado y ver los pozos y tuberías en 3D. El archivo que abre la ventana es `main.py`.

Es un modelo académico simplificado, sin calibración hidráulica ni ejecución de SWMM.

## Antes de empezar

1. Instala **Python 3.12 de 64 bits** (3.11 también sirve). Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/). En Windows, activa la opción del lanzador `py` al instalar.
2. Instala [Git](https://git-scm.com/downloads) si no lo tienes, o usa el botón verde **Code → Download ZIP** de esta página y extrae el ZIP.
3. Necesitas internet la primera vez para descargar las dependencias. El programa no descarga nada por su cuenta ni hace instalaciones automáticas.

## 1. Descargar el proyecto

```bash
git clone https://github.com/armandoe02/Stormflow_bicentenario.git
cd Stormflow_bicentenario
```

Si descargaste el ZIP, abre una terminal dentro de la carpeta extraída. Debes ver juntos `main.py`, `requirements.txt`, `datos/` y `recursos/` (usa `ls` en macOS y Linux, o `dir` en Windows).

## 2. Instalar y ejecutar

### Windows · PowerShell

**Primera ejecución**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Si PowerShell no reconoce `py`, prueba `python --version`. Si muestra 3.11 o 3.12, usa `python -m venv .venv` y sigue con las dos últimas líneas.

**Las próximas veces**

```powershell
.\.venv\Scripts\python.exe main.py
```

### macOS · Terminal

El entorno se crea en `~/venvs/stormflow`, fuera de la carpeta del proyecto. Así se evitan errores de Qt cuando el proyecto está en el Escritorio, Documentos o iCloud.

**Primera ejecución**

```bash
python3.12 -m venv ~/venvs/stormflow
~/venvs/stormflow/bin/python -m pip install -r requirements.txt
~/venvs/stormflow/bin/python main.py
```

Si tu instalación usa el nombre `python3`, comprueba `python3 --version`. Si muestra 3.11 o 3.12, crea el entorno con `python3 -m venv ~/venvs/stormflow`.

**Las próximas veces**

```bash
~/venvs/stormflow/bin/python main.py
```

### Linux · Terminal

Abre la terminal desde una sesión con escritorio gráfico y comprueba `python3 --version`. Si es 3.11 o 3.12:

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python main.py
```

Si el comando predeterminado apunta a otra versión, instala Python 3.11 o 3.12 con el gestor de tu distribución y usa el nombre específico, por ejemplo `python3.12 -m venv .venv`. En Debian o Ubuntu, si aparece un error sobre `ensurepip`, instala `sudo apt install python3.12-venv` y repite la creación del entorno.

**Las próximas veces**

```bash
./.venv/bin/python main.py
```

## Cómo comprobar que abrió correctamente

La ventana inicial muestra la tubería **P12** en el minuto 12 de lluvia moderada. Para reproducir un ejemplo del proyecto, busca el pozo **11** y mueve el reloj al **minuto 23**. Con la configuración inicial, la entrada y la salida deben mostrar aproximadamente **68,59 L/s** cada una y la reserva **0,00 m³**.

## Cómo usar la aplicación

- Arrastra el mapa para moverlo y usa la rueda del ratón para acercar.
- Selecciona un pozo o tramo, o busca su código.
- **Ficha técnica** muestra los datos del tramo o los recorridos BFS, DFS, ruta y eventos del pozo.
- Gira la pieza 3D arrastrando. **Corte** permite ver el flujo.
- El reloj indica el tiempo simulado. Pulsa la gráfica para cambiar el instante.
- Desplázate hacia abajo para ver las sobrecargas y selecciona una fila para revisar el pico.
- **Resultados** compara el balance final.
- **Configurar** recalcula los cinco escenarios y limpia el historial de consultas.

### Pozos 3D

Elige *Lluvia moderada*, busca el pozo 11 y mueve el reloj al minuto 23.

- Azul continuo = entrada. Verde discontinuo = salida. Si coinciden, ambas curvas ocupan la misma posición.
- **Reserva** es el volumen acumulado.
- La cámara muestra las entradas y salidas agregadas.
- La lámina de agua ilustra el paso del flujo y la reserva relativa al máximo de ese pozo en el escenario. No representa una profundidad medida.
- La animación es ilustrativa, incluso en pausa: en pausa se mantiene la animación del caudal del instante seleccionado.

## Alcance del modelo

- Los CSV de `datos/` alimentan el motor. El Excel de `datos_originales/` se incluye como referencia.
- El plano tiene posiciones aproximadas.
- El área se distribuye entre ocho fuentes.
- El uso se limita a la capacidad, y la demanda puede superarla.
- La reserva permanece en los pozos para el siguiente paso.
- Es un modelo académico simplificado, sin calibración hidráulica ni ejecución de SWMM.

## Estructura del proyecto

| Ruta | Qué contiene |
|---|---|
| `main.py` | Organiza la ventana y los controles. |
| `vistas.py` | Dibuja la red, la pieza 3D y la curva. |
| `carga/` | Lectura de datos. `series.py` prepara las instantáneas; `convertir_excel.py` usa `openpyxl` para convertir el Excel original. |
| `simulacion/` | Motor de la simulación. |
| `estructuras/` y `algoritmos/` | Estructuras de datos y algoritmos que gestionan el grafo. |
| `modelo/` | Clases del modelo (nodos, tuberías, cuenca, escenarios). |
| `render3d/` | Renderizado 3D de pozos y tuberías con ModernGL y OpenGL 3.3. |
| `reportes/` | Exportación de resultados a CSV. |
| `pruebas/` | Pruebas automáticas. |

## Pruebas

Con el mismo Python del entorno que creaste, desde la carpeta del proyecto:

```bash
python -m unittest discover
```

Usa el Python de tu entorno (por ejemplo `~/venvs/stormflow/bin/python -m unittest discover` en macOS, o `.\.venv\Scripts\python.exe -m unittest discover` en Windows). Las pruebas de renderizado requieren un contexto OpenGL operativo.

## Ejecutar desde un editor

En **Visual Studio Code** instala las extensiones **Python** y **Python Debugger**. Abre la carpeta del proyecto, pulsa `Ctrl + Shift + P` (`Cmd + Shift + P` en macOS), elige **Python: Select Interpreter** y selecciona el Python del entorno que creaste. Abre `main.py` y pulsa **F5**.

En **PyCharm** ve a **Settings → Python → Interpreter → Add Interpreter → Existing** y elige el Python del entorno. Luego abre `main.py` y pulsa Run.

## Si algo falla

| Mensaje o síntoma | Qué hacer |
|---|---|
| No encuentra `main.py` o `requirements.txt` | Escribe `dir` en PowerShell o `ls` en macOS y Linux. Abre la carpeta que contiene ambos archivos. |
| `No module named PySide6` o `moderngl` | Repite la línea de instalación de tu sistema y abre la aplicación con el mismo Python del entorno. |
| `No module named 'carga'` (o `modelo`, `algoritmos`...) | Los nombres de las carpetas deben ser exactamente esos, sin texto extra. Descarga el proyecto de nuevo desde GitHub. |
| Windows muestra un aviso amarillo sobre scripts fuera de `PATH` | Espera a que termine la instalación. Si terminó bien, ejecuta la línea que abre `main.py`. |
| Aviso `missing font family "Segoe UI"` en macOS o Linux | Es solo informativo. Qt usa otra fuente y el programa funciona igual. |
| El mapa abre y la pieza dice «Vista simplificada» | Revisa el mensaje de la terminal. El renderizador 3D requiere ModernGL y un contexto OpenGL 3.3. Comprueba la instalación en el intérprete seleccionado y el controlador gráfico. |
| Se abre una consola que pide presionar una tecla | Abre una terminal en la carpeta del proyecto y ejecuta el comando de inicio de tu sistema para leer los mensajes. |
