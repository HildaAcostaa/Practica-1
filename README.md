# Calculadora Básica en PHP

## Descripción

Este proyecto consiste en una calculadora básica desarrollada en PHP que permite realizar tres operaciones matemáticas fundamentales: suma, resta y multiplicación.

El propósito del ejercicio es practicar el uso de variables, operadores aritméticos y la visualización de resultados en pantalla.

---

## Funcionamiento

El programa define varios valores numéricos en variables. Luego realiza las siguientes operaciones:

* Suma de dos números
* Resta de un número respecto a otro
* Multiplicación de dos números

Los resultados se muestran en el navegador utilizando instrucciones de salida.

---

## Código utilizado

```php
<?php
// Problema 1: SUMA
$numero1 = 12;
$numero2 = 8;
$resultadoSuma = $numero1 + $numero2;
echo "Suma: $numero1 + $numero2 = $resultadoSuma <br>";

// Problema 2: RESTA
$numero3 = 20;
$numero4 = 5;
$resultadoResta = $numero3 - $numero4;
echo "Resta: $numero3 - $numero4 = $resultadoResta <br>";

// Problema 3: MULTIPLICACIÓN
$numero5 = 6;
$numero6 = 4;
$resultadoMultiplicacion = $numero5 * $numero6;
echo "Multiplicación: $numero5 * $numero6 = $resultadoMultiplicacion <br>";
?>
```

---


 Cómo ejecutar el proyecto

1. Instalar un servidor local como XAMPP
2. Guardar el archivo con el nombre `Practica1.php`
3. Colocar el archivo en la carpeta `htdocs`
4. Abrir un navegador y acceder a la siguiente dirección:
   http://localhost/Practica1.php

---
 Ejemplo de salida

Suma: 12 + 8 = 20
Resta: 20 - 5 = 15
Multiplicación: 6 * 4 = 24

---
 Objetivos de aprendizaje

* Comprender el uso de variables en PHP
* Aplicar operadores aritméticos básicos
* Mostrar resultados en pantalla con la instrucción `echo`
* Ejecutar archivos PHP en un entorno de servidor local

---
 Autor

Hilda Acosta
