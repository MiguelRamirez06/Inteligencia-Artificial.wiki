# EJERCICIO 2. TABLERO DE AJEDREZ 2

Dado un tablero de 8x8, encontrar la forma de que la ficha del caballo en el ajedrez pase por todas las casillas del tablero.

| ⬜1 | ⬛48 | ⬜31 | ⬛50 | ⬜33 | ⬛16 | ⬜63 | ⬛18 |
|-----|-----|-----|-----|-----|-----|-----|-----|
| ⬛30 | ⬜51 | ⬛46 | ⬜3  | ⬛62 | ⬜19 | ⬛14 | ⬜35 |
| ⬜47 | ⬛2  | ⬜49 | ⬛32 | ⬜15 | ⬛34 | ⬜17 | ⬛64 |
| ⬛52 | ⬜29 | ⬛4  | ⬜45 | ⬛20 | ⬜61 | ⬛36 | ⬜13 |
| ⬜5  | ⬛44 | ⬜25 | ⬛56 | ⬜9  | ⬛40 | ⬜21 | ⬛60 |
| ⬛28 | ⬜53 | ⬛8  | ⬜41 | ⬛24 | ⬜57 | ⬛12 | ⬜37 |
| ⬜43 | ⬛6  | ⬜55 | ⬛26 | ⬜39 | ⬛10 | ⬜59 | ⬛22 |
| ⬛54 | ⬜27 | ⬛42 | ⬜7  | ⬛58 | ⬜23 | ⬛38 | ⬜11 |


Dividiendo el problema en problemas más pequeños es una forma de encontrar la solución al problema inicial. En este caso, se pretende encontrar la solución reduciendo el tablero en un 4x4.


| ⬜1 | ⬛6 | ⬜13 | ⬛  |
|------|------|------|------|
| ⬛12 | ⬜9  | ⬛4  | ⬜7  |
| ⬜5  | ⬛2  | ⬜11 | ⬛17 |
| ⬛10 | ⬜15 | ⬛8  | ⬜3  |