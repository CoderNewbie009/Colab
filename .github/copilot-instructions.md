<!-- Copilot instructions for the 'Colab' repository -->
# Instrucciones rápidas para agentes de codificación

Resumen corto:
- Este repositorio contiene materiales de un curso de Python. El foco principal son notebooks (por ejemplo `CX.ipynb`) con pequeñas prácticas y ejercicios interactivos.

Qué debe saber un agente antes de cambiar código:
- Los artefactos principales son notebooks Jupyter en la raíz (ej. `CX.ipynb`) y un `README.md` de curso.
- Los notebooks usan entradas interactivas (`input()`) y cálculos simples. Ejemplo: la celda que pide `Precio del Producto` convierte a float: `Precio_T1=float(input("Precio del Producto: "))`.
- Mantener el formato JSON válido al editar notebooks. No eliminar ni reescribir `metadata.id` existente en celdas ya creadas.

Convenciones observadas y patrones útiles:
- Nombres de variables con sufijo `_T1` o sin espacios (ej.: `Producto_T1`, `Precio_T1`, `Dscto_T1`). Preservar este estilo cuando agregues nuevas variables similares.
- Texto en español para prompts y comentarios — escribe salidas y mensajes en español para ser coherente con el material.
- Validaciones simples: muchos ejercicios esperan comprobaciones locales (ej.: descuento ≤ 100%). Si añades validaciones, usa excepciones o prints claros en español.

Edición segura de notebooks:
- Para cambios pequeños en una celda, edita solo la propiedad `source` de la celda correspondiente. Conserva el campo `id` en celdas existentes.
- Si añades nuevas celdas, no uses IDs que puedan colisionar; es aceptable omitir `metadata.id` al crear nuevas celdas aquí (el entorno puede generar uno).

> Ejemplo claro que puede usarse como patrón:
- Pedir inputs: `Producto_T1=input("Nombre del producto: ")`
- Convertir: `Precio_T1=float(input("Precio del Producto: "))`
- Validar descuento: `if Dscto_T1>100: print("Descuento inválido")`

Flujos de trabajo, pruebas y ejecuciones:
- No hay scripts de build ni tests automáticos en este repositorio. Para ejecutar manualmente los notebooks, abrirlos en VS Code / Jupyter y ejecutar celdas.
- Evitar añadir dependencias externas salvo que el usuario lo solicite explícitamente.

Integraciones y límites:
- No hay servicios externos, CI o bases de datos enlazadas en este repo. Cambios deben ser locales a archivos `.ipynb` y `README.md`.
- No automatizar commits o PRs fuera de las instrucciones del usuario; preparar cambios listos para revisión.

Si te piden mejorar ejercicios:
- Proponer validaciones concretas (ej.: manejo de input no numérico usando try/except). Mostrar el snippet completo de la celda en español.
- Añadir celdas de explicación (markdown) antes de celdas código en español cuando aumentes la complejidad.

Preguntas útiles para pedir al autor humano cuando algo no está claro:
- ¿Quieres que convierta este notebook en script ejecutable (.py) además del .ipynb?
- ¿Deseas añadir tests automatizados o un runner simple para validar los ejercicios?

Mantén la edición contenida y fácilmente revisable (pocas celdas modificadas por PR).
