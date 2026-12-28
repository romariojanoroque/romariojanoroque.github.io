# Resumen Completo: Teoría de Grafos, Árboles y Algoritmos de Enrutamiento

Este documento sintetiza los conceptos fundamentales de teoría de grafos y árboles (basados en **MIT 6.006** y **MIT 6.042J**), las demostraciones completas de los 6 problemas resueltos en clase y la arquitectura para el proyecto de motor de rutas dinámicas en Python para tu CV.

---

## 1. Conceptos Fundamentales: Árboles, Grafos y Prioridades

* **Árboles vs. Grafos:** Un **árbol** es un grafo conexo y acíclico (sin ciclos), donde siempre se cumple que $|E| = |V| - 1$. En algoritmos (MIT 6.006), los árboles se usan como estructuras jerárquicas rápidas para gestionar prioridades (*Binary Heaps*) o indexar coordenadas GPS (*KD-Trees*), mientras que los **grafos** modelan redes flexibles como mapas viales.
* **La utilidad real en computación:** Las computadoras carecen de sentido espacial. Los grafos les brindan un mapa lógico mediante conexiones, permitiendo ejecutar algoritmos como **Dijkstra** (algoritmo *Greedy* que elige en cada paso el camino más corto acumulado sin retroceder) y simular tráfico dinámico alterando el peso de las aristas en tiempo real.
* **Greedy vs. Emparejamiento Estable:**
  * **Greedy (Voraz):** Toma la mejor decisión inmediata y nunca cambia de opinión (ej. Dijkstra, Kruskal/Prim para Árboles de Expansión Mínima).
  * **Stable Marriage (Gale-Shapley):** Permite compromisos temporales que pueden romperse si aparece una mejor opción según las listas de preferencia, garantizando que al final no existan *parejas rebeldes*.

---

## 2. Teoremas Clave de Clase (MIT 6.042J - Lecciones 7 y 8)

### Lección 7: Problemas de Emparejamiento (*Matching Problems*)
1. **Terminación (Teorema 1):** El algoritmo de emparejamiento (*TMA*) termina en un máximo de $N^2 + 1$ días (demostrado por contradicción al contar nombres tachados).
2. **Lema Invariante:** Si una mujer rechaza a un hombre, siempre mantendrá a partir de ese momento un pretendiente que prefiere más que al rechazado (demostrado por inducción).
3. **Emparejamiento Perfecto (Teorema 2):** Al terminar el algoritmo, nadie queda soltero.
4. **Estabilidad (Teorema 3):** El resultado nunca contiene parejas rebeldes.
5. **Optimalidad (Teorema 4):** El algoritmo es óptimo para el grupo que propone y pesimista para el grupo que recibe.
6. **Teorema de Hall:** En un grafo bipartito sin preferencias, existe un emparejamiento que cubre a todo un grupo $L$ si y solo si para todo subconjunto $S \subseteq L$ se cumple que $|N(S)| \ge |S|$ (ausencia de cuellos de botella).

### Lección 8: Conectividad y Árboles de Expansión Mínima (*MST*)
1. **Conectividad y Cortes:** Un grafo es $k$-conexo por aristas si sigue conectado al eliminar menos de $k$ aristas, lo cual exige que todo vértice tenga grado $\deg(v) \ge k$.
2. **Propiedades Equivalentes de un Árbol:** Conexo y acíclico $\iff$ conexo con $|E| = |V| - 1$ $\iff$ existe un único camino simple entre cualquier par de vértices.
3. **Correctitud del Algoritmo Voraz (MST):** Agregar siempre la arista de menor peso que no forme un ciclo produce un Árbol de Expansión Mínima óptimo (demostrado mediante inducción y el argumento de intercambio).

---

## 3. Soluciones y Demostraciones de los 6 Ejercicios

| Problema | Resultado / Enunciado | Demostración e Idea Clave |
| :--- | :--- | :--- |
| **1. Unión de dos Matchings** | $G' = (V, M_1 \cup M_2)$ siempre es **bipartito**. | Cada vértice tiene como máximo una arista de $M_1$ y una de $M_2$, por lo que $\deg_{G'}(v) \le 2$. Cada componente conexa es un vértice aislado, un camino simple o un ciclo simple. En todo ciclo las aristas se alternan estrictamente entre $M_1$ y $M_2$, obligando a que su longitud sea par. Al no haber ciclos impares, $G'$ es bipartito. |
| **2. Lema del Apretón de Manos** | **(a)** $2|E| = \sum_{v \in V} d_v$<br>**(b)** 111 alumnos con 17 saludos es **falso**.<br>**(c)** Aristas en $K_n$: $\frac{n(n-1)}{2}$. | **(a)** Doble conteo: cada arista tiene 2 extremos ($2|E|$), igual a sumar los grados de todos los vértices.<br>**(b)** $111 \times 17 = 1887$, lo que daría $|E| = 943.5$ aristas (imposible, $|E|$ debe ser entero).<br>**(c)** Cada uno de los $n$ vértices tiene grado $n - 1$, por lo que $2|E| = n(n - 1)$. |
| **3. Isomorfismo de Grafos** | **(a)** Se preservan: **1, 3 y 4** (la 2 no, depende solo del nombre).<br>**(b)** **$G_1$ y $G_3$ son isomorfos**. | Se descarta $G_4$ por tener vértices de grado $4$ (mientras $G_1, G_2, G_3$ son 3-regulares). Se descarta $G_2$ por contener ciclos de longitud $4$ (`1-2-7-6-1`). $G_1$ y $G_3$ son dos representaciones del Grafo de Petersen (ciclo mínimo de longitud $5$). |
| **4. Contraejemplo de Coloración** | La afirmación es **falsa** si el grafo no es conexo ($k = 2$). | **Contraejemplo ($k=2$):** Un triángulo cerrado $K_3$ (obliga a usar $3$ colores) junto con un vértice aislado de grado $0$. La inducción falla porque al eliminar el vértice de grado $0$ no se reduce el grado de ningún vecino. |
| **5. Emparejamiento Estable** | Es **falso** que existan preferencias donde *todo* emparejamiento sea estable ($n \ge 3$). | **Caso 1:** Si dos chicos tienen la misma opción #1, emparejar a esa chica con el que menos prefiere crea una pareja rebelde.<br>**Caso 2:** Si todos tienen distinta opción #1, rotar las parejas deja a todos los chicos deseando su #1 y en al menos una de las rotaciones una chica aceptará el cambio. |
| **6. Unión de Dos Caminos** | **(a)** Siempre es **4-coloreable**.<br>**(b)** Si el segundo camino alterna impares y pares, es **2-coloreable**. | **(a)** Se asignan $2$ etiquetas alternadas del Camino 1 (`1, 2`) y $2$ del Camino 2 (`rojo, azul`), formando $2 \times 2 = 4$ pares únicos por vértice.<br>**(b)** Pintar índices impares de azul y pares de rojo funciona para ambos caminos porque los saltos $(1, a_1, 3, a_2, \dots)$ nunca conectan nodos de la misma paridad. |

