# Deep-Health

Aplicación de escritorio para gestión, análisis y visualización de datos clínicos y de pacientes, desarrollada con **PyQt6** y **Matplotlib/Seaborn**. Permite cargar bases de datos tabulares, realizar análisis estadístico exploratorio, generar gráficos interactivos y administrar registros de usuarios.

## Características principales

- **Interfaz gráfica de escritorio (GUI):** Construida con **PyQt6** y hojas de estilo personalizadas (`Styles/style.css`, `Styles/analysis_style.css`), con sistema de inicio de sesión (`LoginWindow`).
- **Análisis y visualización clínica:** Gráficos estadísticos integrados con **Matplotlib** (`QtAgg`) y **Seaborn** mediante `FigureCanvasQTAgg` y barra de navegación interactiva.
- **Gestión de datos:** Carga, edición y búsqueda de registros en tablas (`QTableWidget`) con soporte para archivos Excel (`.xlsx`) mediante `Pandas`.
- **Generador de datos sintéticos:** Script `crear_bases_de_datos.py` para generar registros de prueba reproducibles con `NumPy` y `Pandas`.

## Stack tecnológico

- **Lenguaje:** Python 3.9+
- **Interfaz Gráfica:** PyQt6, QSS/CSS
- **Datos y Visualización:** Pandas, NumPy, Matplotlib, Seaborn, OpenPyXL

## Estructura del proyecto

```text
Deep-Health/
├── data/
│   └── users.xlsx              # Base de datos de usuarios
├── icons/                      # Iconos de la interfaz gráfica
├── Styles/                     # Hojas de estilo CSS/QSS
│   ├── style.css
│   └── analysis_style.css
├── Aplicacion.py               # Punto de entrada principal de la aplicación
├── pre_app.py                  # Versión previa / prototipo de la aplicación
├── crear_bases_de_datos.py     # Generador de datasets sintéticos de prueba
└── README.md
```

## Capturas de pantalla

<img width="313" height="498" alt="image" src="https://github.com/user-attachments/assets/2d376946-ae30-47b8-b258-239dc9dff3bf" />
<img width="594" height="310" alt="image" src="https://github.com/user-attachments/assets/a8e872bc-0bad-4330-866c-2630e2589e82" />
<img width="591" height="313" alt="image" src="https://github.com/user-attachments/assets/f9e55dcd-9b90-4a4e-9201-259dd5aa74aa" />




## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/Deep-Health.git
cd Deep-Health
```

2. **Crear y activar un entorno virtual:**
```bash
python -m venv .venv
# En Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# En Linux / macOS:
source .venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install PyQt6 pandas numpy matplotlib seaborn openpyxl
```

4. **Ejecutar la aplicación:**
```bash
python Aplicacion.py
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)
