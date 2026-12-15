# Paso 3: pruebas JUnit

**Hecho por la pareja 3:** Alberto Calvo de Mora Riballo y Álvaro Braojos Martín. Código en la rama [`hotfix`](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/tree/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento).

## Herramientas

| Herramienta | Versión | Para qué |
|---|---|---|
| JUnit Jupiter | 5.10.2 | Tests y tests parametrizados |
| Maven Surefire | 3.2.5 | Ejecución e informe de los tests |
| JaCoCo | 0.8.12 | Medida de la cobertura |
| Java | 17 | Versión de compilación |

## Qué test implementa cada caso

| Clase de test | Método | Casos del PDF | Tests |
|---|---|---|---|
| `EstanciaTest` | `in01EntradaNula` a `in06SalidaUnDiaAntes` | IN01 a IN06 | 6 |
| `EstanciaTest` | `eu01`, `eu02`, `eu03` | EU01 a EU03 | 3 |
| `EstanciaTest` | `estanciaValidaGuardaFechas`, `redondeoHaciaArriba` | Comprobaciones adicionales | 2 |
| `TarifaEstandarTest` | `eachUse` | EU04 a EU12 | 9 |
| `TarifaEstandarTest` | `pairwise` | PW01 a PW48 | 48 |
| `TarifaEstandarTest` | `cj1EstanciaNula` | CJ-1 | 1 |
| `LectorConsolaTest` | `fechasValidas`, `nuloOVacio`, `textosInvalidos` | Los 18 textos de UP2, con DE-P1 a DE-P4 | 18 |
| `LectorConsolaTest` | `leerLinea` | Lectura de líneas y fin de la entrada | 1 |
| `ControladorAparcamientoTest` | `deC1`, `deC2` | DE-C1 y DE-C2 | 2 |
| `ControladorAparcamientoTest` | `salirEnCualquierFormato`, `salirEnLaSegundaFecha` | Variantes de `salir` | 4 |
| `ControladorAparcamientoTest` | `procesarValido`, `procesarSalidaAnterior`, `procesarNula` | Método `procesar` | 3 |
| `PantallaConsolaTest` | Cinco métodos | Formato de la salida (UP4) | 5 |
| `MainTest` | `arrancaYTermina` | Arranque del programa | 1 |
| **Total** | | | **103** |

Los apartados 5 a 8 del ejercicio quedan así:

| Apartado | Dónde se comprueba |
|---|---|
| 5. Combinatoria | Es un cálculo (1728 combinaciones); no se implementan todas |
| 6. Each use | EU01 a EU12 |
| 7. Pairwise | PW01 a PW48 e IN01 a IN06 |
| 8. Decisiones | IN01, IN02, IN04, PW01, PW02, PW41, DE-P1 a DE-P3, DE-C1 y DE-C2 |
| 9. MC/DC (adicional) | Los del apartado 8 más DE-P4 |

## Cómo están hechos

- Los casos con cálculo son filas de un `@CsvSource`. El identificador del PDF (EU04, PW01...) aparece en el nombre del test.
- Cada fila comprueba los minutos facturables y el coste.
- Los costes se comparan como `BigDecimal` con dos decimales.
- Las excepciones se comprueban con `assertThrows`, y en las fechas nulas también qué campo falla.
- El teclado y la pantalla se simulan con `ByteArrayInputStream` y `ByteArrayOutputStream`.

```java
private void comprobar(String entrada, String salida, long minutos, String coste)
        throws EstanciaInvalidaException {
    Estancia estancia = new Estancia(EstanciaTest.f(entrada), EstanciaTest.f(salida));
    assertEquals(minutos, estancia.getMinutos(), "minutos facturables");
    assertEquals(new BigDecimal(coste), tarifa.calcularCoste(estancia), "coste");
}
```

## Cómo ejecutarlas

```bash
git clone https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1.git
cd ISO2-2026-GrupoB04-Testing-P1
git checkout hotfix
mvn clean test surefire-report:report-only
```

- Informe de JaCoCo: `target/site/jacoco/index.html`
- Informe de Surefire: `target/reports/surefire.html`

Con Java 25, JaCoCo 0.8.12 muestra avisos al instrumentar clases del propio JDK. Los tests pasan y la cobertura es la misma.
