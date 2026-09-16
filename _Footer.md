# Entorno local — Walmart M5 · Grupo 3

Guía para correr el análisis en tu máquina, sin los límites de Google Colab.

---

## Paso 1 · Instalar Python

Descargá Python 3.11 o 3.12 desde `python.org/downloads`.

**En Windows, en la primera pantalla del instalador marcá la casilla
"Add Python to PATH".** Si se te olvida, ningún comando funcionará después y
hay que reinstalar.

Verificá abriendo una terminal nueva:

```bash
python --version
```

En macOS o Linux puede que tengas que usar `python3` en lugar de `python`.

---

## Paso 2 · Instalar Visual Studio Code

Descargalo de `code.visualstudio.com`.

Abrilo y entrá al panel de extensiones (el ícono de cuadritos en la barra
lateral, o `Ctrl+Shift+X`). Instalá estas dos, ambas publicadas por Microsoft:

- **Python**
- **Jupyter**

La segunda te permite ejecutar celdas dentro de VS Code, igual que en Colab.

---

## Paso 3 · Crear la carpeta del proyecto

```bash
mkdir walmart-m5
cd walmart-m5
```

Copiá dentro `00_diagnostico.py`, `01_pipeline.py` y `requirements.txt`.

Abrí la carpeta desde VS Code con **Archivo → Abrir carpeta**. Es importante
abrir la carpeta y no los archivos sueltos, porque VS Code usa la carpeta para
ubicar el entorno virtual.

---

## Paso 4 · Crear el entorno virtual

Un entorno virtual aísla las librerías de este proyecto del resto del sistema.
Sin él, tarde o temprano una versión de pandas de otro proyecto rompe este.

Abrí la terminal integrada con `Ctrl+ñ` (o **Terminal → Nueva terminal**):

```bash
python -m venv .venv
```

Activalo:

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `.venv\Scripts\Activate.ps1` |
| Windows (CMD) | `.venv\Scripts\activate.bat` |
| macOS / Linux | `source .venv/bin/activate` |

Sabés que funcionó porque aparece `(.venv)` al inicio de la línea.

> **Si PowerShell bloquea el script**, ejecutá una sola vez:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

Por último, decile a VS Code que use ese entorno: `Ctrl+Shift+P` →
escribí `Python: Select Interpreter` → elegí el que diga `.venv`.

---

## Paso 5 · Instalar las librerías

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Tarda unos minutos la primera vez.

---

## Paso 6 · Medir tu máquina

```bash
python 00_diagnostico.py
```

Te dice cuánta RAM tenés, cuántos núcleos, y hasta qué alcance podés escalar.
Anotá el valor de `N_JOBS` que te sugiere.

---

## Paso 7 · Descargar el dataset

Configurá el token de Kaggle como variable de entorno:

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `$env:KAGGLE_API_TOKEN="KGAT_tu_token"` |
| macOS / Linux | `export KAGGLE_API_TOKEN=KGAT_tu_token` |

Luego:

```bash
kaggle competitions download -c m5-forecasting-accuracy
```

Descomprimí el ZIP en una subcarpeta llamada `datos`. Debe quedar así:

```
walmart-m5/
├── .venv/
├── datos/
│   ├── calendar.csv
│   ├── sales_train_evaluation.csv
│   └── sell_prices.csv
├── 00_diagnostico.py
├── 01_pipeline.py
└── requirements.txt
```

---

## Paso 8 · Ajustar el alcance y ejecutar

Abrí `01_pipeline.py` y editá el bloque `CONFIG` de las primeras líneas:

```python
STORES   = ["CA_1"]      # [] = todas las tiendas
DEPTS    = ["FOODS_3"]   # [] = todos los departamentos
N_ITEMS  = None          # None = todos los productos del filtro
N_JOBS   = -1            # el valor que sugirió el diagnostico
N_TREES  = 300
```

Ejecutá:

```bash
python 01_pipeline.py
```

Los resultados quedan en `resultados/`: `metricas.csv`, `orden_compra.csv` y
`pronostico_diario.csv`.

---

## Cómo escalar de a poco

Subí un escalón por vez y mirá cuánto tarda antes de saltar al siguiente.

| Alcance | Filas | Config |
|---|---|---|
| Un departamento | ~1,6 M | `STORES=["CA_1"]`, `DEPTS=["FOODS_3"]` |
| Una tienda entera | ~5,9 M | `STORES=["CA_1"]`, `DEPTS=[]` |
| Un estado | ~24 M | `STORES=["CA_1","CA_2","CA_3","CA_4"]` |
| Todo M5 | ~59 M | `STORES=[]`, `DEPTS=[]` |

Si la máquina se queda sin memoria, bajá un escalón o reducí `N_TREES` a 100.

El script guarda `resultados/historia.parquet` después de preparar los datos.
Ese archivo carga en segundos, así que para experimentar con los modelos podés
leerlo directamente en vez de rehacer toda la preparación.

---

## Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `python no se reconoce` | Falta PATH | Reinstalar marcando "Add Python to PATH" |
| `MemoryError` | Alcance muy grande | Bajar un escalón, o `N_TREES=100` |
| `ModuleNotFoundError` | Entorno sin activar | Reactivar `.venv` |
| `FileNotFoundError: datos/...` | CSV mal ubicados | Verificar la estructura de carpetas |
| `401` en Kaggle | Token mal cargado | Revisar la variable de entorno |
| `403` en Kaggle | Reglas no aceptadas | Aceptar en la web de la competencia |
