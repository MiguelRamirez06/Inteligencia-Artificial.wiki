# PROBLEMAS DE ALGORITMOS

## PROBLEMA 1
Se tienen tres monjes y tres caníbales de un lado del rio, existe una lancha que puede trasportar dos personas, se pretende pasar del otro lado cada integrante. El requisito es que no puede haber más caníbales de un lado que de otro. Cualquiera puede conducir la lancha.

**Solución**
Podemos representar un estado con una tupla:
`(M_left, C_left, Boat_position)`

Donde:
- `M_left`: Número de monjes en la orilla izquierda
- `C_left`: Número de caníbales en la orilla izquierda
- `Boat_position`: 0 si la lancha está en la izquierda, 1 si está en la derecha

Por ejemplo:
- (3, 3, 0)  # Estado inicial: todos en la izquierda
- (0, 0, 1)  # Estado objetivo: todos en la derecha

```python
from queue import PriorityQueue

def es_estado_valido(m, c):
    return (m == 0 or m >= c) and (3 - m == 0 or (3 - m) >= (3 - c))

def generar_movimientos(estado):
    movimientos = []
    m, c, lado = int(estado[0]), int(estado[1]), estado[2]

    direc = -1 if lado == 'L' else 1  # -1: L -> R, 1: R -> L
    nuevo_lado = 'R' if lado == 'L' else 'L'

    # Posibles movimientos de la lancha (hasta 2 personas)
    opciones = [
        (1, 0), (2, 0),  # 1 o 2 monjes
        (0, 1), (0, 2),  # 1 o 2 caníbales
        (1, 1)           # 1 monje y 1 caníbal
    ]

    for dm, dc in opciones:
        nuevo_m = m + direc * dm
        nuevo_c = c + direc * dc

        # Validar si las cantidades están en rango
        if 0 <= nuevo_m <= 3 and 0 <= nuevo_c <= 3:
            if es_estado_valido(nuevo_m, nuevo_c):
                nuevo_estado = f"{nuevo_m}{nuevo_c}{nuevo_lado}"
                movimientos.append(nuevo_estado)

    return movimientos

def heuristica(estado, objetivo):
    m, c, _ = int(estado[0]), int(estado[1]), estado[2]
    return m + c  # personas que faltan por cruzar

def a_estrella(inicial, objetivo):
    cola = PriorityQueue()
    cola.put((0, inicial, [inicial]))
    visitados = set()

    while not cola.empty():
        costo, estado, camino = cola.get()

        if estado == objetivo:
            return camino

        if estado in visitados:
            continue
        visitados.add(estado)

        for nuevo_estado in generar_movimientos(estado):
            if nuevo_estado not in visitados:
                g_n = len(camino)
                h_n = heuristica(nuevo_estado, objetivo)
                f_n = g_n + h_n
                cola.put((f_n, nuevo_estado, camino + [nuevo_estado]))

    return []

# Estados inicial y objetivo
estado_inicial = "33L"
estado_objetivo = "00R"

# Ejecutar A*
solucion = a_estrella(estado_inicial, estado_objetivo)

# Mostrar solución paso a paso
for i, paso in enumerate(solucion):
    print(f"Paso {i}: Monjes Izq={paso[0]}, Caníbales Izq={paso[1]}, Lancha={paso[2]}")
```

Ejemplo de salida exitosa:
1. (3, 3, 0) <- Estado inicial
2. (3, 1, 1) <- cruzan 2 caníbales
3. (3, 2, 0) <- regresa 1 caníbal
4. (3, 0, 1) <- cruzan 2 caníbales
5. (3, 1, 0) <- regresa 1 caníbal
6. (1, 1, 1) <- cruzan 2 monjes
7. (2, 2, 0) <- regresa 1 monje y 1 caníbal
8. (0, 2, 1) <- cruzan 2 monjes
9. (0, 3, 0) <- regresa 1 caníbal
10. (0, 1, 1) <- cruzan 2 caníbales
11. (0, 0, 1) <- Salida exitosa

***

## PROBLEMA 2
Un pastor debe cruzar un río con una barca que solo puede llevarlo a él y a una de las tres cosas: un lobo, una oveja, o una lechuga.
Tiene que llevar las tres cosas al otro lado del río sin que ninguna sea devorada.

Reglas:
- Solo el pastor puede manejar la barca.
- La barca puede llevar al pastor + 1 sola cosa (el lobo, la oveja o la lechuga).
- Si el pastor deja solos al lobo y a la oveja, el lobo se come a la oveja.
- Si deja solos a la oveja y la lechuga, la oveja se come la lechuga.
- Pero el lobo no come la lechuga, y la lechuga no hace nada por sí sola.

**Solución**
```python
from queue import PriorityQueue

def es_estado_valido(estado):
    p, l, o, le = estado
    # Si el pastor no está con la oveja...
    if p != o:
        if o == l:
            return False  # El lobo se come la oveja
        if o == le:
            return False  # La oveja se come la lechuga
    return True

def generar_movimientos(estado_str):
    estado = list(estado_str)
    p, l, o, le = estado
    lado_opuesto = 'R' if p == 'L' else 'L'

    movimientos = []

    posibles = [
        ('solo', None),
        ('lobo', 1),
        ('oveja', 2),
        ('lechuga', 3)
    ]

    for tipo, idx in posibles:
        nuevo_estado = estado.copy()
        nuevo_estado[0] = lado_opuesto  # mover pastor

        if idx is not None and estado[idx] == p:
            nuevo_estado[idx] = lado_opuesto

        nuevo_estado_str = "".join(nuevo_estado)
        if es_estado_valido(nuevo_estado):
            movimientos.append(nuevo_estado_str)

    return movimientos

def heuristica(estado, objetivo):
    return sum(1 for i in range(len(estado)) if estado[i] != objetivo[i])

def a_estrella(inicial, objetivo):
    cola = PriorityQueue()
    cola.put((0, inicial, [inicial]))
    visitados = set()

    while not cola.empty():
        costo, estado, camino = cola.get()

        if estado == objetivo:
            return camino

        if estado in visitados:
            continue
        visitados.add(estado)

        for nuevo_estado in generar_movimientos(estado):
            if nuevo_estado not in visitados:
                g_n = len(camino)
                h_n = heuristica(nuevo_estado, objetivo)
                f_n = g_n + h_n
                cola.put((f_n, nuevo_estado, camino + [nuevo_estado]))

    return []

# Corregimos el estado inicial (4 letras, no 5)
estado_inicial = "LLLL"
estado_objetivo = "RRRR"

solucion = a_estrella(estado_inicial, estado_objetivo)

# Mostrar solución paso a paso
for i, paso in enumerate(solucion):
    print(f"Paso {i}: P:{paso[0]} L:{paso[1]} O:{paso[2]} LE:{paso[3]}")
```

***

## PROBLEMA 3
Se tienen tres ranas rojas a la izquierda y tres ranas rojas a la derecha, se pretende pasar todas las ranas rojas a la derecha y las azules a la izquierda. Existe un espacio vacío entre estas para poder hacer el movimiento. Las reglas son que las ranas solo pueden saltar un espacio o pueden saltar una rana, siempre y cuando después de esa rana exista un espacio libre, además las
ranas no pueden retroceder.
- Desprender el espacio de solución a través de una ramificación.

**Solución:**

```python
from queue import PriorityQueue

def generar_movimientos(estado):
    """
    Genera los posibles movimientos desde un estado dado.
    """
    movimientos = []
    espacio = estado.index("_")

    # Movimiento de una posición (hacia la derecha o izquierda según la rana)
    if espacio > 0 and estado[espacio - 1] == "R":
        nuevo_estado = list(estado)
        nuevo_estado[espacio], nuevo_estado[espacio - 1] = nuevo_estado[espacio - 1], nuevo_estado[espacio]
        movimientos.append("".join(nuevo_estado))

    if espacio < len(estado) - 1 and estado[espacio + 1] == "A":
        nuevo_estado = list(estado)
        nuevo_estado[espacio], nuevo_estado[espacio + 1] = nuevo_estado[espacio + 1], nuevo_estado[espacio]
        movimientos.append("".join(nuevo_estado))

    # Salto sobre una rana
    if espacio > 1 and estado[espacio - 2] == "R" and estado[espacio - 1] != "_":
        nuevo_estado = list(estado)
        nuevo_estado[espacio], nuevo_estado[espacio - 2] = nuevo_estado[espacio - 2], nuevo_estado[espacio]
        movimientos.append("".join(nuevo_estado))

    if espacio < len(estado) - 2 and estado[espacio + 2] == "A" and estado[espacio + 1] != "_":
        nuevo_estado = list(estado)
        nuevo_estado[espacio], nuevo_estado[espacio + 2] = nuevo_estado[espacio + 2], nuevo_estado[espacio]
        movimientos.append("".join(nuevo_estado))

    return movimientos


def heuristica(estado, objetivo):
    """
    Calcula la heurística como la cantidad de ranas fuera de su posición final.
    """
    return sum(1 for i in range(len(estado)) if estado[i] != objetivo[i] and estado[i] != "_")


def a_estrella(inicial, objetivo):
    """
    Algoritmo A* para encontrar la solución más corta.
    """
    cola = PriorityQueue()
    cola.put((0, inicial, [inicial]))  # (costo total, estado actual, camino)
    visitados = set()

    while not cola.empty():
        costo, estado, camino = cola.get()

        if estado == objetivo:
            return camino

        if estado in visitados:
            continue
        visitados.add(estado)

        for nuevo_estado in generar_movimientos(estado):
            if nuevo_estado not in visitados:
                g_n = len(camino)  # Costo real (número de movimientos)
                h_n = heuristica(nuevo_estado, objetivo)  # Estimación de distancia al objetivo
                f_n = g_n + h_n  # Función de evaluación f(n) = g(n) + h(n)
                cola.put((f_n, nuevo_estado, camino + [nuevo_estado]))

    return []


# Estado inicial y objetivo
estado_inicial = "RRR_AAA"
estado_objetivo = "AAA_RRR"

# Ejecutar A* para encontrar la solución
solucion = a_estrella(estado_inicial, estado_objetivo)

# Imprimir el árbol de movimientos
for i, estado in enumerate(solucion):
    print(f"Paso {i}: {estado}")


```

***