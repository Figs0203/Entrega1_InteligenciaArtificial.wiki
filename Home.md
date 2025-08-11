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
