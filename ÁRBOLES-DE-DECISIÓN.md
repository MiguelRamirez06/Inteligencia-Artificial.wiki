# ÁRBOLES DE DECISIÓN

Un árbol de decisión (decision tree) es un algoritmo de aprendizaje supervisado no paramétrico, que se utiliza tanto para tareas de clasificación como de regresión. Tiene una estructura jerárquica, de árbol, que consta de un nodo raíz, ramas, nodos internos y nodos de hoja.

Un decision tree comienza con un nodo raíz, que no tiene ramas entrantes. Las ramas salientes del nodo raíz alimentan los nodos internos, también conocidos como nodos de decisión.

Según las características disponibles, ambos tipos de nodos realizan evaluaciones para formar subconjuntos homogéneos, que se indican mediante nodos de hoja o nodos terminales. Los nodos de hoja representan todos los resultados posibles dentro del conjunto de datos.

![Árbol de decisión](:/a2778492f805440c9c3914a4513ea6b7)

El aprendizaje de un árbol de decisión emplea una estrategia de divide y vencerás realizando una búsqueda codiciosa para identificar los puntos de división óptimos dentro de un árbol. Este proceso de división se repite de forma descendente y recursiva hasta que todos o la mayoría de los registros se clasificaron con etiquetas de clase específicas.

## Tipos de árboles de decisión
- **ID3:** A Ross Quinlan se le atribuye el desarrollo de ID3, que es la abreviatura de "Iterative Dichotomiser 3". Este algoritmo aprovecha la entropía y la ganancia de información como métricas para evaluar las divisiones de los candidatos.
- **C4.5:** Este algoritmo se considera una iteración posterior de ID3, que también fue desarrollado por Quinlan. Puede utilizar la ganancia de información o los ratios de ganancia para evaluar los puntos de división dentro de los árboles de decisión.
- **CART:** El término CART es una abreviatura de "árboles de clasificación y regresión" y fue introducido por Leo Breiman. Este algoritmo suele utilizar la impureza de Gini para identificar el atributo ideal para dividir. La impureza de Gini mide la frecuencia con la que se clasifica erróneamente un atributo elegido al azar. Al evaluar utilizando la impureza de Gini, un valor más bajo es más ideal.

## ¿Cómo elegir el mejor atributo en cada nodo?
Aunque hay múltiples formas de seleccionar el mejor atributo en cada nodo, dos métodos, la ganancia de información y la impureza de Gini, actúan como criterio de división popular para los modelos de árbol de decisión. Ayudan a evaluar la calidad de cada condición de prueba y lo bien que podrá clasificar las muestras en una clase.

### Entropía y ganancia de información
Es difícil explicar la ganancia de información sin hablar primero de la entropía. La entropía es un concepto que se deriva de la teoría de la información, que mide la impureza de los valores de muestra. Se define con la siguiente fórmula, donde:

$$
\text{Entropy}(S) = -\sum_{c \in C} p(c) \log_2 p(c)
$$

- ***S*** representa el conjunto de datos en el que se calcula la entropía 
- ***c*** representa las clases en el conjunto, S
- ***p(c)*** representa la proporción de puntos de datos que pertenecen a la clase c con respecto al número total de puntos de datos del conjunto, S

Los valores de entropía pueden estar entre 0 y 1. Si todas las muestras del conjunto de datos, S, pertenecen a una clase, entonces la entropía será igual a cero. Si la mitad de las muestras se clasifican en una clase y la otra mitad en otra clase, la entropía alcanzará su nivel más alto, 1. Para seleccionar la mejor característica para dividir y encontrar el decision tree óptimo, se debe emplear el atributo con la menor cantidad de entropía.

La ganancia de información representa la diferencia de entropía antes y luego de una división en un atributo determinado. El atributo con la mayor ganancia de información producirá la mejor división, ya que es el que hace el mejor trabajo al clasificar los datos de entrenamiento según su clasificación objetivo.

### Impureza de Gini
La impureza de Gini es la probabilidad de clasificar incorrectamente un punto de datos aleatorio en el conjunto de datos si se etiquetara en función de la distribución de clases del conjunto de datos. Similar a la entropía, si se establece, S, es pura, es decir, perteneciente a una clase), entonces, su impureza es cero.

$$
\text{Gini Impurity} = 1 - \sum_i (p_i)^2
$$

## Ventajas y desventajas de los árboles de decisión

### Ventajas
- **Fácil de interpretar.** La lógica booleana y las representaciones visuales de los árboles de decisión facilitan su comprensión y consumo. La naturaleza jerárquica de un árbol de decisión también hace que sea fácil ver qué atributos son los más importantes, lo que no siempre está claro con otros algoritmos, como las redes neuronales.
- **Requiere poca o ninguna preparación de datos.** Los árboles de decisión tienen una serie de características que los hacen más flexibles que otros clasificadores. Puede manejar varios tipos de datos, es decir, valores discretos o continuos, y los valores continuos se pueden convertir en valores categóricos mediante el uso de umbrales. Además, también puede manejar valores con valores faltantes, lo que puede ser problemático para otros clasificadores, como Naïve Bayes.
- **Más flexibles.** Los árboles de decisión pueden utilizarse tanto para tareas de clasificación como de regresión, lo que los hace más flexibles que otros algoritmos. También es insensible a las relaciones subyacentes entre atributos; esto significa que si dos variables están muy correlacionadas, el algoritmo sólo elegirá una de las características para dividir.

### Desventajas
- **Propensos al sobreajuste.** Los árboles de decisión complejos tienden a sobreajustarse y no se generalizan bien a los nuevos datos. Este escenario se puede evitar mediante los procesos de poda previa o posterior a la poda. La poda previa detiene el crecimiento de los árboles cuando no hay datos suficientes, mientras que la poda elimina los subárboles con datos inadecuados tras la construcción del árbol.
-  **Estimadores de alta varianza.** Pequeñas variaciones dentro de los datos pueden producir un árbol de decisión muy diferente. El bagging, o el promedio de estimaciones, puede ser un método para reducir la varianza de árboles de decisión. Sin embargo, este enfoque es limitado, ya que puede conducir a predictores altamente correlacionados.
- **Más costosos.** Dado que los árboles de decisión adoptan un enfoque de búsqueda codicioso durante la construcción, su entrenamiento puede resultar más costoso en comparación con otros algoritmos.

Fuente: [ibm.com](https://www.ibm.com/mx-es/think/topics/decision-trees)

***

## Ejemplo básico en Python
```python
from sklearn.tree import DecisionTreeClassifier, plot_tree
import matplotlib.pyplot as plt
import numpy as np

# Datos de ejemplo
X = np.array([[16], [20], [13], [45], [10], [18]])
y = np.array([0, 1, 0, 1, 0, 1])

# Crear el modelo
model = DecisionTreeClassifier()

# Entrenar el modelo
model.fit(X, y)

# Hacer una predicción
prediction = model.predict([[17]])
print("¿Puede votar una persona de 17 años?", "Sí" if prediction[0] == 1 else "No")

# Dibujar el árbol
plt.figure(figsize=(10, 6))
plot_tree(model, filled=True, feature_names=["Edad"], class_names=["No puede votar", "Puede votar"])
plt.show()
```

- **X** son nuestros datos de entrada (edades).
- **y** son las respuestas correctas (0 = No puede votar, 1 = Puede votar).
- Creamos el modelo de árbol de decisión (DecisionTreeClassifier).
- Entrenamos el modelo con **.fit(X, y)**.
- Luego usamos **.predict()** para predecir un nuevo caso.

### ¿Qué resultado da este ejemplo?
- Una persona de 17 años probablemente no pueda votar (según el entrenamiento, depende de los datos).