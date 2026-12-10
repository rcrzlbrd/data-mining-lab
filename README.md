# Data Mining Lab

Repositorio de prácticas, laboratorios y competencia final de la materia **Minería de Datos** (*Data Mining*). Este portafolio documenta el recorrido completo desde la limpieza y auditoría de datos crudos hasta la modelación multidimensional, minería de patrones, modelos probabilísticos y análisis de redes complejas (grafos multiplex).

---

## Índice de Contenidos del Semestre

### 1. Fundamentos, Limpieza y *Parsing* de Datos
| # | Notebook | Tema |
| :-: | :--- | :--- |
| 01 | [01_environment_test.ipynb](01_environment_test.ipynb) | Prueba y verificación del entorno |
| 02 | [02_dirty_work.ipynb](02_dirty_work.ipynb) | Exploración inicial con datos sucios |
| 03 | [03_read_first_csv.ipynb](03_read_first_csv.ipynb) | Lectura e inspección de archivos CSV |
| 04 | [04_data_interrogation.ipynb](04_data_interrogation.ipynb) | Interrogación de datos y sumarización categórica |
| 05 | [05_other_summarization_techniques.ipynb](05_other_summarization_techniques.ipynb) | Técnicas de sumarización y asimetría (*Skewness*) |
| 06 | [06_data_surgery.ipynb](06_data_surgery.ipynb) | Cirugía y depuración de datos |
| 07 | [07_parser.ipynb](07_parser.ipynb) | *Parsing* básico de registros |
| 08 | [08_advanced_parser.ipynb](08_advanced_parser.ipynb) | *Parsing* avanzado y normalización de unidades de medida |

### 2. Geometría de Datos y Espacio Multidimensional
| # | Notebook | Tema |
| :-: | :--- | :--- |
| 09 | [09_data_geometry_1.ipynb](09_data_geometry_1.ipynb) | Geometría de Datos I: *El Secuestro del Hiperplano* |
| 10 | [10_data_geometry_2.ipynb](10_data_geometry_2.ipynb) | Geometría de datos en producción |
| 11 | [11_data_geometry_3.ipynb](11_data_geometry_3.ipynb) | Geometría de Datos II |
| 12 | [12_data_geometry_4.ipynb](12_data_geometry_4.ipynb) | Geometría de datos en producción II |
| 13 | [13_multidimensional_model_1.ipynb](13_multidimensional_model_1.ipynb) | El modelo multidimensional: construcción del espacio |
| 14 | [14_multidimensional_model_2.ipynb](14_multidimensional_model_2.ipynb) | Métricas de distancia en espacios multidimensionales |
| 15 | [15_geometric_scouting.ipynb](15_geometric_scouting.ipynb) | *Scouting* geométrico de jugadores |

### 3. *Data Warehousing*, OLAP y *Feature Engineering*
| # | Notebook | Tema |
| :-: | :--- | :--- |
| 16 | [16_data_warehouses.ipynb](16_data_warehouses.ipynb) | Arquitectura de *Data Warehouse*: esquema de estrella (banca) |
| 17 | [17_data_warehouse_homework.ipynb](17_data_warehouse_homework.ipynb) | Construcción del almacén de datos de la liga |
| 18 | [18_olap_operations_exercise.ipynb](18_olap_operations_exercise.ipynb) | Operaciones OLAP en Spotify (dataset 2024) |
| 19 | [19_feat_eng_workclass.ipynb](19_feat_eng_workclass.ipynb) | Matriz tensorial y *Feature Engineering* (fútbol) |

### 4. Reglas de Asociación, Restricciones y Modelos Probabilísticos
| # | Notebook | Tema |
| :-: | :--- | :--- |
| 20 | [20_association_rules_spotify.ipynb](20_association_rules_spotify.ipynb) | Reglas de asociación en *playlists* de Spotify |
| 21 | [21_assoc_rules_direction_classwork.ipynb](21_assoc_rules_direction_classwork.ipynb) | Motor de recomendación (*GameStore*) |
| 22 | [22_constraints_workclass.ipynb](22_constraints_workclass.ipynb) | Minería sujeta a restricciones logísticas (*Amazon Hub*) |
| 23 | [23_gaussian_mixture_model.ipynb](23_gaussian_mixture_model.ipynb) | Segmentación de jugadores con Modelos de Mezcla Gaussiana (GMM) |
| 24 | [24_logistic_baja_california.ipynb](24_logistic_baja_california.ipynb) | Caso de estudio: logística y telemetría GPS en Baja California |

### 5. Minería de Grafos y Análisis de Redes
| # | Notebook | Tema |
| :-: | :--- | :--- |
| 25 | [25_intro_graphs.ipynb](25_intro_graphs.ipynb) | Introducción a grafos: *El ADN de las Redes* |
| 26 | [26_graph_extraction.ipynb](26_graph_extraction.ipynb) | Extracción de grafos (caso Twitch) |
| 27 | [27_Muplitex_graphs.ipynb](27_Muplitex_graphs.ipynb) | Grafos multiplex (múltiples relaciones) |
| 28 | [28_cazando_al_falso_influencer.ipynb](28_cazando_al_falso_influencer.ipynb) | Detección de falsos *influencers* |

---

## Stack Tecnológico

- **Lenguaje:** Python 3
- **Manipulación y Análisis de Datos:** `pandas`, `numpy`
- **Machine Learning y Minería de Patrones:** `scikit-learn`, `mlxtend`
- **Análisis de Redes y Grafos:** `networkx`
- **Visualización:** `matplotlib`, `seaborn`
- **Entorno de Trabajo:** Jupyter Notebooks

---

## Cómo Reproducir los Notebooks

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/rcrzlbrd/data-mining-lab.git
   cd data-mining-lab
   ```

2. **Crear y activar un entorno virtual** (por ejemplo, con `conda` o `venv`):
   ```bash
   python -m venv datamining-env
   source datamining-env/bin/activate 
   ```

3. **Instalar las dependencias principales:**
   ```bash
   pip install pandas numpy scikit-learn networkx mlxtend matplotlib seaborn jupyter
   ```

4. **Ejecutar Jupyter:**
   ```bash
   jupyter notebook
   ```
