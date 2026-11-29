# Revisión del problema P3 por el grupo P1

**Responsables del diseño de pruebas:** Carlos Ruiz Velasco, Celia Núñez Acosta y Alejandro Aceña Tirado.

**Código evaluado:** asesor de riego para invernadero del problema P3, grupo A04. Rama `develop`, [commit `72a64f9`](https://github.com/ISO-2026-2027/ISO2-2025-GrupoA04-Testing-P3/commit/72a64f90957c4141942d4ca2225d403fe64ff890).

| Archivo | Contenido |
| --- | --- |
| [Informe de teoría](ISO2-2025-GrupoA04-Testing-P3.pdf) | Los diez apartados del ejercicio, incluidos each-use, pairwise, decisiones y MC/DC. |
| [Guía de pruebas manuales](P3-pruebas-a-mano.txt) | Entradas, resultados esperados y guía para repetir los casos a mano. |
| [Paquete de pruebas JUnit](P3-pruebas-JUnit.zip) | Tres clases de prueba para el proyecto Maven de P3, instrucciones y resultados locales. |

El modelo discreto tiene **864 combinaciones**. La tabla each-use contiene **12 filas** que ya están incluidas en las **72 filas pairwise**.

En la verificación local pasaron **127 de 127 pruebas**. JaCoCo registró **77 de 77 líneas** y **36 de 36 ramas** con Java 17. La ejecución de entrega con Java 26 y Maven en P3 queda pendiente.

Para el paso práctico, extrae el ZIP en la raíz del proyecto Maven de P3 en una rama `hotfix` que parta de `develop`. Ejecuta `mvn clean verify` y registra en la wiki de P3 los resultados de Surefire (`target/surefire-reports/`) y JaCoCo (`target/site/jacoco/`).
