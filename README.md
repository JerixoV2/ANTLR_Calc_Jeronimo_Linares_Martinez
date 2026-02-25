# Calculadora con ANTLR 4

Este proyecto implementa una calculadora simple usando ANTLR 4, basada
en el ejemplo del capítulo 4.2 del libro *The Definitive ANTLR 4
Reference* de Terence Parr.

## Funcionalidades

-   Evaluación de expresiones aritméticas
-   Manejo de variables
-   Operaciones soportadas:
    -   Suma (+)
    -   Resta (-)
    -   Multiplicación (\*)
    -   División (/)
-   Uso de paréntesis
-   Asignación de variables

------------------------------------------------------------------------

## Estructura del Proyecto

-   `LabeledExpr.g4` → Gramática ANTLR\
-   `Calc.java` → Programa principal\
-   `EvalVisitor.java` → Implementación del Visitor para evaluar expresiones
-   `Prueba.txt` → Archivo para ejecutar el programa

------------------------------------------------------------------------

## ¿Cómo funciona?

1.  La gramática (`LabeledExpr.g4`) define las reglas del lenguaje.
2.  ANTLR genera automáticamente el Lexer y el Parser.
3.  `Calc.java`:
    -   Lee el archivo de entrada.
    -   Crea el lexer y el parser.
    -   Genera el árbol sintáctico.
4.  `EvalVisitor.java` recorre el árbol y evalúa las expresiones.

Las variables se almacenan en memoria usando un `HashMap`.

------------------------------------------------------------------------

## Requerimientos

-   Java JDK 8 o superior
-   ANTLR 4 (`antlr-4.x-complete.jar`)

Descarga ANTLR desde: https://www.antlr.org/download.html

------------------------------------------------------------------------

## Instrucciones de Compilación

### 1️⃣ Generar el parser con soporte Visitor

    antlr4 -visitor LabeledExpr.g4

### 2️⃣ Compilar los archivos Java

    javac *.java

------------------------------------------------------------------------

## Cómo Ejecutar

Para hacer la prueba usa:

    java Calc Prueba.txt

------------------------------------------------------------------------

## Archivo de Prueba

Crea un archivo llamado `Prueba.txt` con el siguiente contenido:

    a=10
    b=20
    a+b
    a*b
    (a+b)/2

Salida esperada:

    30
    200
    15

------------------------------------------------------------------------
