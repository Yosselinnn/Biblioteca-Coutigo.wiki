# PROYECTO STEAM 

**CONALEP Plantel Tijuana II**

**Redactoras:** Arami Yanali Araujo Alvarado y Rodríguez Nájera Dulce

**Carrera:** Informática

**Líder de proyecto:** Luna Bringas Brallan Roberto

Tijuana, Baja California — 12 de noviembre de 2026

---

## Introducción

El presente proyecto se conforma por:

### Equipo Corazón

- **Diseñador de API:** Escobar Mayem Samuel
- **Programador 1:** López Guerrero Brandon Alberto
- **Programador 2:** Vomend Teuscher Aidan Samadhi
- **Programador integrador:** López López José Alain

### Equipo Herramientas

- **Capitán CMake:** Gómez Guizar Dominick Lidya, Román García Andree Karim
- **Ingeniero de Automatización:** Peraza Sevilla Yosselin Carolina
- **Empaquetador:** Lona Santín Sofía Samantha, Montes Pérez Diana Michelle

### Equipo Usuarios

- **Tester/QA:** Benítez Rivera Guadalupe Xiomara
- **Redactor Técnico:** Araujo Alvarado Arami Yanali, Rodríguez Nájera Dulce Margarita
- **Creador de Ejemplos:** Díaz Ocaña Reyna Valentina, García Ochoa Samuel Ignacio, Iturbide López Melanie Amaia
- **Validador de Inclusión:** Corona Bautista Óscar Armando

---

## Desarrollo

La informática es un campo de estudio que sostiene la era moderna; está de más decir que la informática está presente de alguna manera en cualquier área de estudio, sobre todo en las disciplinas STEAM.

La informática enfrenta retos importantes vinculados a diversas problemáticas sociales. Estos retos no se limitan a cuestiones técnicas, sino que involucran factores culturales, lingüísticos y de accesibilidad que condicionan quiénes pueden participar en el desarrollo de la tecnología.

Uno de los principales obstáculos es el predominio del inglés. La mayor parte del conocimiento especializado, así como de las herramientas, la documentación y los recursos de aprendizaje disponibles, se encuentra redactada en ese idioma. Esta situación es particularmente evidente en los lenguajes de programación: la gran mayoría de las palabras reservadas, las funciones integradas, los mensajes de error y la sintaxis misma están definidas en inglés.

Esto significa que una persona que no domina ese idioma debe enfrentar una dificultad adicional para aprender a programar. Antes de comprender la lógica de un algoritmo, debe descifrar el significado de términos y, posteriormente, interpretar los mensajes del compilador, que suelen estar redactados en un lenguaje técnico y ajeno. En consecuencia, el aprendizaje deja de depender exclusivamente del razonamiento lógico o de la capacidad técnica, y pasa a estar condicionado por el dominio de un idioma extranjero.

Esta barrera resulta especialmente significativa para las personas sordas o con dificultades para aprender inglés, quienes encuentran un obstáculo doble: por un lado, el vocabulario técnico en otro idioma; por otro, la escasez de materiales explicativos accesibles en su lengua materna.

Por ello, el proyecto tiene como principio desarrollar un lenguaje de programación en C++ Inclusivo, conformado por una biblioteca de código abierto compatible con C++, desarrollada por los grupos 306 y 307 del CONALEP Plantel Tijuana II, con el acompañamiento de nuestro docente Brallan Luna. Su propósito es facilitar la comprensión y el aprendizaje de la programación mediante una API en español, documentación clara y recursos orientados a la inclusión educativa.

Como objetivo general se piensa desarrollar y distribuir el proyecto Inclusivo como una biblioteca de código abierto que amplíe el acceso al estudio de la informática, de modo que un mayor número de personas pueda interesarse por esta disciplina y aprenderla sin que el dominio del inglés o una discapacidad auditiva representen un obstáculo para su aprendizaje.

Se tiene como meta inicial publicar la primera versión funcional de la biblioteca en GitHub, implementar ejemplos y pruebas básicas, documentar su uso y establecer una integración con CMake que permita instalarla y consumirla desde un proyecto independiente. Además, preparar el proceso de distribución mediante al menos un gestor de paquetes, dejando la aceptación en catálogos comunitarios como una meta posterior sujeta a revisión.

Sobre todo, la meta final se basa en lograr que C++ Inclusivo pueda integrarse en proyectos independientes mediante CMake y distribuirse a través de gestores de paquetes como Conan y vcpkg, con versiones reproducibles, pruebas automatizadas, documentación técnica y procedimientos de instalación verificables. Como evolución del proyecto, desarrollar un traductor de instrucciones de programación al español y una extensión para Visual Studio Code que incorpore apoyos visuales. Posteriormente, evaluar la incorporación de recursos en Lengua de Señas Mexicana (LSM), en colaboración con usuarios sordos e intérpretes.

Las siguientes palabras ya están definidas en la biblioteca: entrada y salida `<iostream>`.

---

## Funciones

| Función | Inclusivo |
|---|---|
| `cin` | `leer` |
| `cout` | `imprimir` |
| `cerr` | `error` |
| `clog` | `registro` |
| `wcin` | `leer_caracter` |
| `wcout` | `imprimir_caracter` |
| `wcerr` | `advertencia` |
| `wclog` | `registro_archivo` |

---

## Tipos de datos

| Tipo | Inclusivo |
|---|---|
| `int` | `entero` |
| `short` | `valor_corto` |
| `long` | `valor_grande` |
| `float` | `decimal` |
| `double` | `doble` |
| `char` | `caracter` |
| `std::string` | `palabra` |
| `bool` | `logica` |
| `unsigned` | `numero_positivo` |

---

## Ejemplos de uso

Todos los ejemplos están escritos con recursos visuales y escritos únicamente.

## Ejemplo 1: Hola Mundo

El programa más sencillo, el cual muestra un mensaje en la pantalla.

```cpp
#include "proyectosteam-0.3.h"

// Funcion principal del programa
entero principal() {

    // Muestra un mensaje en pantalla
    imprimir("Hola Mundo!!");

    // Finaliza el programa
    devolver 0;
}
```
## Ejemplo 2: Mayor o menor de edad
```cpp
#include "proyectosteam-0.3.h"

// Variable para guardar la edad
entero edad;

// Funcion principal del programa
entero principal() {

    // Solicita la edad al usuario
    imprimir("Ingresa tu edad: ");
    leer(edad);

    // Comprueba si es mayor de edad
    si (edad > 18) {
        imprimir("Eres mayor de edad");
    }
    sino {
        // Si no cumple la condicion, es menor
        imprimir("Eres menor de edad");
    }

    // Finaliza el programa
    devolver 0;
}
```