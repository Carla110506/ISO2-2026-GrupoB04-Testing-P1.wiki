# Paso 1: programa

**Hecho por la pareja 1:** Óscar Carrasco Ramírez y Carla Dacuña Fernández. Código en la rama [`develop`](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/tree/develop/src/main/java/es/uclm/esi/iso2/aparcamiento).

## Qué pide el enunciado

- Un método recibe dos objetos fecha/hora (entrada y salida) y devuelve el coste de la estancia.
- Si la salida es anterior a la entrada, o alguna fecha es nula, se lanza una excepción.
- Los primeros 30 minutos son gratuitos. Después se cobran 0,05 € por minuto, con un máximo de 20 € al día.
- La interfaz es de línea de comandos y no se acopla a la lógica de dominio.

## Estructura

```text
es.uclm.esi.iso2.aparcamiento
├── Main                              monta las piezas y arranca
├── dominio
│   ├── Estancia                      entrada y salida; valida en el constructor; getMinutos()
│   ├── CalculadoraTarifa             interfaz: calcularCoste(Estancia)
│   └── TarifaEstandar                reglas de negocio
├── excepciones
│   ├── EstanciaInvalidaException     excepción base (comprobada)
│   ├── FechaNulaException            entrada o salida nula
│   ├── SalidaAnteriorException       salida anterior a la entrada
│   └── FormatoFechaInvalidoException texto de teclado no válido
└── ui
    ├── LectorConsola                 lee el teclado y convierte las fechas
    ├── PantallaConsola               escribe en pantalla
    └── ControladorAparcamiento       une la interfaz con el dominio
```

El paquete `dominio` no depende de `ui`. `LectorConsola` y `PantallaConsola` reciben los flujos de entrada y salida por constructor, así que se prueban sin teclado ni pantalla.

## Decisiones de diseño

1. **Validación en el constructor.** Si existe un objeto `Estancia`, es válido. Sus atributos son privados y `final`.
2. **Entrada y salida iguales** es una estancia válida y cuesta 0,00 €.
3. **Redondeo hacia arriba.** Una fracción de minuto cuenta como un minuto completo: 30 min y 1 s se cobran como 31 min.
4. **Los 30 minutos gratis** se aplican una sola vez, al principio de la estancia.
5. **Tope por periodos de 24 h** contados desde la entrada, no por día natural. Cada periodo completo cuesta 20 €.
6. **`BigDecimal` con dos decimales** para el dinero, sin los errores de redondeo de `double`.
7. **`LocalDateTime`, sin zona horaria.** No se tienen en cuenta los cambios de hora.
8. **Formato `dd/MM/aaaa HH:mm` con validación estricta.** Por ejemplo, se rechaza el 30/02.

## Cálculo del coste

```text
minutos = duración redondeada hacia arriba
si minutos <= 30: coste = 0,00
días  = minutos DIV 1440
resto = minutos MOD 1440
si días = 0: cobrables = resto - 30
si no:       cobrables = resto
coste = días × 20 + mínimo(cobrables × 0,05 ; 20)
```

| Duración | Coste |
|---|---|
| 0 min | 0,00 € |
| 30 min | 0,00 € |
| 31 min | 0,05 € |
| 429 min | 19,95 € |
| 430 min | 20,00 € |
| 1440 min (24 h) | 20,00 € |
| 1441 min | 20,05 € |
| 2880 min (48 h) | 40,00 € |

## Cómo compilarlo y ejecutarlo

Hace falta Java 17 o superior y Maven.

```bash
git clone https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1.git
cd ISO2-2026-GrupoB04-Testing-P1
git checkout develop
mvn clean package
java -jar target/ISO2-2026-GrupoB04-Testing-P1-1.0.0.jar
```

Ejemplo de ejecución:

```text
=== Cálculo del coste de aparcamiento ===
Formato de fecha: dd/MM/aaaa HH:mm (escribe 'salir' para terminar)
Fecha/hora de entrada: 24/11/2026 10:00
Fecha/hora de salida:  24/11/2026 11:15
Duración de la estancia: 75 minutos
Coste total: 2,25 EUR
Fecha/hora de entrada: abc
ERROR: 'abc' no es una fecha/hora válida. Formato esperado: dd/MM/aaaa HH:mm
Fecha/hora de entrada: salir
Hasta luego.
```
