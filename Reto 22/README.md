# Reto 22 - Aprendizaje por refuerzo

Investigamos.

## 1. ¿Qué es y qué no es el aprendizaje por refuerzo (Reinforcement Learning)?
### 1.1. Preguntas de investigación 
Las referencias consultadas para estas preguntas deben ser más de 10 y más de la mitad deben ser literatura científica.

1. ¿Qué es el aprendizaje por refuerzo (Reinforcement Learning o RL)?
2. ¿En qué se diferencia del aprendizaje supervisado, no supervisado y autosupervisado?
3. ¿Necesita un dataset para aprender?
4. ¿Es necesario disponer de un simulador?
5. ¿Es necesario utilizar redes neuronales?
6. ¿Qué diferencia existe entre aprendizaje por refuerzo y algoritmos evolutivos?
7. ¿Qué diferencia existe entre aprendizaje por refuerzo y sistemas basados en reglas?
8. ¿Qué características debe presentar un problema para que resulte adecuado aplicar aprendizaje por refuerzo?

### 1.2. Identificación de sistemas de aprendizaje por refuerzo

Determinad si los siguientes sistemas utilizan aprendizaje por refuerzo. Justificad cada respuesta.

| Sistema | ¿Es RL? | Justificación |
|---|---|---|
| Una red neuronal que clasifica imágenes de animales. | | |
| Un lobo virtual programado para perseguir siempre a la oveja más cercana. | | |
| Un robot que modifica su estrategia de navegación en función de las recompensas recibidas. | | |
| Un algoritmo genético que selecciona los vehículos más rápidos de una población. | | |
| Un programa que resuelve un laberinto mediante A*. | | |
| Un jugador de ajedrez que aprende mediante partidas contra sí mismo utilizando las victorias y derrotas como recompensas. | | |
| Un sistema que agrupa clientes mediante clustering. | | |
| Un vehículo autónomo que utiliza reglas de conducción preprogramadas. | | |
| Un sistema que aprende a distribuir recursos informáticos en función de sus resultados anteriores. | | |

## 2. ¿Cómo funciona el aprendizaje por refuerzo?
### 2.1. Preguntas de investigación

1. ¿Qué es un agente?
2. ¿Qué es un entorno?
3. ¿Qué diferencia existe entre estado y observación?
4. ¿Qué son las acciones?
5. ¿Qué es una función de recompensa?
6. ¿Qué es una política?
7. ¿Qué diferencia existe entre recompensa inmediata y recompensa acumulada?
8. ¿Qué significa explorar y explotar el conocimiento adquirido?
9. ¿Qué es un proceso de decisión de Markov (MDP)?
10. ¿Qué diferencia existe entre un paso, un episodio y una época de entrenamiento?
11. ¿Qué información conserva el agente entre episodios?
12. ¿Cómo se determina si un agente ha aprendido?

### 2.2. Funcionamiento general
- ¿Qué información recibe el agente?
- ¿Qué información proporciona al entorno?
- ¿Qué componentes deben programarse?
- ¿Qué componentes deben aprenderse?
- ¿Dónde se almacena el conocimiento adquirido?
- ¿Qué sucede cuando finaliza un episodio?
- ¿Cómo evoluciona la política durante el entrenamiento?

## 3. Investigación de los tipos de aprendizaje por refuerzo
### 3.1. Preguntas de investigación
1. ¿Qué tipos de aprendizaje por refuerzo existen?
2. ¿Qué diferencia existe entre Model-Based y Model-Free?
3. ¿Qué diferencia existe entre Value-Based, Policy-Based y Actor-Critic?
4. ¿Qué diferencia existe entre On-Policy y Off-Policy?
5. ¿Qué diferencia existe entre Online RL y Offline RL?
6. ¿Qué aporta Deep Reinforcement Learning respecto al aprendizaje tabular?
7. ¿Qué es el aprendizaje por refuerzo multiagente (MARL)?
8. ¿Qué diferencias existen entre agentes cooperativos, competitivos y mixtos?
9. ¿Qué es el aprendizaje por refuerzo jerárquico?
10. ¿Qué es el aprendizaje por refuerzo mediante preferencias humanas (RLHF)?
11. ¿Son todas estas categorías mutuamente excluyentes?
12. ¿Puede un mismo algoritmo pertenecer simultáneamente a varias categorías?

### 3.2. Elaboración de una taxonomía
Elabora una taxonomía de al menos tres niveles de profundidad que incluya las principales modalidades y familias de algoritmos. Hay que identificar qué categorías constituyen familias de algoritmos y cuáles corresponden a modalidades de entrenamiento, representación del conocimiento o formulación del problema.

Utilizad numeración jerárquica. Ejemplo de formato:
```
1. Reinforcement Learning
   1.1. Criterio de clasificación
        1.1.1. Categoría
               1.1.1.1. Algoritmo
               1.1.1.2. Algoritmo
        1.1.2. Categoría
   1.2. Criterio de clasificación
        ...
```


### 3.3. Investigación de algoritmos
Investigad los siguientes algoritmos y completad la tabla.

| Algoritmo | ¿Cómo aprende? | Model-Based / Model-Free | On-Policy / Off-Policy | ¿Utiliza redes neuronales? | Aplicaciones |
|---|---|---|---|---|---|
| Q-Learning | | | | | |
| SARSA | | | | | |
| Dyna-Q | | | | | |
| DQN | | | | | |
| REINFORCE | | | | | |
| PPO | | | | | |
| SAC | | | | | |
| QMIX | | | | | |


## 4. ¿Qué tipo de aprendizaje aplicar a cada problema?
### 4.1. Casos de uso
Analizad los siguientes escenarios.

| Caso de uso | Descripción |
|---|---|
| Laberinto | Un agente debe encontrar la salida evitando obstáculos. |
| Snake | Una serpiente debe buscar alimento sin colisionar contra paredes o contra su propio cuerpo. |
| Tres en raya | Dos jugadores compiten para conseguir tres fichas consecutivas. |
| Aterrizaje espacial | Una nave debe controlar sus propulsores para aterrizar de forma segura. |
| Conducción autónoma | Un vehículo debe completar un circuito evitando colisiones. |
| Equilibrio de un péndulo | Un sistema debe aplicar fuerzas para mantener un péndulo en equilibrio. |
| Ecosistema de lobos y ovejas | Las ovejas buscan hierba y evitan a los lobos, mientras que los lobos cazan ovejas. |
| Colonia de hormigas | Las hormigas deben localizar alimento y transportarlo al hormiguero. |
| Pilla-pilla | Unos agentes persiguen a otros que intentan escapar. |
| Almacén autónomo | Varios robots deben transportar mercancías evitando colisiones y coordinando sus movimientos. |
| Balanceador de carga | Un sistema debe distribuir peticiones entre servidores con diferentes niveles de ocupación. |
| Control de tráfico | Un conjunto de semáforos debe adaptar sus fases para minimizar la congestión. |

### 4.2. Preguntas para cada caso de uso
1. ¿Quién o quiénes son los agentes?
2. ¿Cuáles son las reglas del entorno?
3. ¿Qué información necesitan observar los agentes?
4. ¿Qué acciones pueden realizar?
5. ¿Qué objetivos deben alcanzar?
6. ¿Cómo diseñaríais la función de recompensa?
7. ¿Los espacios de estados y acciones son discretos o continuos?
8. ¿Existe cooperación o competencia entre agentes?
9. ¿Es necesario utilizar un simulador?
10. ¿Qué tipo de aprendizaje por refuerzo resulta adecuado?
11. ¿Qué algoritmo elegiríais y por qué?
12. ¿Podría resolverse el problema de forma más sencilla utilizando un algoritmo convencional?


## 5. Implementación de un sistema de aprendizaje por refuerzo utilizando IA generativa
Desarrolla un prototipo funcional en Python, ejecutable en Google Colab, utilizando un modelo de lenguaje (LLM) como asistente de programación.
El objetivo no es desarrollar manualmente todo el código, sino diseñar correctamente el sistema, dirigir su implementación, comprender el código generado y validar su funcionamiento.

### 5.1. Selección del proyecto
Coge un proytecto de entre los ejemplos anteriores o los que se listan a continuación:
Proyecto: 
1. Máquinas tragaperras (Multi-Armed Bandit)
2. Laberinto con obstáculos
3. Camino junto a un precipicio
4. FrozenLake
5. Tres en raya
6. Snake simplificado
7. Aterrizaje espacial
8. Pilla-pilla 
9. Ecosistema de lobos, ovejas y hierba

### 5.2. Diseño del sistema
Antes de solicitar al LLM que genere el código, definid los siguientes elementos.
| Componente | Diseño propuesto |
|---|---|
| Descripción del problema | |
| Agentes | |
| Entorno | |
| Reglas del entorno | |
| Estados y observaciones | |
| Acciones permitidas | |
| Objetivos de los agentes | |
| Función de recompensa | |
| Algoritmo seleccionado | |
| Condiciones iniciales | |
| Condiciones de finalización | |
| Hiperparámetros | |
| Métricas de evaluación | |
| Mecanismo de visualización | |

### 5.3. Generación del código mediante un LLM
Construid vuestro propio prompt para solicitar la implementación del sistema.

## 6. Experimentación, validación y análisis crítico
No basta con comprobar que el código funciona. Es necesario determinar experimentalmente si realmente se está produciendo aprendizaje.

### 6.1. Diseño de experimentos
Seleccionad al menos dos variables del entrenamiento y analizad su influencia sobre el comportamiento del agente.

| Variable | Posibles modificaciones |
|---|---|
| Número de episodios | Aumentar o reducir el entrenamiento. |
| Número de pasos | Modificar la duración o presupuesto de interacciones. |
| Función de recompensa | Modificar recompensas y penalizaciones. |
| Learning rate | Modificar la velocidad de actualización del conocimiento. |
| Factor de descuento | Modificar la importancia de las recompensas futuras. |
| Exploración | Modificar el grado de exploración del agente. |
| Estado inicial | Modificar las condiciones iniciales del entorno. |
| Complejidad del entorno | Introducir obstáculos o restricciones. |
| Número de agentes | Aumentar o reducir la población. |
| Disponibilidad de recursos | Modificar la cantidad de alimento, energía o recursos. |

Seleccionad únicamente las variables aplicables al algoritmo y entorno implementados.
Antes de ejecutar cada experimento, formulad una hipótesis sobre el resultado esperado.

### 6.2. Registro de experimentos
| Experimento | Variable modificada | Hipótesis inicial | Resultado obtenido | Interpretación |
|---|---|---|---|---|
| Experimento 1 | | | | |
| Experimento 2 | | | | |
| Experimento 3 (opcional) | | | | |

Siempre que sea posible, modifica una única variable por experimento y mantened constantes las restantes.

### 6.3. Evaluación del aprendizaje
Comparad el comportamiento del agente en tres situaciones:

1. Antes del entrenamiento, utilizando una política aleatoria.
2. Durante el entrenamiento.
3. Después del entrenamiento, utilizando la política aprendida sin actualizar sus parámetros.

Utilizad métricas adecuadas para vuestro problema.

| Métrica | Agente aleatorio | Agente entrenado |
|---|---|---|
| Recompensa media | | |
| Tasa de éxito | | |
| Número medio de pasos | | |
| Número de errores o colisiones | | |
| Tiempo de supervivencia | | |
| Recursos consumidos | | |
| Otras métricas específicas | | |

No todas las métricas son aplicables a todos los problemas.

Realizad la evaluación sobre varios episodios y, si el tiempo lo permite, repetid el entrenamiento utilizando diferentes semillas aleatorias.

Si modificáis la función de recompensa, utilizad además una métrica de evaluación común que permita comparar objetivamente los resultados de ambos experimentos.

### 6.4. Preguntas de reflexión

1. ¿Qué evidencias permiten afirmar que el agente ha aprendido?
2. ¿Qué ha aprendido exactamente?
3. ¿Dónde se almacena ese conocimiento?
4. ¿Cómo evoluciona el comportamiento durante el entrenamiento?
5. ¿Ha aprendido la estrategia deseada o simplemente a maximizar la recompensa?
6. ¿Han aparecido comportamientos inesperados?
7. ¿Puede el agente explotar errores del entorno o de la función de recompensa?
8. ¿Qué sucede si se modifican las condiciones del entorno una vez entrenado?
9. ¿Generaliza el agente su conocimiento a situaciones nuevas?
10. ¿Qué limitaciones presenta el algoritmo seleccionado?
11. ¿Sería más eficiente utilizar un algoritmo convencional?
12. ¿Qué errores conceptuales o de implementación ha cometido el LLM?
13. ¿Qué decisiones habéis tenido que corregir manualmente?
14. ¿Qué mejoras introduciríais para abordar un problema real de mayor complejidad?







## 8. Recursos y referencias

### 8.1. Fundamentos y documentación

- [Reinforcement Learning: An Introduction — Sutton y Barto](http://incompleteideas.net/book/the-book-2nd.html)
- [OpenAI Spinning Up](https://spinningup.openai.com/)
- [Hugging Face Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course/)
- [Google Scholar](https://scholar.google.com/)
- [arXiv](https://arxiv.org/)

### 8.2. Publicaciones científicas

- Kaelbling, L. P., Littman, M. L. y Moore, A. W. (1996). [Reinforcement Learning: A Survey](https://doi.org/10.1613/jair.301).
- Watkins, C. J. C. H. y Dayan, P. (1992). [Q-Learning](https://doi.org/10.1007/BF00992698).
- Williams, R. J. (1992). [Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning](https://doi.org/10.1007/BF00992696).
- Mnih, V. et al. (2015). [Human-Level Control Through Deep Reinforcement Learning](https://doi.org/10.1038/nature14236).
- Arulkumaran, K. et al. (2017). [Deep Reinforcement Learning: A Brief Survey](https://arxiv.org/abs/1708.05866).
- Schulman, J. et al. (2017). [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).
- Haarnoja, T. et al. (2018). [Soft Actor-Critic](https://arxiv.org/abs/1801.01290).
- Lowe, R. et al. (2017). [Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments](https://arxiv.org/abs/1706.02275).
- Levine, S. et al. (2020). [Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems](https://arxiv.org/abs/2005.01643).
- Moerland, T. M. et al. (2023). [Model-Based Reinforcement Learning: A Survey](https://arxiv.org/abs/2006.16712).
- Gronauer, S. y Diepold, K. (2022). [Multi-Agent Deep Reinforcement Learning: A Survey](https://doi.org/10.1007/s10462-021-09996-w).
- Christiano, P. et al. (2017). [Deep Reinforcement Learning from Human Preferences](https://arxiv.org/abs/1706.03741).

### 8.3. Herramientas de desarrollo

| Herramienta | Aplicación |
|---|---|
| [Google Colab](https://colab.research.google.com/) | Ejecución de notebooks Python. |
| [NumPy](https://numpy.org/) | Cálculo numérico y algoritmos tabulares. |
| [Matplotlib](https://matplotlib.org/) | Visualización de resultados y animaciones. |
| [Gymnasium](https://gymnasium.farama.org/) | Entornos de aprendizaje por refuerzo. |
| [Stable-Baselines3](https://stable-baselines3.readthedocs.io/) | Implementaciones de algoritmos de RL. |
| [PettingZoo](https://pettingzoo.farama.org/) | Entornos multiagente. |
| [Mesa](https://mesa.readthedocs.io/) | Simulación basada en agentes. |
| [NetLogo](https://ccl.northwestern.edu/netlogo/) | Simulación de sistemas complejos. |
| [PyTorch](https://pytorch.org/) | Implementación de redes neuronales. |

### 8.4. Ejemplos y tutoriales

- [Catálogo de entornos de Gymnasium](https://gymnasium.farama.org/environments/)
- [Ejemplos de Stable-Baselines3](https://stable-baselines3.readthedocs.io/en/master/guide/examples.html)
- [Tutorial de Deep Q-Learning con PyTorch](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html)
- [Wolf Sheep Predation — NetLogo](https://ccl.netlogo.org/netlogo/models/WolfSheepPredation)

