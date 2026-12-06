# Práctica 5: formas normales de Chomsky y de Greibach con JFLAP y visualización de autómatas en el software interactivo

Instituto Politécnico Nacional · Escuela Superior de Cómputo

| Dato | Valor |
|---|---|
| Alumno | Diego Polo Santoscoy |
| Boleta | 2025630828 |
| Grupo | 4CV4 |
| Carrera | Ingeniería en Sistemas Computacionales (plan 2020) |
| Unidad de aprendizaje | Teoría de la Computación |
| Profesor | Gabriel Hurtado Avilés |
| Fecha límite de entrega | 17 de noviembre de 2026 |
| Etiqueta de Git | `practica5` |

## Objetivo

Transformar gramáticas independientes del contexto a las formas normales de Chomsky y de Greibach (con JFLAP y a mano), y ampliar el software interactivo para dibujar autómatas sobre un lienzo y mostrar su funcionamiento paso a paso.

## Índice de la práctica

| Ejercicio | Documento |
|---|---|
| 1. Forma Normal de Chomsky con JFLAP (ejercicios 341 y 343 de la Lista 5 y una gramática propia con producciones λ, unitarias y símbolos inútiles) | [docs/practica5/01-chomsky-jflap.md](docs/practica5/01-chomsky-jflap.md) |
| 2. Forma Normal de Greibach (ejercicio 344 y la gramática propia), Forma de Backus-Naur y comparación de las tres formas | [docs/practica5/02-greibach-bnf.md](docs/practica5/02-greibach-bnf.md) |
| 3. Visualización de autómatas: dibujo sobre el lienzo, arrastre de estados y simulación gráfica | [docs/practica5/03-visualizacion.md](docs/practica5/03-visualizacion.md) |
| Bibliografía | [docs/bibliografia.md](docs/bibliografia.md) |

Los archivos de JFLAP de esta práctica están en [gramaticas/](gramaticas/) (formato `.jff`, uno por etapa: original, Forma Normal de Chomsky, Forma Normal de Greibach y la Forma Normal de Chomsky que calcula JFLAP). Los resultados de las clases de JFLAP 7.1 están en [evidencias/practica5/jflap_salida.txt](evidencias/practica5/jflap_salida.txt).

## Repositorio anterior

El entorno de contenedores, el núcleo del autómata, los formatos de archivo, los algoritmos de las prácticas 3 y 4 y la interfaz se continúan aquí sin cambios; lo nuevo es `src/gramaticas.py`, `src/lista5.py`, `src/lienzo.py` y `src/lienzo_flet.py`, y que la interfaz (`src/app.py`) dibuja ahora sobre el lienzo de Flet en lugar de mostrar una imagen SVG. Repositorio de la Práctica 4: <https://github.com/DIEM1310/Teoria_Computacion_4CV4_Practica_4>

## Cómo levantar el entorno y ejecutar las pruebas

Hace falta **Docker Desktop** encendido. La interfaz usa **Flet 0.86.5** (versión fijada en [requirements.txt](requirements.txt)). Hay tres contenedores, uno por versión de Python (3.11, 3.12 y 3.13). Los comandos se ejecutan desde la carpeta `entorno/`:

| Para... | Comando |
|---|---|
| Construir las tres imágenes | `docker compose build` |
| Ejecutar las pruebas en cada contenedor | `docker compose run --rm py311 pytest -q`, y lo mismo con `py312` y `py313` |
| Abrir el simulador | `docker compose up py312` y abrir http://localhost:8550 en el navegador |
| Apagar y limpiar | `docker compose down` |

Las mismas pruebas se ejecutan en GitHub Actions con las tres versiones de Python en cada confirmación y en cada Pull Request ([.github/workflows/pruebas.yml](.github/workflows/pruebas.yml)).

## Uso de las funciones nuevas de la Práctica 5

### Dibujo de autómatas y simulación gráfica (Ejercicio 3)

Todas las pestañas que muestran un autómata lo dibujan ahora sobre un lienzo de Flet (`flet.canvas`): *Definición*, *Simulación*, *Conversiones*, *Expresión → autómata* y *Validadores*.

| Función | Cómo se usa |
|---|---|
| Reubicar un estado | Arrastrarlo con el ratón (o con el dedo). Las flechas, los ciclos y sus etiquetas se recalculan al instante; dos estados nunca quedan encimados ni con la misma posición. La posición queda guardada en el autómata: sobrevive a avanzar y retroceder en la simulación y se escribe en el `.jff` al guardarlo |
| Ver el autómata original y el obtenido por una conversión | *Conversiones* → cualquier botón de conversión (quitar λ, convertir a AFD, minimizar, quitar inaccesibles): el original queda a la izquierda y el resultado a la derecha, los dos reubicables |
| Simular paso a paso | *Simulación* → escribir la cadena → «Paso a paso» y recorrerla con las flechas (al inicio, anterior, siguiente, al final). En cada paso se resaltan el estado actual (o el conjunto de estados activos en un AFN o AFN-λ) y las transiciones usadas, y se muestran la parte leída, la que falta por leer y, al terminar, si la cadena se acepta o se rechaza |
| Ver los pasos de la construcción de Thompson | *Expresión → autómata* → «Construir AFN-λ» y recorrer las piezas con las flechas, ya dibujadas en el lienzo |

El diagrama también se puede guardar como imagen en *Archivos* → «Guardar diagrama (.svg)»: usa las mismas posiciones que el lienzo.

### Gramáticas y formas normales (Ejercicios 1 y 2)

Se usan desde Python (con `src/` en la ruta); no tienen pantalla propia, porque el enunciado pide JFLAP para esta parte:

```python
import gramaticas as G
import lista5

g = lista5.EJERCICIOS["propia"].gramatica()            # o G.Gramatica.desde_texto("S -> aSb | AB\nA -> cA | λ ...")
etapas, cnf = g.a_cnf()                                # λ, unitarias, inútiles, terminales y binarización
for titulo, gramatica in etapas:
    print(titulo, gramatica, sep="\n")
tabla, acepta, arbol = cnf.cyk("aacbb")                # CYK con árbol de derivación
print(arbol.en_texto())
pasos, gnf = g.a_gnf()                                 # Forma Normal de Greibach (método de Paull)
print(g.a_bnf())                                       # Forma de Backus-Naur
```

Para repetir lo que hizo JFLAP (Java 8 y `JFLAP7.1.jar`; desde la raíz del repositorio):

```powershell
python herramientas/generar_practica5.py
jjs -J-Djava.awt.headless=true -J-Dfile.encoding=UTF-8 -cp RUTA\JFLAP7.1.jar herramientas/jflap_practica5.js
```

## Notación aceptada por el analizador de expresiones

Sin cambios desde la Práctica 4: `+` para la unión, la yuxtaposición para la concatenación, `*` para la cerradura de Kleene, `λ` para la palabra vacía, `∅` para el lenguaje vacío y paréntesis para agrupar.

## Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `src/lienzo.py` | Cálculo del dibujo (posición inicial de los estados, geometría de flechas y ciclos, arrastre) y simulación gráfica; no depende de Flet |
| `src/lienzo_flet.py` | Pinta esa escena en un `flet.canvas.Canvas` y atiende el arrastre |
| `src/gramaticas.py` | Gramáticas independientes del contexto: Earley, λ, unitarias, inútiles, Chomsky, CYK, Greibach, BNF y archivos `.jff` |
| `src/lista5.py` | Las gramáticas de la práctica y sus cadenas de prueba |
| `src/app.py`, `src/controlador.py`, `src/dibujo.py` | Interfaz con Flet (ahora sobre el lienzo), lógica de la interfaz y exportación a SVG |
| `src/automata.py`, `src/expresiones.py`, `src/validadores.py`, `src/formatos.py`, `src/lenguajes.py`, `src/ejercicios.py`, `src/construcciones.py` | Núcleo de las prácticas anteriores, sin cambios |
| `tests/test_lienzo.py` | Posiciones únicas, geometría, arrastre, que lo resaltado coincide con el recorrido del simulador y que el veredicto coincide con el de las prácticas anteriores |
| `tests/test_gramaticas.py` | Equivalencia de cada transformación con el reconocedor de Earley, CYK, Greibach y BNF |
| `tests/` | El resto de las pruebas con pytest (Prácticas 3 y 4 sin cambios, salvo las del recuadro del diagrama) |
| `gramaticas/` | Gramáticas de la práctica en `.jff` |
| `automatas/` | Autómatas de las prácticas anteriores |
| `docs/practica5/` | Documentos de esta práctica, en Markdown |
| `evidencias/practica5/` | Salida de las clases de JFLAP, capturas del software y salidas de pytest |
| `herramientas/generar_practica5.py`, `herramientas/jflap_practica5.js` | Generan los `.jff` y repiten con JFLAP 7.1 las transformaciones y las pruebas de cadenas |

## Formatos de archivo y convención para λ

Sin cambios desde la Práctica 3: el simulador lee y escribe `.jff` (formato de JFLAP), `.json` y `.xml`; la transición λ se escribe con la cadena vacía como símbolo leído. Las gramáticas de esta práctica usan el `.jff` de gramática de JFLAP: un `<production>` por producción, la primera es la del símbolo inicial y la cadena vacía es `<right/>`.

## Entrega

La entrega se identifica con la etiqueta de Git `practica5`.
