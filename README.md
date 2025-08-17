# 📊 Proyecto Churn - Predicción de Cancelación de Clientes

Este proyecto tiene como objetivo **predecir la cancelación de clientes** (churn) en una empresa de telecomunicaciones, utilizando diferentes modelos de Machine Learning.
El análisis se desarrolló inicialmente en **Google Colab** y luego fue migrado a **VSCode** para trabajar con un entorno más controlado y versionado con **GitHub**.

## 🚀 Tecnologías usadas
- Python 3.11
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📂 Estructura del proyecto
```
📁 proyecto_churn/
 ├── proyecto_churn.ipynb   # Notebook con el desarrollo completo
 ├── requirements.txt       # Dependencias del proyecto
 ├── README.md              # Documentación
 └── data/                  # (Opcional) Archivos de datos si los usas localmente
```

## ⚙️ Instalación y uso

### 1) Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/proyecto_churn.git
cd proyecto_churn
```

### 2) Crear entorno virtual y activarlo
```bash
python -m venv venv
```
**Activación**
- Windows:
  ```bash
  venv\Scripts\activate
  ```
- Linux/Mac:
  ```bash
  source venv/bin/activate
  ```

### 3) Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4) Abrir y ejecutar el notebook
Con **VSCode** (extensiones *Python* y *Jupyter*) o con Jupyter:
```bash
jupyter notebook proyecto_churn.ipynb
```

## 📊 Modelos aplicados
1. **Regresión Logística** → Modelo lineal con normalización de datos (pipeline con `StandardScaler`).  
2. **Árbol de Decisión** → Modelo basado en reglas, no requiere normalización.  
3. **Random Forest** → Ensamble de árboles, más robusto y con mejor generalización.

## 📈 Evaluación de modelos
Se usaron las métricas estándar para clasificación:
- **Accuracy (Exactitud)**
- **Precision (Precisión)**
- **Recall (Sensibilidad)**
- **F1-Score**
- **Matriz de Confusión**

> En problemas de churn se prioriza el **Recall** de la clase positiva (cancelación) para identificar la mayor cantidad de clientes en riesgo.

## 🔍 Principales hallazgos
- **Variables clave**:
  - Tipo de contrato (month-to-month vs anual/bianual)
  - Tenure (antigüedad)
  - Cargos mensuales (MonthlyCharges) y totales
  - Método de pago
  - Servicios adicionales (TechSupport, OnlineSecurity)
- **Modelo con mejor rendimiento**: **Random Forest**, por su equilibrio entre *recall* y *F1-score* y su robustez ante relaciones no lineales.
- **Observaciones**:
  - Árbol de Decisión puede tender a **overfitting** si no se controla la profundidad.
  - Regresión Logística es interpretable, pero puede no capturar relaciones complejas sin ingeniería de variables.

## 💡 Estrategias de retención sugeridas
1. **Incentivar contratos a largo plazo** (migrar desde mensual con descuentos/beneficios).
2. **Bundles y valor agregado** (ofrecer TechSupport/OnlineSecurity con prueba gratuita).
3. **Gestión de precios** (ofertas para clientes con cargos mensuales altos).
4. **Fricción de pago** (promover métodos automáticos como tarjeta/débito).
5. **Playbooks por riesgo** usando un **score de churn** (alto: contacto humano + oferta; medio: bundles; bajo: fidelización).

## ✨ Autor
**Diego Fernando Chacón Estacio**  
Proyecto académico universitario — 2025
