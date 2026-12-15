# Informe de testing

Resultados de las pruebas del Paso 3, hechas por la pareja 3 (Alberto Calvo de Mora Riballo y Álvaro Braojos Martín), rama `hotfix`, 03/12/2026.

**103 tests, 0 fallos. Cobertura: 99,1 % de instrucciones y 100 % de ramas**, por encima del 80 % exigido.

## Resultado de los tests (Surefire)

| Clase de test | Unidad | Tests | Fallos | Errores | Omitidos |
|---|---|---|---|---|---|
| `TarifaEstandarTest` | UP1 | 58 | 0 | 0 | 0 |
| `EstanciaTest` | UP1 | 11 | 0 | 0 | 0 |
| `LectorConsolaTest` | UP2 | 19 | 0 | 0 | 0 |
| `ControladorAparcamientoTest` | UP3 | 9 | 0 | 0 | 0 |
| `PantallaConsolaTest` | UP4 | 5 | 0 | 0 | 0 |
| `MainTest` | Arranque | 1 | 0 | 0 | 0 |
| **Total** | | **103** | **0** | **0** | **0** |

## Cobertura (JaCoCo)

| Métrica | Cubierto | Total | Porcentaje |
| --- | --- | --- | --- |
| Instrucciones | 345 | 348 | 99,1 % |
| Ramas | 22 | 22 | 100 % |
| Líneas | 97 | 98 | 99,0 % |
| Complejidad ciclomática | 36 | 37 | 97,3 % |
| Métodos | 25 | 26 | 96,2 % |

**Por clase**

| Paquete | Clase | Instrucciones | Ramas | Líneas |
| --- | --- | --- | --- | --- |
| dominio | `Estancia` | 51 de 51 (100 %) | 8 de 8 (100 %) | 12 de 12 (100 %) |
| dominio | `TarifaEstandar` | 67 de 67 (100 %) | 6 de 6 (100 %) | 16 de 16 (100 %) |
| ui | `ControladorAparcamiento` | 95 de 95 (100 %) | 4 de 4 (100 %) | 30 de 30 (100 %) |
| ui | `LectorConsola` | 47 de 47 (100 %) | 4 de 4 (100 %) | 13 de 13 (100 %) |
| ui | `PantallaConsola` | 40 de 40 (100 %) | – | 13 de 13 (100 %) |
| excepciones | `EstanciaInvalidaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `FechaNulaException` | 5 de 5 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `FormatoFechaInvalidoException` | 6 de 6 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `SalidaAnteriorException` | 8 de 8 (100 %) | – | 2 de 2 (100 %) |
| raíz | `Main` | 22 de 25 (88,0 %) | – | 5 de 6 (83,3 %) |

La lógica de negocio (`Estancia` y `TarifaEstandar`) está cubierta al 100 %. Lo único sin ejecutar es el constructor por defecto de `Main`, que no tiene lógica: son 3 instrucciones.

## Defectos encontrados

Ninguno. Todos los casos diseñados en el Paso 2 dan el resultado esperado.

## Informes completos

- [Carpeta del informe de JaCoCo](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/tree/hotfix/informes/jacoco) y sus [datos en CSV](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/blob/hotfix/informes/jacoco/jacoco.csv)
- [Carpeta del informe de Surefire](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/tree/hotfix/informes/surefire)
- [Código de las pruebas](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/tree/hotfix/src/test)

GitHub muestra los informes HTML como código. Para verlos como página, clona la rama `hotfix` y abre `informes/jacoco/index.html` e `informes/surefire/surefire.html` en el navegador.
