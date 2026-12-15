# Paso 2: diseño de los casos de prueba

**Hecho por la pareja 2:** Héctor Espinosa Navarro y Pablo Pardo Sánchez. El documento completo, con todas las justificaciones, es [ISO2-2026-GrupoB04-Testing-P1.pdf](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/blob/develop/ISO2-2026-GrupoB04-Testing-P1.pdf). Esta página resume sus diez apartados.

## 1. Pseudocódigo

Las etiquetas D1 a D8 marcan las decisiones que se usan en los apartados 8 y 9.

```text
Estancia(entrada, salida)
  SI entrada = NULO O salida = NULO ENTONCES              // D1 (C1, C2)
    campo ← SI entrada = NULO "entrada" SI NO "salida"    // D2
    LANZAR FechaNulaException(campo)
  SI salida < entrada ENTONCES                            // D3
    LANZAR SalidaAnteriorException

getMinutos()
  DEVOLVER (segundos entre entrada y salida + 59) DIV 60

calcularCoste(estancia)
  minutos ← estancia.getMinutos()
  SI minutos <= 30 ENTONCES DEVOLVER 0,00                 // D4
  díasCompletos ← minutos DIV 1440
  minutosResto  ← minutos MOD 1440
  SI díasCompletos = 0 ENTONCES                           // D5
    cobrables ← minutosResto - 30
  SI NO
    cobrables ← minutosResto
  costeResto ← cobrables × 0,05
  SI costeResto > 20,00 ENTONCES costeResto ← 20,00       // D6
  DEVOLVER díasCompletos × 20,00 + costeResto

parsearFecha(texto)
  SI texto = NULO O texto en blanco ENTONCES              // D7 (C3, C4)
    LANZAR FormatoFechaInvalidoException
  INTENTAR DEVOLVER convertir(texto)
  CAPTURAR error de formato → LANZAR FormatoFechaInvalidoException

pedirFecha(mensaje)
  REPETIR
    línea ← leerLínea()
    SI línea = NULO O línea = "salir" ENTONCES terminar   // D8 (C5, C6)
    INTENTAR DEVOLVER parsearFecha(línea)
    CAPTURAR error de formato → mostrar error y repetir
```

## 2. Unidades de prueba

| Unidad | Clases y métodos | Qué se prueba | Prioridad |
|---|---|---|---|
| UP1 | Constructor de `Estancia`, `getMinutos` y `TarifaEstandar.calcularCoste` | Validación de fechas y cálculo del coste | Alta |
| UP2 | `LectorConsola.parsearFecha` y `leerLinea` | Conversión del texto a fecha | Media |
| UP3 | `ControladorAparcamiento.procesar` y `pedirFecha` (a través de `ejecutar`) | Unión de la interfaz con el dominio | Media |
| UP4 | `PantallaConsola` | Formato de la salida | Baja |

## 3. Variables

El método recibe solo dos fechas. Para que each use y pairwise tengan sentido, la salida se expresa como la entrada más o menos una diferencia Δ, separada en días, minutos y segundos.

| Variable | Qué representa | Decisiones |
|---|---|---|
| E | Fecha de entrada: nula o concreta | D1, D2 |
| R | Relación de la salida: nula, anterior o posterior/igual a la entrada | D1, D2, D3 |
| D | Días completos de Δ | D5 |
| M | Minutos sueltos de Δ (0 a 1439) | D4, D6 |
| SG | Segundos sueltos de Δ (0 a 59) | D4, D5 y D6, por el redondeo |

En UP2 la variable es el texto escrito, en UP3 la línea leída y en UP4 los minutos y el coste.

## 4. Valores de prueba

Técnicas: **CE** = clases de equivalencia, **VL** = valores límite, **CJ** = conjetura de errores. UP1 tiene 4 + 3 + 4 + 12 + 3 = **26 valores**.

| Variable | Valor | Técnica | Motivo |
|---|---|---|---|
| E1 | `null` | CE | Clase inválida |
| E2 | 24/11/2026 10:00 | CE | Representante de la clase válida |
| E3 | 31/12/2026 23:50 | CJ | Cambio de día, mes y año |
| E4 | 28/02/2028 23:50 | CJ | Año bisiesto |
| R1 | Salida nula | CE | Clase inválida |
| R2 | Salida = entrada − Δ | CE | Clase inválida: salida anterior |
| R3 | Salida = entrada + Δ | CE | Clase válida |
| D | 0 | CE y VL | Primer periodo, con minutos gratis |
| D | 1 | VL | Primer valor con varios periodos |
| D | 2 | CE | Representante de varios periodos |
| D | 365 | CJ | Estancia muy larga |
| M | 0, 1 | VL | Límite inferior |
| M | 29, 30, 31 | VL | Límite de los 30 minutos gratis |
| M | 399, 400, 401 | VL | Límite del tope de 20 € con D ≥ 1 |
| M | 429, 430, 431 | VL | Límite del tope de 20 € con D = 0 |
| M | 1439 | VL | Último minuto antes de otro periodo |
| SG | 0 | CE y VL | Minuto exacto |
| SG | 1 | VL | Fracción mínima que suma un minuto |
| SG | 59 | VL | Límite superior |

Fuera de la combinatoria queda el caso **CJ-1**: `calcularCoste(null)` lanza `NullPointerException`.

**UP2, texto de `parsearFecha` (18 valores)**

| Texto | Técnica | Resultado esperado |
|---|---|---|
| `24/11/2026 10:00` | CE | Fecha válida |
| `null` | CE | `FormatoFechaInvalidoException` |
| Cadena vacía | VL | `FormatoFechaInvalidoException` |
| Solo espacios | CJ | `FormatoFechaInvalidoException` |
| `24/11/2026 10:00` con espacios alrededor | CJ | Fecha válida |
| `29/02/2028 10:00` | VL | Fecha válida (bisiesto) |
| `29/02/2026 10:00` | VL | `FormatoFechaInvalidoException` |
| `31/04/2026 10:00` | CJ | `FormatoFechaInvalidoException` |
| `24/11/2026 23:59` | VL | Fecha válida |
| `24/11/2026 24:00` | VL | `FormatoFechaInvalidoException` |
| `00/11/2026 10:00` | VL | `FormatoFechaInvalidoException` |
| `24/13/2026 10:00` | VL | `FormatoFechaInvalidoException` |
| `2026-11-24 10:00` | CE | `FormatoFechaInvalidoException` |
| `24/11/26 10:00` | CE | `FormatoFechaInvalidoException` |
| `24/11/2026` | CE | `FormatoFechaInvalidoException` |
| `4/11/2026 10:00` | CE | `FormatoFechaInvalidoException` |
| `24/11/2026 10:00:30` | CJ | `FormatoFechaInvalidoException` |
| `abc` | CE | `FormatoFechaInvalidoException` |

**UP3, línea leída (6 valores):** fin de la entrada (CE), `salir` (CE), `SALIR` (CJ), `Salir` con espacios (CJ), una fecha válida (CE) y `abc` (CE).

## 5. Número máximo de casos

E × R × D × M × SG = 4 × 3 × 4 × 12 × 3 = **1728 combinaciones** en UP1.

Cuatro son imposibles: una salida anterior con Δ = 0 no sería anterior. Quedan 1724 realizables:

| Resultado | Combinaciones |
|---|---|
| Calcula un coste | 432 |
| `FechaNulaException` por la entrada | 431 |
| `FechaNulaException` por la salida | 432 |
| `SalidaAnteriorException` | 429 |
| **Total** | **1724** |

Con los 18 casos de UP2, los 6 de UP3 y CJ-1, el máximo del programa es 1728 + 18 + 6 + 1 = **1753 casos**.

## 6. Each use

Bastan **12 casos**, tantos como valores tiene M. Los valores inválidos van en casos separados para que cada excepción tenga una sola causa.

| Caso | E | R | D | M | SG | Entrada | Salida | Minutos | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EU01 | E1 | R3 | 0 | 0 | 0 | `null` | 24/11/2026 10:00 | – | `FechaNulaException` (entrada) |
| EU02 | E2 | R1 | 1 | 1 | 1 | 24/11/2026 10:00 | `null` | – | `FechaNulaException` (salida) |
| EU03 | E3 | R2 | 2 | 29 | 59 | 31/12/2026 23:50 | 29/12/2026 23:20:01 | – | `SalidaAnteriorException` |
| EU04 | E4 | R3 | 365 | 30 | 0 | 28/02/2028 23:50 | 28/02/2029 00:20 | 525.630 | 7.301,50 € |
| EU05 | E2 | R3 | 0 | 31 | 0 | 24/11/2026 10:00 | 24/11/2026 10:31 | 31 | 0,05 € |
| EU06 | E3 | R3 | 0 | 399 | 1 | 31/12/2026 23:50 | 01/01/2027 06:29:01 | 400 | 18,50 € |
| EU07 | E4 | R3 | 1 | 400 | 0 | 28/02/2028 23:50 | 01/03/2028 06:30 | 1840 | 40,00 € |
| EU08 | E2 | R3 | 2 | 401 | 0 | 24/11/2026 10:00 | 26/11/2026 16:41 | 3281 | 60,00 € |
| EU09 | E3 | R3 | 0 | 429 | 0 | 31/12/2026 23:50 | 01/01/2027 06:59 | 429 | 19,95 € |
| EU10 | E4 | R3 | 0 | 430 | 59 | 28/02/2028 23:50 | 29/02/2028 07:00:59 | 431 | 20,00 € |
| EU11 | E2 | R3 | 1 | 431 | 0 | 24/11/2026 10:00 | 25/11/2026 17:11 | 1871 | 40,00 € |
| EU12 | E3 | R3 | 0 | 1439 | 1 | 31/12/2026 23:50 | 01/01/2027 23:49:01 | 1440 | 20,00 € |

## 7. Pairwise

El conjunto tiene **54 casos**: 48 con valores válidos (PW01 a PW48) y 6 con valores inválidos (IN01 a IN06). Cubre los **153 pares** de valores válidos (M–D 48, M–E 36, M–SG 36, D–E 12, D–SG 12 y E–SG 9). 48 es el mínimo posible, porque M y D ya forman 12 × 4 = 48 pares.

Algoritmo de clase:

1. Se ordenan las variables por número de valores válidos: M (12), D (4), E (3) y SG (3).
2. Se combinan las dos más grandes, M × D: 48 filas.
3. En cada fila se eligen los valores de E y SG que cubren más pares nuevos.
4. Se comprueba que no queda ningún par sin cubrir.

Los valores inválidos se prueban aparte porque el constructor lanza la excepción antes de usar los demás, y esos pares no se probarían de verdad.

**Casos válidos.** En todos, la salida es posterior o igual a la entrada (R3).

| Caso | E | D | M | SG | Entrada | Salida | Minutos | Coste esperado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PW01 | E2 | 0 | 0 | 0 | 24/11/2026 10:00 | 24/11/2026 10:00 | 0 | 0,00 € |
| PW02 | E3 | 1 | 0 | 1 | 31/12/2026 23:50 | 01/01/2027 23:50:01 | 1441 | 20,05 € |
| PW03 | E4 | 2 | 0 | 59 | 28/02/2028 23:50 | 01/03/2028 23:50:59 | 2881 | 40,05 € |
| PW04 | E2 | 365 | 0 | 1 | 24/11/2026 10:00 | 24/11/2027 10:00:01 | 525.601 | 7.300,05 € |
| PW05 | E3 | 0 | 1 | 59 | 31/12/2026 23:50 | 31/12/2026 23:51:59 | 2 | 0,00 € |
| PW06 | E4 | 1 | 1 | 0 | 28/02/2028 23:50 | 29/02/2028 23:51 | 1441 | 20,05 € |
| PW07 | E2 | 2 | 1 | 1 | 24/11/2026 10:00 | 26/11/2026 10:01:01 | 2882 | 40,10 € |
| PW08 | E3 | 365 | 1 | 0 | 31/12/2026 23:50 | 31/12/2027 23:51 | 525.601 | 7.300,05 € |
| PW09 | E4 | 0 | 29 | 1 | 28/02/2028 23:50 | 29/02/2028 00:19:01 | 30 | 0,00 € |
| PW10 | E2 | 1 | 29 | 59 | 24/11/2026 10:00 | 25/11/2026 10:29:59 | 1470 | 21,50 € |
| PW11 | E3 | 2 | 29 | 0 | 31/12/2026 23:50 | 03/01/2027 00:19 | 2909 | 41,45 € |
| PW12 | E4 | 365 | 29 | 59 | 28/02/2028 23:50 | 28/02/2029 00:19:59 | 525.630 | 7.301,50 € |
| PW13 | E2 | 0 | 30 | 0 | 24/11/2026 10:00 | 24/11/2026 10:30 | 30 | 0,00 € |
| PW14 | E3 | 1 | 30 | 1 | 31/12/2026 23:50 | 02/01/2027 00:20:01 | 1471 | 21,55 € |
| PW15 | E4 | 2 | 30 | 59 | 28/02/2028 23:50 | 02/03/2028 00:20:59 | 2911 | 41,55 € |
| PW16 | E2 | 365 | 30 | 0 | 24/11/2026 10:00 | 24/11/2027 10:30 | 525.630 | 7.301,50 € |
| PW17 | E3 | 0 | 31 | 1 | 31/12/2026 23:50 | 01/01/2027 00:21:01 | 32 | 0,10 € |
| PW18 | E4 | 1 | 31 | 59 | 28/02/2028 23:50 | 01/03/2028 00:21:59 | 1472 | 21,60 € |
| PW19 | E2 | 2 | 31 | 0 | 24/11/2026 10:00 | 26/11/2026 10:31 | 2911 | 41,55 € |
| PW20 | E3 | 365 | 31 | 1 | 31/12/2026 23:50 | 01/01/2028 00:21:01 | 525.632 | 7.301,60 € |
| PW21 | E4 | 0 | 399 | 59 | 28/02/2028 23:50 | 29/02/2028 06:29:59 | 400 | 18,50 € |
| PW22 | E2 | 1 | 399 | 0 | 24/11/2026 10:00 | 25/11/2026 16:39 | 1839 | 39,95 € |
| PW23 | E3 | 2 | 399 | 1 | 31/12/2026 23:50 | 03/01/2027 06:29:01 | 3280 | 60,00 € |
| PW24 | E4 | 365 | 399 | 59 | 28/02/2028 23:50 | 28/02/2029 06:29:59 | 526.000 | 7.320,00 € |
| PW25 | E2 | 0 | 400 | 0 | 24/11/2026 10:00 | 24/11/2026 16:40 | 400 | 18,50 € |
| PW26 | E3 | 1 | 400 | 1 | 31/12/2026 23:50 | 02/01/2027 06:30:01 | 1841 | 40,00 € |
| PW27 | E4 | 2 | 400 | 59 | 28/02/2028 23:50 | 02/03/2028 06:30:59 | 3281 | 60,00 € |
| PW28 | E2 | 365 | 400 | 0 | 24/11/2026 10:00 | 24/11/2027 16:40 | 526.000 | 7.320,00 € |
| PW29 | E3 | 0 | 401 | 1 | 31/12/2026 23:50 | 01/01/2027 06:31:01 | 402 | 18,60 € |
| PW30 | E4 | 1 | 401 | 59 | 28/02/2028 23:50 | 01/03/2028 06:31:59 | 1842 | 40,00 € |
| PW31 | E2 | 2 | 401 | 0 | 24/11/2026 10:00 | 26/11/2026 16:41 | 3281 | 60,00 € |
| PW32 | E3 | 365 | 401 | 1 | 31/12/2026 23:50 | 01/01/2028 06:31:01 | 526.002 | 7.320,00 € |
| PW33 | E4 | 0 | 429 | 59 | 28/02/2028 23:50 | 29/02/2028 06:59:59 | 430 | 20,00 € |
| PW34 | E2 | 1 | 429 | 0 | 24/11/2026 10:00 | 25/11/2026 17:09 | 1869 | 40,00 € |
| PW35 | E3 | 2 | 429 | 1 | 31/12/2026 23:50 | 03/01/2027 06:59:01 | 3310 | 60,00 € |
| PW36 | E4 | 365 | 429 | 59 | 28/02/2028 23:50 | 28/02/2029 06:59:59 | 526.030 | 7.320,00 € |
| PW37 | E2 | 0 | 430 | 0 | 24/11/2026 10:00 | 24/11/2026 17:10 | 430 | 20,00 € |
| PW38 | E3 | 1 | 430 | 1 | 31/12/2026 23:50 | 02/01/2027 07:00:01 | 1871 | 40,00 € |
| PW39 | E4 | 2 | 430 | 59 | 28/02/2028 23:50 | 02/03/2028 07:00:59 | 3311 | 60,00 € |
| PW40 | E2 | 365 | 430 | 0 | 24/11/2026 10:00 | 24/11/2027 17:10 | 526.030 | 7.320,00 € |
| PW41 | E3 | 0 | 431 | 1 | 31/12/2026 23:50 | 01/01/2027 07:01:01 | 432 | 20,00 € |
| PW42 | E4 | 1 | 431 | 59 | 28/02/2028 23:50 | 01/03/2028 07:01:59 | 1872 | 40,00 € |
| PW43 | E2 | 2 | 431 | 0 | 24/11/2026 10:00 | 26/11/2026 17:11 | 3311 | 60,00 € |
| PW44 | E3 | 365 | 431 | 1 | 31/12/2026 23:50 | 01/01/2028 07:01:01 | 526.032 | 7.320,00 € |
| PW45 | E4 | 0 | 1439 | 59 | 28/02/2028 23:50 | 29/02/2028 23:49:59 | 1440 | 20,00 € |
| PW46 | E2 | 1 | 1439 | 0 | 24/11/2026 10:00 | 26/11/2026 09:59 | 2879 | 40,00 € |
| PW47 | E3 | 2 | 1439 | 1 | 31/12/2026 23:50 | 03/01/2027 23:49:01 | 4320 | 60,00 € |
| PW48 | E4 | 365 | 1439 | 59 | 28/02/2028 23:50 | 28/02/2029 23:49:59 | 527.040 | 7.320,00 € |

**Casos inválidos**

| Caso | Entrada | Salida | Resultado esperado | Motivo |
|---|---|---|---|---|
| IN01 | `null` | 24/11/2026 10:45 | `FechaNulaException` (entrada) | Entrada nula |
| IN02 | 24/11/2026 10:00 | `null` | `FechaNulaException` (salida) | Salida nula |
| IN03 | `null` | `null` | `FechaNulaException` (entrada) | Las dos nulas |
| IN04 | 24/11/2026 10:00 | 24/11/2026 09:59:59 | `SalidaAnteriorException` | 1 segundo antes |
| IN05 | 24/11/2026 10:00 | 24/11/2026 09:59 | `SalidaAnteriorException` | 1 minuto antes |
| IN06 | 28/02/2028 23:50 | 27/02/2028 23:50 | `SalidaAnteriorException` | 1 día antes |

## 8. Cobertura de decisiones

Con **11 casos** (6 en UP1, 3 en UP2 y 2 en UP3) cada decisión sale verdadera y falsa al menos una vez.

| Decisión | Condición | Verdadera con | Falsa con |
|---|---|---|---|
| D1 | entrada nula o salida nula | IN01 | PW01 |
| D2 | entrada nula (dentro de D1) | IN01 | IN02 |
| D3 | salida anterior a la entrada | IN04 | PW01 |
| D4 | minutos ≤ 30 | PW01 | PW02 |
| D5 | díasCompletos = 0 | PW41 | PW02 |
| D6 | costeResto > 20,00 | PW41 | PW02 |
| D7 | texto nulo o en blanco | DE-P1 | DE-P2, DE-P3 |
| D8 | línea nula o `salir` | DE-C1, DE-C2 | DE-C1 |

Casos nuevos de la interfaz:

| Caso | Unidad | Datos | Resultado esperado |
|---|---|---|---|
| DE-P1 | UP2 | `null` | `FormatoFechaInvalidoException` |
| DE-P2 | UP2 | `24/11/2026 10:00` | Fecha válida |
| DE-P3 | UP2 | `abc` | `FormatoFechaInvalidoException` |
| DE-C1 | UP3 | `abc`, un par válido (10:00 a 11:15), un par con salida anterior y `salir` | Error de formato, 2,25 EUR, error de salida anterior y despedida |
| DE-C2 | UP3 | Entrada vacía | Despedida |

## 9. Cobertura MC/DC

Solo hay tres decisiones compuestas (D1, D7 y D8), todas de la forma «A o B». Cada una necesita tres casos: las dos falsas, solo A verdadera y solo B verdadera.

| Decisión | Solo la primera es verdadera | Solo la segunda es verdadera | Las dos falsas |
|---|---|---|---|
| D1: entrada nula / salida nula | IN01 | IN02 | PW01 |
| D7: texto nulo / en blanco | DE-P1 | DE-P4 | DE-P2 |
| D8: línea nula / es `salir` | DE-C2 | DE-C1 (línea `salir`) | DE-C1 (línea `abc`) |

El único caso que se añade es **DE-P4** (cadena vacía, espera `FormatoFechaInvalidoException`). En D7 y D8, si la primera condición es verdadera, la segunda no se evalúa.

| Unidad | Conjunto MC/DC | Casos |
|---|---|---|
| UP1 | IN01, IN02, IN04, PW01, PW02, PW41 | 6 |
| UP2 | DE-P1, DE-P2, DE-P3, DE-P4 | 4 |
| UP3 | DE-C1, DE-C2 | 2 |
| **Total** | | **12** |

## 10. Comentario de los resultados

| Conjunto (UP1) | Casos | % de 1728 | ¿Cubre las decisiones? |
|---|---|---|---|
| Todas las combinaciones | 1728 | 100 % | Sí |
| Pairwise e inválidos | 54 | 3,1 % | Sí |
| Each use | 12 | 0,7 % | No |
| MC/DC | 6 | 0,3 % | Sí |
| Decisiones | 6 | 0,3 % | Sí |

- **Each use se queda corto.** Ningún caso válido dura 30 minutos o menos, así que D4 nunca es verdadera y la regla de los minutos gratis no se comprueba.
- **Pairwise prueba cada límite de M con cada valor de D**, pero no garantiza las interacciones de tres variables.
- **Decisiones y MC/DC no comprueban los valores límite.** Si se descontaran 29 minutos en vez de 30, sus 6 casos seguirían pasando. PW17 sí lo detecta: daría 0,15 € en vez de 0,10 €.
- **La implementación condiciona el diseño.** El tope por periodos de 24 h fija los límites de 400, 430 y 1440 minutos; el redondeo hacia arriba obliga a probar los segundos; y la validación en el constructor concentra ahí todos los casos inválidos.

En la ejecución, los casos dieron el resultado esperado y no se encontró ningún defecto. Los resultados están en el [informe de testing](Informe-de-testing).
