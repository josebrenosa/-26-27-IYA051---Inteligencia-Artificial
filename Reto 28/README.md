# Reto 28 - Sistemas Inmunes Artificiales

CSA_Ej01:   
1. El algoritmo clona cada solución “élite” un número igual al tamaño del conjunto seleccionado (len(selected)). Si aumentáramos num_best de 5 a 10 sin cambiar nada más, ¿cómo afectaría esto al equilibrio entre explotación y exploración del algoritmo?
2. En el coddigo la tasa de mutación (mutation_rate) es fija a lo largo de toda la ejecución. Imagina que la mutación fuera adaptativa (alta al inicio y baja al final). ¿Cómo cambiaría esto la dinámica de búsqueda del CSA en comparación con usar una mutación constante como en este ejercicio?

CSA_Ej02:
1. En este algoritmo, un detector se considera válido solo si su afinidad con todos los datos normales es mayor que un umbral (threshold). ¿Qué efecto tendría reducir drásticamente el valor de threshold (por ejemplo, de 0.5 a 0.1) en la capacidad del sistema para detectar anomalías?
2. En la fase de clonación, cada detector genera tantos clones como detectores hay (len(detectors)), y luego todos se mutan con una tasa fija (mutation_rate). ¿Qué consecuencias tendría aumentar la tasa de mutación a valores muy altos (por ejemplo, 1.0 o más) sobre la estabilidad y especialización de los detectores a lo largo de las generaciones?

NSA_Ej01:
1. En este NSA, el parámetro clave es el radio de tolerancia (radius) que determina cuándo un detector reacciona a un dato. ¿Qué aocurriría al aumentar el valor de radius (por ejemplo, de 0.2 a 0.5) tanto en la fase de generación de detectores como en la fase de detección de anomalías?
2. El algoritmo genera detectores de forma aleatoria dentro de un rango grande (bounds = (0,5)), aunque los datos normales solo ocupan el intervalo (0,1). ¿como influye el rango de detectores sobre la eficiencia y la utilidad real de los detectores generados?

NSA_Ej02:
1. En este ejemplo, el rango de los detectores (bounds = (10, 50)) es mucho más amplio que el rango en el que realmente se encuentran las anomalías (30–40). ¿Cómo influye ea la eficiencia del proceso de generación de detectores y a la capacidad del algoritmo para cubrir adecuadamente la región anómala?
2. El radio de detección se ha fijado en un valor relativamente grande (radius = 1.0). ¿Qué pasa al disminuir este valor (por ejemplo, a 0.3) en la sensibilidad del sistema para detectar anomalías, pero también en la probabilidad de generar detectores válidos?

AIN_Ej01:
1. El algoritmo selecciona las “mejores células” midiendo, para cada célula, su distancia mínima a los datos. ¿Cómo influye el valor de num_best (por ejemplo, elegir 5 vs. 15 mejores células) al equilibrio entre diversidad y precisión en la representación de los clusters? 
2. La tasa de mutación (mutation_rate) controla cuánto se desplazan los clones respecto a las mejores células. Si aumentáramos este valor significativamente (por ejemplo, de 0.1 a 0.5), ¿cómo cambiaría la dinámica del algoritmo en términos de exploración del espacio y estabilidad de los clusters emergentes?

AIN_Ej02: 
1. En este algoritmo, siempre se seleccionan las num_best células con mayor valor de fitness, lo que empuja la población hacia las regiones de mayor rendimiento.¿Qué efecto tendría aumentar num_best (por ejemplo, de 5 a 15) en la capacidad del AIN para preservar múltiples óptimos locales en una función como esta, que tiene varios picos? 
2. La tasa de mutación (mutation_rate) controla la amplitud de exploración alrededor de los mejores puntos. Si se disminuye demasiado (por ejemplo, de 0.05 a 0.005), ¿qué consecuencias tendría en la exploración del espacio y en la capacidad de encontrar óptimos locales más pequeños o alejados?

DCA_Ej01: 
1. En este algoritmo, el potencial de activación combina señales benignas, de peligro y de contexto mediante la fórmula: "Activacion=danger+context−benign " y los candidatos se seleccionan según el valor más alto de activación. ¿Qué efecto tendría modificar la ponderación de estas señales (por ejemplo, aumentando la influencia de la señal “benigna” o reduciendo la de “danger”), sobre la capacidad del DCA para identificar regiones prometedoras de la función objetivo? 
2. En cada generación, el algoritmo selecciona los num_best candidatos con mayor activación y luego genera muchas mutaciones alrededor de ellos (tantas como num_best^2). Si se aumentara significativamente num_best (por ejemplo, de 5 a 15), ¿cómo afectaría esto la exploración del espacio y la estabilidad del DCA en la búsqueda del óptimo?

DCA2_Ej02:
1. En este DCA, las señales “benign”, “danger” y “context” se construyen a partir del rango normal (20–25). ¿Qué efecto tendría estrechar o ampliar el rango normal (por ejemplo, cambiarlo a 21–24 o 18–27) sobre el potencial de activación y, en consecuencia, sobre la tasa de falsos positivos y falsos negativos? 
2. El umbral (threshold) determina qué valores de activación se consideran anomalías. Aquí se usa un valor fijo de 0.5. ¿Qué consecuencias tendría modificar este umbral a valores más altos (por ejemplo, 0.8) o más bajos (por ejemplo, 0.2) en la sensibilidad del sistema?
