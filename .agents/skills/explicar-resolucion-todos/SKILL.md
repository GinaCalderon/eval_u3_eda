---
name: explicar-resolucion-todos
description: >-
  Construye una explicacion HTML autocontenida de la resolucion del TODO 1
  (ordenamiento con Selection Sort) y del TODO 2 (busqueda binaria) en src/.
---

# Explicar la resolucion de los TODO

1. Leer `src/OrganizadorCatalogo.java` y `src/AppEvaluacionEdaU3.java`, sin modificarlos.
2. Compilar y ejecutar el proyecto para obtener la salida real:
   - `javac -encoding UTF-8 -d bin src/*.java`
   - `java -cp bin AppEvaluacionEdaU3`
3. Generar `explicacion_resolucion_todos.html` en la raiz del proyecto incluyendo:
   1. TODO 1: algoritmo aplicado, explicacion guiada del codigo y traza del
      arreglo de codigos despues de cada pasada, destacando el intercambio.
   2. TODO 2: logica de la busqueda binaria y traza paso a paso con `inicio`,
      `fin` y `medio` para cada codigo buscado en el programa principal.
   3. Cuadro comparativo de la complejidad temporal (mejor y peor caso) y
      espacial de ambos algoritmos.
   4. Salida verificada en consola, copiada de la ejecucion real.
4. Escribir en español, con lenguaje sencillo, y poner el CSS dentro del mismo
   archivo, sin librerias externas.
5. Verificar que las trazas coincidan con el codigo y con la salida en consola.