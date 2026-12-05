# Adivina-en-que-estoy-pensand

# Adivina en qué estoy pensando

## Descripción del proyecto

Este proyecto consiste en un juego interactivo desarrollado en Python llamado **Adivina en qué estoy pensando**. El programa utiliza un árbol binario de decisiones para intentar adivinar el elemento que el usuario tiene en mente mediante una serie de preguntas.

El juego también permite aprender nuevas respuestas cuando no logra adivinar correctamente, guardando los cambios para utilizarlos en futuras partidas.

## Objetivo

Desarrollar un juego utilizando árboles binarios, programación orientada a objetos y una interfaz gráfica que permita al usuario interactuar de manera sencilla.

## Tecnologías utilizadas

- Python
- Tkinter
- Archivos JSON
- Árboles binarios
- Programación orientada a objetos

## Funcionalidades

- Seleccionar diferentes temas para jugar.
- Responder preguntas para que el programa intente adivinar.
- Aprender nuevas respuestas cuando el programa no acierta.
- Guardar los cambios realizados en el árbol.
- Cargar árboles desde archivos JSON.
- Reiniciar las partidas.
- Mostrar una interfaz gráfica para facilitar el uso del juego.

## Estructura del proyecto

- `Main.py`: inicia el programa.
- `ventana_juego.py`: contiene la interfaz gráfica y el desarrollo de las partidas.
- `arbol.py`: contiene la estructura y operaciones del árbol.
- `nodo.py`: representa los nodos del árbol binario.
- `archivos.py`: permite guardar y cargar los árboles.
- `crear_ejemplos.py`: crea los árboles de ejemplo.
- `datos/`: contiene los archivos JSON de los diferentes temas.
- `adivinadora.png`: imagen utilizada en la interfaz gráfica.

## Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Tener Python instalado.
3. Abrir la carpeta del proyecto.
4. Ejecutar el archivo `Main.py`.

## Archivos de ejemplo

El proyecto incluye cinco archivos JSON con árboles de diferentes temas:

- Animales
- Comidas
- Objetos
- Lugares
- Personajes

Cada árbol contiene al menos 10 respuestas.

## Autores

Proyecto académico desarrollado como parte del curso de programación del Instituto Tecnológico de Costa Rica (TEC).
