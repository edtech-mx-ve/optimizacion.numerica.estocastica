<div align="center">

# OPTIMIZACIÓN NUMÉRICA

### Unidad 4 · Práctica: Solución de Ejercicios de Optimización Numérica Estocástica

**14 ejercicios · Fundamentos matemáticos · Laboratorio de experimentación · Aplicaciones prácticas**

**Python · NumPy · SciPy · pandas · Matplotlib · Google Colab · Jupyter / Binder**

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.estocastica/main?urlpath=lab/tree/Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb)
[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.estocastica/blob/main/Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb)

[Repositorio GitHub](https://github.com/edtech-mx-ve/optimizacion.numerica.estocastica) · [Notebook de la práctica](Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb)

</div>

## 1. Presentación y alcance

La práctica corresponde a la Unidad 4 del programa de Optimización. Su propósito es aproximar mínimos y máximos de funciones objetivo mediante procedimientos que incorporan aleatoriedad en la exploración, la aceptación de candidatos o la evolución de poblaciones, respetando las condiciones de cada modelo.

**Institución:** Instituto Internacional de Aguascalientes.  
**Maestría:** Inteligencia Artificial para la Transformación Digital.  
**Programa:** Optimización · Unidad 4.  
**Alumno:** Antonio Nicolás Toro González.  
**Tutor:** Dr. Luis Julián Domínguez Pérez.  
**Fecha:** diciembre de 2026.  
**Versión del notebook:** V1.13.

Se presentan 14 ejercicios, organizados en dos apartados, con fundamentación matemática, restricciones, código ejecutable, resultados, gráficas y conclusiones vinculadas al problema. Se conservan los cuatro métodos originales y sus parámetros. El laboratorio experimenta con cuatro ejercicios sin modificar la ejecución principal, cuya semilla es 21.

## 2. Métodos y ejercicios

### I. Ejercicios principales (01–11)

| N.º | Ejercicio | Método | Archivo docente de origen |
|:---:|:---|:---|:---|
| 01 | Función cuadrática | Búsqueda aleatoria | `main.py` |
| 02 | Ascenso de colinas cuadrático | Ascenso de colinas | `02_ascensocolinas.py` |
| 03 | Función sinusoidal | Recocido simulado | `03_recocidosumulado.py` |
| 04 | Reflector de antena | Búsqueda aleatoria | `04_aleatoria_antenas.py` |
| 05 | Altitud de vuelo de un dron | Ascenso de colinas | `05_ascensocolinas_rutas.py` |
| 06 | Proporción de capital en un activo | Recocido simulado | `06_recocido_finanzas.py` |
| 07 | Material compuesto | Búsqueda aleatoria | `07_aleatoria_materiales.py` |
| 08 | Planificación de producción | Recocido simulado | `09_recocido_produccion.py` |
| 09 | Planta de energía | Algoritmo genético | `10_geneticenergy.py` |
| 10 | Portafolio de cuatro activos | Algoritmo genético | `11_geneticportafolio.py` |
| 11 | Diseño paramétrico de un puente | Algoritmo genético | `12_geneticpuente.py` |

El ZIP docente contiene 11 problemas únicos. El archivo `10_geneticenergy.py` incluye dos versiones del mismo problema; se conserva una implementación con visualización. La numeración del notebook es consecutiva y la correspondencia anterior mantiene la trazabilidad. En los ejercicios 10 y 11 se corrige el uso de una lista de fitness desactualizada al seleccionar el individuo final.

### II. Ejercicios adicionales (12–14)

| N.º | Ejercicio | Método | Iteraciones |
|:---:|:---|:---|---:|
| 12 | Maximización de la producción mediante la temperatura | Búsqueda aleatoria | 100 |
| 13 | Minimización del costo de un paquete | Búsqueda aleatoria | 200 |
| 14 | Maximización de la altura de un proyectil | Búsqueda aleatoria | 150 |

Fuente: `OptimizacionEstocaica-ejercicios.txt`, ejercicios 1 a 3.

### Laboratorio de experimentación (complementario)

| Ejercicio | Parámetro | Original | Alternativo | Propósito |
|:---:|:---|---:|---:|:---|
| 01 | Iteraciones | 1000 | 2000 | Ampliar el número de candidatos evaluados. |
| 02 | Paso | 0.1 | 0.2 | Modificar la amplitud de las perturbaciones locales. |
| 03 | Enfriamiento | 0.95 | 0.99 | Regular la reducción de temperatura. |
| 10 | Probabilidad de mutación | 0.05 | 0.10 | Modificar la diversidad de la población. |

La configuración entregada utiliza 20 repeticiones por variante (`repeticiones_lab = 20`, rango 2–50). Cada experimento activo compara 40 corridas con semillas emparejadas; los cuatro controles están activados en el archivo. Se pueden desactivar individualmente. Los resultados del laboratorio no sustituyen ni modifican los 14 resultados principales.

## 3. Resultados de la ejecución de referencia

Los valores siguientes corresponden a la ejecución local del notebook con semilla 21; las referencias analíticas (A) y numéricas (N) se utilizan para contrastar los candidatos estocásticos. No se interpretan todas las referencias numéricas como certificados de optimalidad global.

| N.º | Solución obtenida | Valor objetivo | Referencia |
|:---:|:---|---:|---:|
| 01 | x=-1.497231 | 2.75000767 | 2.75 (A) |
| 02 | x=1.996199; y=-3.004807 | 3.75545947e-05 | 0 (A) |
| 03 | x=-1.304486 | -0.794580114 | -0.794582338 (N) |
| 04 | x (m)=-0.9645501 | 2.49210801 | 2.49210914 (N) |
| 05 | h (km)=1.664841 | 1.25265636 | 1.25265636 (N) |
| 06 | p=0.8167964 | 0.548401329 | 0.548401386 (N) |
| 07 | x1=0.9999176; x2=4.382264e-05; x3=3.86104e-05 | 4.99931758 | 5 (A) |
| 08 | p1 (t)=51.13772; p2 (t)=50.63483; p3 (t)=49.34171 | 1125.19659 | 1125.28685 (N) |
| 09 | P (bar)=49.8772; T (°C)=490.2083; F (kg/s)=1.101093 | 365.702963 | 366.798862 (A) |
| 10 | w1=0.2927742; w2=0.5973747; w3=0.1095635; w4=0.0002875391 | 0.124669575 | 0.124677927 (N) |
| 11 | L (m)=149.9396; H (m)=29.99877; G (cm)=19.99376 | 258.794997 | 258.895086 (A) |
| 12 | T (°C)=49.75523 | 299.994009 | 300 (A) |
| 13 | h (cm)=5.047709 | 17.5011381 | 17.5 (A) |
| 14 | θ (grados)=89.78051 | 49.9996331 | 50 (A) |

## 4. Enfoque metodológico y fundamentos

**Planteamiento → función objetivo → restricciones → método estocástico → implementación → factibilidad y contraste independiente → visualización → conclusión.**

| Método | Ejercicios | Funciones principales |
|:---|:---|:---|
| Búsqueda aleatoria | 01, 04, 07, 12, 13, 14 | `random.Random`, `uniform()` |
| Ascenso de colinas | 02, 05 | `uniform()`, comparación de candidatos vecinos |
| Recocido simulado | 03, 06, 08 | `uniform()`, `random()`, `math.exp()` |
| Algoritmo genético | 09, 10, 11 | `sample()`, `random()`, `randint()`, `uniform()` |
| Contraste matemático y numérico | Complementario | `scipy.optimize.brentq()`, `minimize(method="SLSQP")`, análisis algebraico |
| Presentación y evaluación | Transversal | NumPy, `pandas.DataFrame()`, Matplotlib, `unittest` |

Los métodos originales se implementan con Python estándar. SciPy se utiliza como herramienta independiente de contraste, no como sustituto de los algoritmos estocásticos. La factibilidad no implica optimalidad y el agotamiento de un presupuesto de iteraciones no acredita convergencia.

## 5. Estructura de archivos

```text
optimizacion.numerica.estocastica/
├── README.md
├── Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb
├── requirements.txt
├── runtime.txt
├── postBuild
└── .gitignore
```

| Componente | Aplicación |
|:---|:---|
| NumPy | Cálculo, mallas, vectores y estadísticas. |
| SciPy | Raíces y referencias numéricas independientes. |
| pandas / Matplotlib | Tablas y visualización científica. |
| IPython / matplotlib-inline | Presentación de resultados. |
| JupyterLab / ipykernel | Interfaz y ejecución del notebook. |

`requirements.txt` fija las dependencias directas e infraestructura Jupyter usadas en la validación local; no congela todas las dependencias transitivas. `runtime.txt` solicita Python 3.13 a Binder, en consonancia con la versión de Python del notebook suministrado. `postBuild` registra el kernel y comprueba los recursos de JupyterLab y una ejecución básica. No se requiere `apt.txt`, Couenne, GLPK, Pyomo, OR-Tools ni AMPLPy para esta práctica.

## 6. Implementación y ejecución

### 6.1. Binder

Después de publicar los archivos en `main`, abrir [Ejecutar en Binder](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.estocastica/main?urlpath=lab/tree/Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb). En JupyterLab, seleccionar **Run → Run All Cells**. Descargar el notebook al finalizar si se desea conservar el trabajo; las sesiones son temporales.

### 6.2. Google Colab

Después de publicar, abrir [el notebook en Colab](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.estocastica/blob/main/Antonio_Toro_Unidad_4_Optimizacion_Estocastica_V1_13.ipynb), utilizar CPU y seleccionar **Entorno de ejecución → Ejecutar todas**. La preparación automática instala las bibliotecas científicas ausentes si `instalar_dependencias = True`. Colab puede utilizar versiones distintas de las fijadas en `requirements.txt`; la primera celda informa de las versiones reales. No se necesita GPU.

### 6.3. JupyterLab local (Windows)

Con Python 3.13 instalado, ejecutar desde la raíz del repositorio:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m jupyterlab
```

Abrir el notebook y ejecutar todas las celdas en orden. Para variar parámetros, ajustar únicamente los controles del laboratorio. No modificar `SEMILLA = 21` si se quiere reproducir la práctica principal.

### 6.4. Verificación

En la validación local de este paquete (Python 3.13.5, NumPy 2.3.5, SciPy 1.17.0, pandas 2.2.3 y Matplotlib 3.10.8), el notebook se ejecutó de principio a fin:

| Indicador | Resultado observado |
|:---|---:|
| Celdas totales | 78 |
| Celdas de código | 31 |
| Ejercicios factibles | 14/14 |
| Pruebas principales | 26/26 |
| Prueba independiente del laboratorio | 1/1 |
| Gráficas producidas | 27 |
| Violación máxima de restricciones | 0 |
| Errores de ejecución | 0 |

El notebook de publicación se entrega sin salidas guardadas, siguiendo el modelo de la Unidad 3; la ejecución las regenera. Se mantuvo la configuración de 20 repeticiones del archivo recibido y se corrigió el texto que todavía indicaba cinco. No se cambiaron los cálculos ni las conclusiones. La instalación desde cero en un entorno limpio, la construcción remota de Binder y la ejecución directa de esta copia en Colab todavía no han sido comprobadas.

## 7. Publicación

Repositorio público de destino: [optimizacion.numerica.estocastica](https://github.com/edtech-mx-ve/optimizacion.numerica.estocastica), rama `main`. Extraer los seis archivos del ZIP en la raíz del repositorio local. Si todavía no se ha clonado:

```powershell
git clone https://github.com/edtech-mx-ve/optimizacion.numerica.estocastica.git
cd optimizacion.numerica.estocastica
```

Extraer los archivos en esta carpeta y luego ejecutar:

```powershell
git add .
git add --chmod=+x postBuild
git status
git branch -M main
git commit -m "Unidad 4 V1.13 - Optimizacion numerica estocastica"
git push -u origin main
```

El permiso de ejecución de `postBuild` es importante para Binder. No copiar el directorio `.git` de la Unidad 3 ni publicar entornos virtuales, credenciales o cachés. Los enlaces de Binder y Colab funcionarán después de la publicación y de la disponibilidad de sus servicios. El repositorio estaba vacío al preparar este paquete; no se efectuó ningún cambio remoto.

## 8. Limitaciones y uso académico

- Los resultados son candidatos estocásticos reproducibles con la semilla 21, no garantías de optimalidad universal.
- Las referencias numéricas contrastan el resultado, pero no constituyen por sí mismas una prueba global. Las referencias analíticas se justifican en cada ejercicio correspondiente.
- El laboratorio compara parámetros mediante semillas emparejadas; sus resultados dependen del presupuesto y no sustituyen la práctica principal.
- Los modelos de ingeniería y finanzas son didácticos y no certifican seguridad, diseño industrial ni rentabilidad real.
- Antes de publicar, comprobar la autorización para difundir el material docente y la identificación académica presente en el notebook. Los ZIP y TXT docentes originales no se incluyen en el paquete de publicación.

## 9. Referencias de consulta

- Domínguez Pérez, L. J. (2026). *Optimización numérica: 4. Optimización estocástica* [Diapositivas de clase]. Instituto Internacional de Aguascalientes.
- *Codigo.zip* [Programas Python de la Unidad 4]. Material docente suministrado.
- *OptimizacionEstocaica-ejercicios.txt* [Tres enunciados de búsqueda aleatoria]. Material docente suministrado.
- Kochenderfer, M. J., & Wheeler, T. A. (2019). *Algorithms for optimization*. MIT Press. https://algorithmsbook.com/optimization/
- Talbi, E. G. (2009). *Metaheuristics: From design to implementation*. John Wiley & Sons. https://doi.org/10.1002/9780470496916

**Documentación computacional:** [NumPy](https://numpy.org/doc/stable/) · [SciPy Optimize](https://docs.scipy.org/doc/scipy/reference/optimize.html) · [pandas](https://pandas.pydata.org/docs/) · [Matplotlib](https://matplotlib.org/stable/) · [Binder](https://mybinder.readthedocs.io/en/latest/) · [repo2docker](https://repo2docker.readthedocs.io/en/latest/config_files/).

---

<div align="center">

**OPTIMIZACIÓN NUMÉRICA · Unidad 4**

*Fundamentación matemática, implementación computacional y validación de métodos estocásticos.*

</div>
