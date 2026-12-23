# E-commerce Churn Model (Análisis y Predicción de Abandono)

Proyecto de análisis exploratorio (EDA), modelado predictivo de abandono de clientes (*churn*) y visualización de métricas a partir del dataset **Online Retail II**.

## Estructura del proyecto

```text
proyecto_churn/
├── datos_limpios/
│   ├── retail_app.db                # Base de datos SQLite con tablas normalizadas y predicciones
│   └── *.csv                        # Tablas exportadas (clientes, facturas, productos, etc.)
├── eda_y_limpieza.ipynb             # Notebook con limpieza, EDA, RFM y modelos predictivos
├── requirements.txt                 # Dependencias de Python
├── .gitignore                       # Archivos excluidos del repositorio
└── README.md                        # Este archivo
```

## Requisitos previos

* **Python 3.10 o superior** instalado (en Windows, asegurarse de marcar *"Add python.exe to PATH"* durante la instalación).
* **Visual Studio Code** con las extensiones **Python** y **Jupyter** (de Microsoft).

## Cómo instalar y ejecutar el proyecto localmente

1. **Clonar el repositorio:**
   ```bash
   git clone <URL_DE_TU_REPOSITORIO>
   cd proyecto_churn
   ```

2. **Crear el entorno virtual (`venv`):**
   ```bash
   python -m venv venv
   ```
   *(Si en Windows no reconoce `python`, usar `py -m venv venv`)*

3. **Activar el entorno virtual:**
   * **Windows (PowerShell / CMD):**
     ```bash
     venv\Scripts\activate
     ```
   * **Mac / Linux:**
     ```bash
     source venv/bin/activate
     ```
   *(Deberás ver `(venv)` al inicio de la línea de comandos).*

4. **Instalar las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Ejecutar el Notebook:**
   * Abre `eda_y_limpieza.ipynb` en VS Code.
   * Arriba a la derecha, haz clic en **Seleccionar kernel** > **Entornos de Python** y elige tu entorno `venv`.
   * Ejecuta las celdas en orden.

6. **Consultas SQL sobre la base de datos:**
   El proyecto incluye `datos_limpios/retail_app.db`. Puedes consultarla desde el notebook usando `sqlite3` + `pandas` o con la extensión `ipython-sql`:
   ```python
   %load_ext sql
   %sql sqlite:///datos_limpios/retail_app.db
   ```

## Notas sobre los datos
* Los datos de contacto de los clientes (`name`, `email`, `phone`, `address`) son ficticios y generados automáticamente con `Faker` para cumplir con prácticas de ética de datos.
* Si el archivo original `online_retail_II.csv` no está en el repositorio (por su tamaño), descárgalo y colócalo en la raíz del proyecto antes de volver a ejecutar el pipeline de limpieza desde cero.