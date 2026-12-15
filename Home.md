# Paso 3: Implementación de Casos de Prueba (JUnit 5)

* **Asignatura:** Ingeniería del Software 2 (ISO2 - 2026)
* **Grupo:** 3C1.01 — Problema 1 (Aparcamiento)
* **Responsables del Paso 3 (Pareja 3):** [Nombre y Apellidos Integrante 1] y [Nombre y Apellidos Integrante 2]
* **Rama de trabajo:** `hotfix` (creada a partir de `develop`, commit base `1eb9422`)
* **Clase de pruebas implementada:** `src/test/java/aparcamiento/dominio/AparcamientoTest.java`

---

## 1. Resumen de Ejecución (Maven Surefire)

Se han implementado en JUnit 5 todos los conjuntos de prueba diseñados por la Pareja 2 para las unidades `Estancia` (U1) y `CalculadoraAparcamiento` (U2):

| Conjunto de pruebas | Casos ejecutados | Fallos | Errores | Estado |
| :--- | :---: | :---: | :---: | :---: |
| Unidad U1: Constructor y getters `Estancia` | 4 | 0 | 0 | Superado |
| Cobertura *Each Use* (Apartado 6) | 22 | 0 | 0 | Superado |
| Cobertura *Pairwise* / Combinatoria (Apartado 7) | 88 | 0 | 0 | Superado |
| Cobertura de Decisiones y MC/DC (Apartados 8 y 9) | 7 | 0 | 0 | Superado |
| **Total tests ejecutados** | **121** | **0** | **0** | **100% Superados** |

---

## 2. Cobertura de Código (JaCoCo)

Resultados obtenidos tras generar el informe con `jacoco-maven-plugin`:

| Paquete / Elemento | Instrucciones cubiertas | Líneas cubiertas | Ramas cubiertas | Métodos cubiertos |
| :--- | :---: | :---: | :---: | :---: |
| `aparcamiento.dominio` (`Estancia`, `CalculadoraAparcamiento`, `EstanciaInvalidaException`) | **100%** (110/110) | **100%** (27/27) | **93%** (13/14) | **100%** (6/6) |
| `aparcamiento.ui` (`ConsolaParkingUI`) | 0% (0/149) | 0% (0/40) | 0% (0/4) | 0% (0/6) |
| **Total Proyecto** | **42%** (110/259) | **40%** (27/67) | **83%** (15/18) | **50%** (6/12) |

### Justificación técnica de la cobertura
1. **Lógica de negocio al 100% (superando el umbral mínimo del 80%):** El paquete `aparcamiento.dominio`, que concentra todas las reglas de negocio y validación de estancias, alcanza el **100% de cobertura de instrucciones, líneas y métodos**.
2. **Cobertura de ramas en `aparcamiento.dominio` (93%):** La única rama no cubierta corresponde a la condición redundante `minutosRestantes > MINUTOS_GRATUITOS` en la decisión `D5`, cuya imposibilidad de falsedad ya fue identificada y documentada en el análisis MC/DC de la Pareja 2.
3. **Exclusión de `aparcamiento.ui`:** La clase `ConsolaParkingUI` queda al 0% de cobertura dado que fue declarada explícitamente **fuera de alcance** en el diseño de pruebas (apartado 2 del documento de la Pareja 2) por tratarse únicamente de lectura/escritura por consola sin reglas de negocio.

*(Adjuntar aquí la captura del informe HTML `target/site/jacoco/index.html`)*
<img width="1916" height="912" alt="Captura de pantalla 2026-12-15 233807" src="https://github.com/user-attachments/assets/a66e447f-8373-4082-905b-4cbda751455b" />
