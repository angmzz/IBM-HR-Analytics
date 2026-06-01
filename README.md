# IBM HR Analytics

Este repositorio contiene la implementación de un análisis de datos y modelo predictivo enfocado en la fuga de talento, desarrollado con un sólido enfoque de negocio. Para ello, se utiliza el dataset *IBM HR Analytics Employee Attrition*. El proyecto tiene como objetivo la exploración profunda de los datos y la aplicación práctica de algoritmos de Machine Learning para predecir qué empleados tienen mayor riesgo de abandonar la empresa.

El estudio se fundamenta en un flujo de trabajo que combina Análisis Exploratorio de Datos (EDA), clustering para entender distintos perfiles de empleados, predicción utilizando XGBoost e interpretabilidad del modelo mediante la librería SHAP.

## El Problema
La retención de talento es uno de los mayores desafíos para los departamentos de Recursos Humanos. Entender los factores que impulsan la renuncia de los empleados es determinante para tomar medidas preventivas efectivas. 

Desde una perspectiva de negocio, el objetivo central de este proyecto es identificar las variables críticas que llevan a un empleado a dejar la compañía y construir un clasificador capaz de predecir este riesgo. Esta capacidad predictiva y analítica ofrece un valor tangible, permitiendo enfocar los esfuerzos de retención de manera proactiva en las áreas o perfiles más vulnerables, optimizando los recursos de la empresa y evitando los altos costos asociados a la rotación de personal.

## Uso del Repositorio

### 1. Clonar el Repositorio

```bash
git clone https://github.com/angmzz/IBM-HR-Analytics.git
cd IBM-HR-Analytics
```

### 2. Configuración del Entorno

Este proyecto soporta tanto **Conda** como **Pip** (Venv).

#### Conda

```bash
# Crear el entorno con todas las dependencias
conda env create -f environment.yml

# Activar el entorno
conda activate IBM-HR-Analytics
```

#### Venv

```bash
# Crear entorno virtual (Windows)
python -m venv .venv

# Activar el entorno (Windows)
.\.venv\Scripts\activate

# (Opcional) En macOS/Linux:
# python3 -m venv .venv
# source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

### 3. Ejecutar Jupyter Lab

Una vez activado el entorno, iniciar el servidor para abrir el notebook interactivo:

```bash
jupyter lab
```
