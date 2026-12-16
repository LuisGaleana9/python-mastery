# Python: fundamentos profesionales

Ejercicios y mini proyectos con los que consolido Python, desde lo básico hasta funciones avanzadas y POO. Cada tema tiene ejemplos cortos y ejecutables; los mini proyectos integran varios temas a la vez.

## Contenido

| Carpeta | Tema |
|---|---|
| [`00_mini_projects`](./00_mini_projects) | Mini proyectos: **cajero automático** y **biblioteca** en tres versiones (funciones → persistencia en archivos → POO) |
| [`01_basics`](./01_basics) | Variables, condicionales y bucles |
| [`02_functions`](./02_functions) | Funciones, valores de retorno y funciones avanzadas |
| [`03_data_structures`](./03_data_structures) | Listas, tuplas, diccionarios y sets |
| [`05_clases`](./05_clases) | Programación orientada a objetos |
| [`06_exepcions`](./06_exepcions) | Manejo de excepciones con `try/except` |
| [`07_archivos`](./07_archivos) | Lectura y escritura de archivos |
| [`08_Modulos`](./08_Modulos) | Módulos e importaciones |
| [`09_list_comprehension`](./09_list_comprehension) | Comprensiones de listas |
| [`10_Sets_Dict`](./10_Sets_Dict) | Operaciones de conjuntos y diccionarios aplicadas a casos reales |
| [`11_funcionplus`](./11_funcionplus) | `*args`, `**kwargs`, retorno múltiple y programación funcional (`map`, `filter`, `reduce`) |

## Lo que muestra el mini proyecto de biblioteca

La misma aplicación evoluciona en tres pasos, para practicar cómo refactorizar:

1. `mini_biblioteca.py`: lógica con funciones y estructuras de datos en memoria.
2. `mini_bibliotecaArchivos.py`: agrega persistencia en archivos de texto.
3. `mini_bibliotecaPOO.py`: reorganiza todo en clases.

## Cómo ejecutar

```bash
python3 00_mini_projects/mini_cajero.py
```

Solo usa la biblioteca estándar de Python 3.

## Próximamente

Pruebas con `pytest`, type hints y una pequeña API con FastAPI.
