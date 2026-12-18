# Manuel_Alvarez_Sanchez_P101
Este notebook contiene una implementación en Python para calcular el **promedio local** de cada elemento de una matriz numérica utilizando a sus vecinos adyacentes (horizontales y verticales).

Para simplificar el cálculo en los bordes de la matriz y evitar casos especiales, se implementa la técnica de **centinelas** (rellenar los bordes con `None`).

---

## Componentes del Proyecto

### 1. Generación de Matrices
* **`make_constant_matrix(rows, cols, value)`**: Crea una matriz de dimensiones dadas inicializada con un valor constante.
* **`make_random_matrix(rows, cols)`**: Crea una matriz con valores flotantes aleatorios entre `0.0` y `1.0`.

### 2. Procesamiento e Infraestructura de Centinelas
* **`print_matrix(matrix)`**: Función auxiliar para imprimir las matrices fila por fila de forma legible.
* **`with_sentinels(matrix)`**: Rodea la matriz original con un borde exterior lleno de valores `None` (centinelas).
* **`get_neig(matrix)`**: Extrae los vecinos que son 5 elementos (el elemento central, su vecino izquierdo, derecho, superior e inferior) para cada celda de la matriz original.

### 3. Algoritmo de Promedios (Suavizado)
* **`avg_process(elements)`**: Calcula el promedio aritmético ignorando los valores `None` (centinelas) y redondeando el resultado a 2 decimales.
* **`avg_list(neig_list)`**: Aplica el procesamiento de promedio a cada vecindario dentro de una fila.
* **`average_matrix(matrix)`**: Función principal que coordina todo el proceso (aplica centinelas, obtiene vecinos y calcula el promedio final de la matriz).
