# 🎨 Editor de Grafos

> SPA en un solo archivo HTML para **Editar grafos**, **generar código LaTex**, **y exportar grafos en formato JSON**.

![Stack](https://img.shields.io/badge/stack-HTML5%20%2B%20Canvas%20%2B%20JavaScript-f59e0b)
![Licencia](https://img.shields.io/badge/licencia-PolyForm%20Noncommercial%201.0.0-0ea5e9)
![Exporta](https://img.shields.io/badge/exporta-LaTeX%20%C2%B7%20JSON%20%C2%B7%20PNG-16a34a)
![Dependencias](https://img.shields.io/badge/dependencias-ninguna-764ba2)
![Versión](https://img.shields.io/badge/versi%C3%B3n-v13-667eea)

## ¿Qué es?

Una aplicación de página única (Single Page Application) que integra un editor visual de grafos en una sola página web (HTML + CSS + JavaScript, sin
servidor ni dependencias) que permite dibujar grafos sobre una malla y
exportarlos a **LaTeX/TikZ**, **JSON** y **PNG**. Está pensado como herramienta
de apoyo para teoría de grafos, matemática discreta y elaboración de figuras
para documentos académicos.

Todo el proyecto vive en un único archivo `.html`: basta abrirlo en cualquier
navegador moderno.

---

## Versión en linea

Puede utilizar completamente el editor aquí: https://gabom88.github.io/Editor-de-Grafos/

---

## ✨ Características

- **Vértices** en tres estilos: normal (relleno), punteado y "solo texto" (sin círculo).
- **Aristas** en cuatro modos:
  - recta,
  - punteada,
  - curva **manual** (eliges tú el punto de control con un tercer clic),
  - curva **planar automática**, que calcula sola un trazo que esquiva los
    demás vértices y separa aristas paralelas.
- **Modo de arrastre** para tomar una arista existente y curvarla a mano.
- **Etiquetas con teclado matemático flotante (Ω):** inserta símbolos Unicode
  (letras griegas, sub/superíndices, conjuntos, lógica, flechas, etc.) y los
  traduce automáticamente a su comando LaTeX al exportar. Incluye buscador.
- **Paleta de 21 colores** para los vértices.
- **Historial Undo/Redo** y **atajos de teclado**.
- **Exportación**:
  - **LaTeX/TikZ**: código listo para pegar en un documento. Las curvas se
    convierten de Bézier cuadrática (canvas) a Bézier cúbica (TikZ) mediante
    elevación de grado **exacta**, de modo que el resultado coincide con lo dibujado.
    Los colores se declaran con `\definecolor`.
  - **JSON**: formato de intercambio para guardar y recuperar grafos.
  - **PNG**: imagen rasterizada del lienzo.

---

## 🚀 Uso rápido

1. Descarga o clona el repositorio (o abre la [versión en línea](https://gabom88.github.io/Editor-de-Grafos/)).
2. Abre el archivo `.html` en tu navegador (doble clic; no necesita instalación).
3. Elige una herramienta en la barra lateral y dibuja sobre la malla.
4. Pulsa **Procesar** para generar el LaTeX, y **Copiar** para llevarlo a tu
   documento. También puedes **Exportar JSON / PNG**.

---

## 📐 Tutorial: cómo dibujar

Cada herramienta se elige en la barra lateral (o con su tecla numérica). El
indicador de **coordenadas** (esquina superior izquierda del lienzo) muestra en
todo momento la posición del cursor en unidades de malla, con el eje **Y hacia
arriba**. Todos los puntos se **imantan** (*snap*) al centro o a la mitad de
celda más cercana, para que sea fácil alinear los elementos.

### 1) Dibujar vértices

Herramientas: **`1` Vértice** (relleno), **`3` Texto** (sin círculo) y
**`5` Vértice punteado**.

1. *(Opcional)* Escribe la **etiqueta** en el campo *Etiqueta y Color del
   Vértice* y/o ábrelo con **Ω** para insertar símbolos matemáticos.
2. *(Opcional)* Elige un **color** en la paleta.
3. Haz **clic** en un punto de la malla: ahí se crea el vértice con la etiqueta y
   el color actuales.

> 💡 **Reaplicar color/etiqueta:** con una herramienta de vértice activa, haz
> clic sobre un vértice ya existente para asignarle el color actual (y la
> etiqueta, si escribiste alguna).
>
> ✏️ **Editar la etiqueta:** haz **doble clic** sobre un vértice para abrir un
> cuadro y cambiar su texto.
>
> ✋ **Mover un vértice:** con la herramienta **`1` Vértice**, arrástralo a otra
> posición. Las aristas conectadas lo siguen automáticamente.

### 2) Dibujar aristas rectas y punteadas

Herramientas: **`2` Arista normal** y **`4` Arista punteada**.

1. Haz **clic** en el primer extremo (un vértice o un punto libre de la malla).
2. Mueve el cursor: verás una **previsualización punteada** del trazo.
3. Haz **clic** en el segundo extremo para fijar la arista.

> Si un extremo cae sobre un vértice, la arista queda **enganchada** a él (y se
> moverá con el vértice). Si cae en un punto vacío, queda anclada a esa coordenada.

### 3) Dibujar curvas

**Curva manual — herramienta `6`** (tú decides la curvatura, con **3 clics**):

1. Clic en el **extremo A**.
2. Clic en el **extremo B**.
3. Clic en el **punto de control**: la curva se "atrae" hacia ese punto. Cuanto
   más lejos lo coloques del segmento A–B, más pronunciada será la curva.

**Curva planar automática — herramienta `7`** (la curvatura se calcula sola, con
**2 clics**):

1. Clic en el **extremo A**.
2. Clic en el **extremo B**.

El programa elige automáticamente un trazo curvo que **esquiva los demás
vértices** y, si ya existe otra arista entre los mismos nodos, la **separa** para
que no se solapen. Es ideal para representar multigrafos o para redibujar de
forma limpia un grafo con muchas conexiones.

### 4) Curvar una arista existente (arrastre)

Herramienta: **`8` Arrastre**.

1. Pasa el cursor **sobre una arista**: aparece un **tirador azul** en su punto medio.
2. **Arrastra** ese tirador: la arista se convierte en curva y su curvatura sigue
   al cursor (imantado a la malla).
3. **Suelta** para fijar la nueva forma.

Sirve tanto para curvar una arista recta como para reajustar una que ya era curva.

### 5) Borrar elementos

Herramienta: **`0` Borrar**.

- Clic sobre un **vértice** → lo elimina junto con todas sus aristas.
- Clic sobre una **arista** → elimina solo esa arista.

### 6) Deshacer y rehacer

Cualquier acción se puede revertir con **`Ctrl/Cmd + Z`** (deshacer) y
**`Ctrl/Cmd + Y`** o **`Ctrl + Shift + Z`** (rehacer).

---

## ⌨️ Atajos de teclado

| Tecla | Herramienta |
|------|-------------|
| `1` | Vértice |
| `2` | Arista normal |
| `3` | Texto (vértice sin relleno) |
| `4` | Arista punteada |
| `5` | Vértice punteado |
| `6` | Arista curva (manual) |
| `7` | Arista planar (curva automática) |
| `8` | Arrastre de arista |
| `0` | Borrar elemento |
| `Ctrl/Cmd + Z` | Deshacer |
| `Ctrl/Cmd + Y` · `Ctrl + Shift + Z` | Rehacer |

Los atajos numéricos se ignoran mientras escribes en un campo de texto, para no
interferir con la edición de etiquetas.

---

## 🧩 Generar y usar el LaTeX

Pulsa **Procesar** para volcar el código TikZ en el cuadro de salida y **Copiar**
para llevarlo a tu documento. El código usa **TikZ**, así que en el preámbulo de
tu documento incluye:

```latex
\usepackage{tikz}
```

## 🔄 Compatibilidad con la app "graph-4-coloring"

Los grafos exportados en JSON con esta herramienta, son compatibles para ser procesados y analizados por https://github.com/gabom88/graph-4-coloring, para determinar su 4 coloreo.

El importador de JSON **autodetecta el formato** del archivo, sin que tengas que indicar nada:

| Formato | Cómo se reconoce | Conversión al importar |
|---|---|---|
| **Nativo del editor** | tiene `version`; coordenadas en píxeles (eje Y hacia abajo); aristas con `startId`/`endId` | se carga tal cual |
| **App "Planar"** | sin `version`; trae `meta`/`layer`; aristas con `a`/`b`; coordenadas en unidades de malla (eje Y hacia arriba) | se invierte el eje Y, se escala de malla a píxeles y se omiten las aristas *virtuales* (diagonales de la triangulación automática) |

De este modo cada editor puede **abrir los archivos del otro**, traduciendo el
formato en la frontera (al importar/exportar) sin alterar su lógica interna.

> Nota: el editor permite cruces, aristas paralelas y multigrafos. Al llevar un
> grafo a una herramienta de grafo *planar simple*, conviene tener en cuenta que
> esos casos pueden requerir limpieza según la herramienta de destino.

---

---

## 📁 Estructura del repositorio

```
.
├── Editor_de_grafos_v13_comentado.html   # Aplicación (código comentado)
├── README.md                             # Este archivo
└── LICENSE                               # PolyForm Noncommercial License 1.0.0
```

El archivo HTML está **íntegramente comentado** (HTML, CSS y JavaScript) para
facilitar su estudio y mantenimiento.

---

## 📜 Licencia

Este proyecto se distribuye bajo la **PolyForm Noncommercial License 1.0.0**.

En resumen: puedes **usar, copiar, modificar y compartir** el software para
**cualquier propósito no comercial** (estudio personal, investigación, docencia,
organizaciones sin ánimo de lucro, instituciones educativas o gubernamentales,
etc.). **No** se permite el uso con fines comerciales.

El texto completo y vinculante está en el archivo [`LICENSE`](./LICENSE) y en
<https://polyformproject.org/licenses/noncommercial/1.0.0>. Este resumen es solo
informativo y no sustituye a los términos de la licencia.

---

**Copyright © 2026 Gabriel Barradas**.
