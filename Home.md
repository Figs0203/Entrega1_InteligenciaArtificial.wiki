# Descripción del problema – Agente de búsqueda para un repartidor en Medellín

En este proyecto se modela el trabajo de un repartidor que debe desplazarse entre diferentes barrios de la ciudad de **Medellín** para realizar entregas.  
La ciudad se representa como un **grafo**, donde:

- **Nodos** → Cada nodo corresponde a un **barrio de Medellín**.
- **Aristas** → Cada arista representa una **calle o vía transitable** que conecta dos barrios.
- **Peso de las aristas** → El peso (o costo) puede representar la **distancia real** entre barrios o el **tiempo estimado** de desplazamiento.

---

## Objetivo

El objetivo del agente es **encontrar la ruta más corta** entre un barrio de origen y un barrio de destino, evitando calles bloqueadas o inaccesibles.

---

## Modelo del problema en términos de búsqueda

Este problema se enmarca en el contexto de **búsqueda en espacios de estados**, donde:

- **Estado inicial** → Barrio en el que se encuentra el repartidor al comenzar.
- **Acciones** → Movimientos posibles hacia barrios vecinos conectados por calles transitables.
- **Estado meta** → Barrio de destino donde se debe realizar la entrega.
- **Modelo de transición** → Moverse por una calle lleva al repartidor a un nuevo barrio.
- **Costo de acción** → Distancia o tiempo requerido para recorrer una calle específica.

---

## Propósito del agente de búsqueda

Este agente permitirá **comparar el rendimiento** entre:

- **Algoritmos de búsqueda ciega** → Ej. *Breadth-First Search (BFS)*.
- **Algoritmos de búsqueda informada** → Ej. *A*** con heurística de distancia.

Se evaluará cada algoritmo en términos de:

- **Completitud** → ¿Encuentra siempre una solución si existe?
- **Optimalidad** → ¿La solución encontrada es la mejor posible?
- **Complejidad temporal** → ¿Cuánto tiempo puede tardar?
- **Complejidad en memoria** → ¿Cuánta memoria utiliza?

---

## Extensión futura del proyecto

En fases posteriores, este mismo contexto se ampliará para incluir un **algoritmo genético** que optimice el orden de entrega de múltiples pedidos en la ciudad.  
Sin embargo, en esta primera etapa nos enfocaremos **únicamente** en el cálculo de la ruta más corta para una entrega individual.

---

# Paso 2 – Justificación del algoritmo

Para resolver este problema, se han considerado y analizado dos algoritmos principales:

---

## **1. Breadth-First Search (BFS)** – Búsqueda ciega
- **Completitud**: Garantiza encontrar una solución si existe, ya que explora todos los nodos nivel por nivel.  
- **Optimalidad**: Encuentra la ruta más corta únicamente si todas las aristas tienen el mismo costo.  
- **Complejidad en memoria**: Alta, ya que debe almacenar todos los nodos en la frontera de exploración (*O(b^d)*, donde *b* es el factor de ramificación y *d* la profundidad de la solución).  
- **Complejidad temporal**: Alta para grafos grandes (*O(b^d)*), ya que explora indiscriminadamente.  
- **Ventaja**: Sencillo de implementar y útil para validación inicial del problema.  
- **Desventaja**: Ineficiente cuando el grafo es grande o los costos de las aristas varían.

---

## **2. A* Search** – Búsqueda informada
- **Completitud**: Garantiza encontrar una solución si existe y si la heurística es admisible (no sobreestima el costo real).  
- **Optimalidad**: Encuentra la ruta óptima si la heurística es admisible y consistente.  
- **Complejidad en memoria**: Alta, ya que mantiene todos los nodos generados en memoria (*O(b^d)* en el peor caso).  
- **Complejidad temporal**: Generalmente más eficiente que BFS, ya que guía la exploración usando la heurística (*O(b^d)* en el peor caso, pero con poda significativa en grafos grandes).  
- **Ventaja**: Menor exploración innecesaria y mejor rendimiento en la práctica.  
- **Desventaja**: Requiere definir una heurística adecuada.  

**Heurística propuesta**: Distancia en línea recta (*distancia euclidiana*) o número de calles mínimas entre dos barrios (*distancia Manhattan* en grafo cuadriculado).

---

## **Algoritmo elegido**

Se utilizará **A\*** como algoritmo principal para el agente de búsqueda, debido a que:
- Es **completo** y **óptimo** si la heurística es correcta.  
- Reduce la exploración innecesaria en comparación con BFS.  
- Permite incorporar información realista como distancias o tiempos estimados entre barrios.  

**BFS** se implementará también como algoritmo de referencia para comparar:
- Número de nodos explorados.
- Tiempo de ejecución.
- Longitud de la ruta obtenida.

---

# Paso 3 – Definición del espacio de estados

A continuación, se describe la estructura del problema en términos de **espacio de estados** para el agente de búsqueda del repartidor en Medellín.

---

## **States (Estados)**
Un **estado** representa la ubicación actual del repartidor en un barrio específico de Medellín.  
Formalmente, un estado se puede representar como:

Estado = { barrio_actual }

Ejemplo:

Estado = { "Laureles" }

---

## **Actions (Acciones)**
Las **acciones** posibles desde un estado corresponden a los movimientos hacia barrios vecinos conectados por calles transitables.

Ejemplo de acciones desde el barrio `"Laureles"`:

Acciones = { ir_a("Estadio"), ir_a("Belén"), ir_a("San Joaquín") }

---

## **Result (Modelo de transición)**
El **modelo de transición** define el cambio de estado al ejecutar una acción.  
Si el repartidor está en `barrio_actual` y toma la acción `ir_a(barrio_vecino)`, el nuevo estado será:

nuevo_estado = { barrio_vecino }

Ejemplo:

Ejemplo:
Estado actual: { "Laureles" }
Acción: ir_a("Estadio")
Nuevo estado: { "Estadio" }

---

## **Action cost (Costo de acción)**
El **costo** de cada acción puede representarse como:

- **Distancia física** entre barrios (en kilómetros).
- **Tiempo estimado** de desplazamiento (en minutos), considerando tráfico y condiciones de la vía.

Formalmente:

costo( ir_a(barrio_vecino) ) = distancia(barrio_actual, barrio_vecino)
o tiempo(barrio_actual, barrio_vecino)


Ejemplo:

costo( ir_a("Estadio") ) = 1.2 km
costo( ir_a("Belén") ) = 2.5 km

---

## **Representación gráfica del espacio de estados**

El grafo del problema podría representarse así (ejemplo simplificado):
```
   [Robledo]
       |
  2 km |
       |
[San Cristóbal]---3 km---[Laureles]---1.2 km---[Estadio]
       |
2.5 km |
       |
    [Belén]
```

Cada nodo es un **barrio** y cada arista indica la **distancia o tiempo** entre ellos.

---

## **Pseudocódigo de transición**
```pseudo
funcion transicion(estado_actual, accion):
    si accion en vecinos(estado_actual):
        return accion.destino
    si no:
        return estado_actual  // acción inválida
```

---

# Paso 4 – Diseño de la heurística

Para este problema utilizaremos el algoritmo **A\***, el cual requiere una **función heurística** `h(n)` que estime el costo mínimo desde el nodo actual `n` hasta el nodo objetivo.

---

## **Definición matemática**

Sea:
- `n` = nodo actual (barrio actual del repartidor)
- `meta` = nodo objetivo (barrio destino)
- `h(n)` = estimación del costo mínimo desde `n` hasta `meta`

La heurística propuesta es la **distancia en línea recta** entre los barrios, calculada con la fórmula de distancia euclidiana:

h(n) = √( (xₙ - xₘₑₜₐ)² + (yₙ - yₘₑₜₐ)² )

Donde:
- `(x_n, y_n)` = coordenadas del barrio actual `n`
- `(x_meta, y_meta)` = coordenadas del barrio destino

En caso de trabajar con un mapa cuadriculado o sin coordenadas reales, puede emplearse la **distancia Manhattan**:

h(n) = |xₙ - xₘₑₜₐ| + |yₙ - yₘₑₜₐ|

---

## **Origen de la heurística**

La distancia en línea recta surge del supuesto de que, en el mejor de los casos, el repartidor podría ir directamente desde el barrio actual hasta el barrio destino sin obstáculos ni desvíos.  
Esto proporciona una estimación optimista del costo real, lo que es clave para mantener la admisibilidad en A\*.

---

## **Propiedades de la heurística**

- **Admisible** 
  La heurística nunca sobreestima el costo real, ya que la distancia en línea recta siempre es menor o igual que cualquier camino posible en el grafo de calles.

- **Consistente** 
  Cumple la desigualdad triangular: para cualquier nodo `n` y vecino `n'`:
h(n) ≤ costo(n, n') + h(n')
  Esto asegura que el valor de `f(n)` en A\* nunca disminuya, lo que permite no reabrir nodos ya visitados.

---

## **Conclusión**

Se utilizará la **distancia euclidiana** como heurística principal para A\*, y la **distancia Manhattan** como alternativa en casos donde la representación del mapa sea en cuadrícula.  
Ambas garantizan que el algoritmo A\* sea **completo** y **óptimo** en este contexto.

# Paso 6 – Presentación de resultados

## Para A*

El camino encontrado: Robledo -> Laureles -> Estadio

El número de nodos explorados: 7, los cuales son:

- Robledo
- Laureles
- Doce de Octubre
- San Cristóbal
- Centro
- Belén
- Estadio

Tiempo de ejecución: 0.002020 segundos

## Para BFS

El camino encontrado: Robledo -> Laureles -> Estadio

El número de nodos explorados: 7, los cuales son 

- Robledo
- Laureles
- Doce de Octubre
- San Cristóbal
- Centro
- Belén
- Estadio

Tiempo de ejecución: 0.000429 segundos