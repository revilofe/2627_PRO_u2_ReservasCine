# PRUEBA PRÁCTICA - PROGRAMACIÓN - 2627_PRO_u2_ReservasCine

## [UD2 / RA3] Estructura de control, excepciones y documentación

Lee atentamente cada punto antes de responder. Escribe con bolígrafo azul o
negro.

**Duración:** 180 minutos, incluido el uso del PC.

## Objetivo

**RA3:** Escribir y depurar código, analizando y utilizando las estructuras de
control del lenguaje.

Resolver por escrito los ejercicios del RA3. **No incluye RA3.e**, porque la
integración de las funciones se realiza en el ordenador.

## Aplicación

El programa simula la gestión básica de las reservas de un cine. Permite
reservar y cancelar entradas, consultar la disponibilidad, calcular la
recaudación y procesar solicitudes de reserva.

Pide el programa principal si no te llegó a funcionar correctamente.

## RA3.a — Mensaje de disponibilidad

Supón que tienes acceso a una tupla de mensajes, en el siguiente orden:

```text
0. Aforo completo
1. Últimas entradas disponibles
2. Quedan pocas entradas
3. Disponibilidad normal
```

Implementa la función:

```python
def obtener_mensaje_disponibilidad(disponibles: int) -> int:
    ...
```

Recibe las entradas disponibles. Devolverá la posición en la que se encuentra
el mensaje que se debe mostrar según las entradas disponibles:

- `0` entradas disponibles → posición `0`.
- menos de `5` → posición `1`.
- menos de `15` → posición `2`.
- cualquier otro caso → posición `3`.

## RA3.b — Series completas vendidas

¿Qué es una serie? Son agrupaciones de diez entradas consecutivas. Una serie
completa se representa con la letra —las series van desde la `A` hasta la `L`—
y el sufijo `00`. Por ejemplo: `A00`, `L00`.

```text
A00 corresponde a 00–09.
L00 corresponde a 110–119.
```

Implementa la función:

```python
def obtener_series_completas(ocupadas: int, aforo: int) -> list[str]:
    ...
```

Recibe las entradas ocupadas y el aforo. Devolverá las series que se han
vendido al completo. Por ejemplo:

```python
obtener_series_completas(55, 120)
# ["A00", "B00", "C00", "D00", "E00"]

obtener_series_completas(0, 120)
# []
```

## RA3.h — Excepción propia

Crea una excepción propia llamada `ReferenciaSerieError`. Esta excepción deriva
de `ValueError` y debe incluir un docstring que explique cuándo se utilizará.

## RA3.d — Referencias de serie

¿Qué es una referencia de serie? Son identificadores de una entrada. Tienen el
mismo formato que las series, pero sus números varían desde `00` hasta `09`.
Por ejemplo: `A00`, `B03`.

Implementa la función:

```python
def crear_referencia(entrada: str) -> str:
    ...
```

Recibe una posible referencia de entrada. Devolverá la referencia formateada o
lanzará una excepción con un mensaje.

Los mensajes que se deben proporcionar, respectivamente, si la entrada tiene
un formato erróneo o si la letra o el número no están en rango, son:

```text
La referencia no tiene un formato válido.
La serie debe estar entre A y L y el número entre 0 y 9.
```

Usa control de excepciones para detectar errores y lanza la excepción propia
con el mensaje correspondiente.

Para formatear la referencia debes limpiar los espacios, pasar la letra a
mayúsculas, validar una serie `A–L`, validar un número `0–9` y devolver el
número con dos dígitos.

Ejemplos:

```text
"A7"     → "A07"
" l9 "   → "L09"
"B03"    → "B03"
""       → error de formato
"ABC"    → error de formato
"M03"    → error de serie o número
"A10"    → error de serie o número
"A-1"    → error de serie o número
```

## RA3.f — Tabla de depuración

La función `procesar_solicitudes_reserva()` ya está implementada. Su código es:

```python
def procesar_solicitudes_reserva(
    solicitudes: tuple[int, ...],
    ocupadas: int,
    recaudacion: float,
    aforo: int,
    precio_entrada: float
) -> tuple[int, float]:
    """Procesa un lote de solicitudes de reserva."""
    indice: int = 0

    while True:
        if indice >= len(solicitudes):
            break

        cantidad: int = solicitudes[indice]
        indice += 1

        if cantidad == 0:
            break

        if cantidad < 0:
            continue

        disponibles: int = aforo - ocupadas

        if cantidad > disponibles:
            continue

        ocupadas += cantidad
        recaudacion += cantidad * precio_entrada

    return ocupadas, recaudacion
```

Léela y entiéndela. Luego completa la tabla de seguimiento de la ejecución
suponiendo que se llama con estos argumentos:

```python
solicitudes = (20, -1, 6, 3, 30, 4, 0, 1)
aforo = 60
ocupadas = 0
recaudacion = 0.0
precio_entrada = 7.50
```

Rellena los valores que tiene cada variable al final de la iteración. No tiene
por qué ejecutar todas las iteraciones indicadas en la tabla.

| Iteración          | `indice` |  `cantidad` | `disponibles` | `ocupadas` | `recaudación` |
|--------------------|---------:|------------:|--------------:|-----------:|--------------:|
| 0. Antes del bucle |        0 | No definida |   No definida |          0 |        0,00 € |
| 1                  |          |             |               |            |               |
| 2                  |          |             |               |            |               |
| 3                  |          |             |               |            |               |
| 4                  |          |             |               |            |               |
| 5                  |          |             |               |            |               |
| 6                  |          |             |               |            |               |
| 7                  |          |             |               |            |               |
| 8                  |          |             |               |            |               |
| 9                  |          |             |               |            |               |

Responde también:

1. ¿Qué solicitudes se procesan?
2. ¿Cuáles se ignoran y por qué?
3. ¿Cuál finaliza el bucle?
4. ¿Cuál es el resultado final?
5. ¿El funcionamiento es correcto?

## RA3.i — Aserciones

Crea una función `test_procesar_solicitudes_reserva()` que pruebe la función
`procesar_solicitudes_reserva()`.

Esta función llamará a la función que vas a probar con los mismos argumentos
que utilizaste para el ejercicio de la tabla. Utilizarás la instrucción `assert`
para comprobar que el resultado obtenido es correcto, es decir, que es igual a
`(59, 442.50)`.

Si no es correcto, el mensaje de la aserción deberá indicar el resultado
esperado y el resultado real.

## RA3.c — Programación estructurada

Reescribe la función `procesar_solicitudes_reserva()` con esta firma:

```python
def procesar_solicitudes_reserva(
    solicitudes: tuple[int, ...],
    ocupadas: int,
    recaudacion: float,
    aforo: int,
    precio_entrada: float
) -> tuple[int, float]:
    ...
```

Conserva el comportamiento de la versión inicial.

La función refactorizada debe cumplir los siguientes requisitos:

- sin `while True`;
- sin `break`;
- sin `continue`;
- con una condición o variable centinela;
- con un único `return` al final;
- sin utilizar `input()` ni `print()`.

Al llamar a la función con los siguientes argumentos:

```python
solicitudes = (20, -1, 6, 3, 30, 4, 0, 1)
aforo = 60
ocupadas = 0
recaudacion = 0.0
precio_entrada = 7.50
```

debe devolver `(59, 442.50)`.

## RA3.g — Documentación y comentarios

Teniendo en cuenta la versión de la función ya modificada —si no la tienes,
hazlo sobre la versión que te doy—:

```python
def procesar_solicitudes_reserva(
    solicitudes: tuple[int, ...],
    ocupadas: int,
    recaudacion: float,
    aforo: int,
    precio_entrada: float
) -> tuple[int, float]:
    ...
```

1. Redacta la documentación del docstring en estilo Google. Contempla la
descripción, `Args` y `Returns`. Explica qué ocurre con el cero, los negativos,
las cantidades válidas y las solicitudes que no caben.

2. Añade comentarios junto a esas decisiones sin cambiar el algoritmo.
