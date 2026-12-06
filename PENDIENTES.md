# Pendientes de la Práctica 5 (lista de trabajo; no se sube a GitHub)

Para que no se suba: `echo PENDIENTES.md >> .git/info/exclude`

## Antes que nada

- [ ] **La fecha límite del enunciado era el 17 de noviembre de 2026.** Se tomará como hora de entrega la de la etiqueta `practica5`, y el enunciado dice que no se aceptan entregas fuera de tiempo. Conviene avisar al profesor antes de crear la etiqueta.

## Solo tú puedes hacerlos

- [ ] **Salidas de `pytest -q` en los tres contenedores** (`evidencias/practica5/pytest_py311.txt`, `pytest_py312.txt`, `pytest_py313.txt`) y **captura del CI en verde**, como en `evidencias/practica3/`. Localmente (Windows, Python 3.13.5, sin Docker) corrieron 1,402 pruebas, todas verdes: está en `evidencias/practica5/pytest_local_py313.txt`.
- [ ] **Capturas «oficiales» de la ventana de JFLAP**, si el profesor las quiere de pantalla y no de los paneles. Las imágenes de `evidencias/practica5/jflap/` las genera `herramientas/jflap_capturas_practica5.js` dibujando los propios paneles de JFLAP 7.1 (`LambdaPane`, `UnitPane`, `UselessPane`, `ChomskyPane` y el diálogo de *Test for Grammar Type*) sobre una imagen: son reales, pero no son capturas de pantalla de la ventana principal. Cada `.jff` de `gramaticas/` se abre con *File → Open* en JFLAP.
- [ ] **Captura del *CYK Parse* de la interfaz de JFLAP con el árbol de derivación** (el enunciado pide «muestre su árbol de derivación»). El panel de JFLAP necesita que se escriba la cadena y se avance a mano, y no se logró automatizarlo (se intentó con `CYKParsePane`: aceptaba la cadena pero dejaba el árbol incompleto). Pasos: abrir `gramaticas/<clave>_original.jff` → *Input → CYK Parse* → escribir la cadena (`aaabb` para 341, `abababb` para 343, `aacbb` para la propia) → *Start* y *Step* hasta el final → capturar. El árbol que sí se documenta, calculado por este repositorio, está en `docs/practica5/01-chomsky-jflap.md`.
- [ ] **Captura de *Multiple Brute Force Parse*** en la interfaz de JFLAP (opcional): los resultados de las diez cadenas por gramática ya están en `evidencias/practica5/jflap_salida.txt`, obtenidos con la clase `BruteParser`.
- [ ] **Verificar contra tu ejemplar** los dos números de sección que se citan de memoria: Hopcroft y Ullman (1979), sección 4.6, para la Forma Normal de Greibach (`docs/practica5/02-greibach-bnf.md` y `docs/bibliografia.md`), y Sipser (2012), teorema 2.9, para la Forma Normal de Chomsky con `S → λ` (`docs/practica5/01-chomsky-jflap.md`). Mismo pendiente que ya tenían las Prácticas 3 y 4 para otras secciones.
- [ ] **Probar a mano el arrastre en tu equipo** (Docker + navegador): se probó en el navegador integrado de esta herramienta y con eventos simulados en pytest, no con una prueba automatizada de interfaz.

## Comprobaciones antes de crear la etiqueta

- [ ] La carpeta de esta práctica todavía **no es un repositorio de Git** (se copió desde la Práctica 4 sin su historial). Comandos sugeridos, para correr tú desde esta carpeta:
  ```powershell
  git init -b main
  git remote add origin https://github.com/DIEM1310/Teoria_Computacion_4CV4_Practica_5.git
  git fetch origin
  git reset origin/main
  git switch -c feature/practica5
  git add -A
  git status
  ```
  Revisa `git status` antes de confirmar: no debe aparecer `PENDIENTES.md`, `salidas/`, `.claude/` ni archivos `.zip` o `.rar`.
- [ ] El CI de `main` está en verde con las tres versiones de Python.
- [ ] `git tag -a practica5 -m "Entrega de la Practica 5"` y `git push origin practica5`.
- [ ] En la plataforma se sube la dirección del repositorio y el nombre de la etiqueta (`practica5`).

## Cómo repetir lo que hizo JFLAP

Necesita Java 8 (se usó el `jjs` de `C:\Program Files\Java\jre1.8.0_503\bin`) y `JFLAP7.1.jar` (se usó el de `C:\Users\psdie\OneDrive\Escritorio`). Desde la raíz del repositorio:

```powershell
python herramientas/generar_practica5.py
& "C:\Program Files\Java\jre1.8.0_503\bin\jjs.exe" -J-Djava.awt.headless=true -J-Dfile.encoding=UTF-8 -cp "C:\Users\psdie\OneDrive\Escritorio\JFLAP7.1.jar" herramientas/jflap_practica5.js > evidencias/practica5/jflap_salida.txt
& "C:\Program Files\Java\jre1.8.0_503\bin\jjs.exe" -J-Dfile.encoding=UTF-8 -cp "C:\Users\psdie\OneDrive\Escritorio\JFLAP7.1.jar" herramientas/jflap_capturas_practica5.js
python herramientas/generar_docs5.py
```

(El segundo comando tarda varios minutos: el *Brute Force Parse* de JFLAP es lento con las gramáticas transformadas. El tercero abre ventanas de JFLAP un momento. `generar_docs5.py` vuelve a escribir `docs/practica5/01-...` y `02-...`; `03-visualizacion.md` está escrito a mano. Si repites el segundo comando, guarda también `jflap_capturas_salida.txt`, que lee `generar_docs5.py`: `... herramientas/jflap_capturas_practica5.js | Select-String -NotMatch "^CAPTURA" > evidencias/practica5/jflap_capturas_salida.txt`.)

## Notas

- `requirements.txt` y el entorno de Docker no cambiaron respecto de la Práctica 4. En Windows nativo `pip install -r requirements.txt` sigue fallando por `uvloop`; localmente se usó `flet==0.86.5` y `fastapi==0.142.2` instalados a mano (ver la Práctica 4).
- `src/dibujo.py` (SVG) se conserva solo para exportar el diagrama; ahora usa las posiciones de `src/lienzo.py`.
