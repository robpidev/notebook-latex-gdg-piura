# notebook-latex-gdg-piura

Proyecto que combina un documento LaTeX con análisis de datos en Jupyter: NotebookLM aporta fuentes y citas, Jupyter analiza Excel/CSV y exporta tablas `.tex`, y LaTeX ensambla el PDF final.

```text
 ~/dev/tex/gdg
    img                              
    notebooks                        
    main.tex                         
   (3 hidden items)
```

## 1. Instalaciones en Windows

### 1.1 Instalar OpenCode con winget

```powershell
winget source update
winget install --id Anomaly.OpenCode -e
opencode --version
```

Si winget no encuentra el paquete, actualiza la lista con `winget source update` o instala el binario standalone desde [opencode.ai](https://opencode.ai) (también disponible con `npm install -g @opencode/cli`).

### 1.2 Instalar MiKTeX, uv, Perl y VS Code con winget

```powershell
winget install --id MiKTeX.MiKTeX -e
winget install --id astral-sh.uv -e
winget install --id StrawberryPerl.StrawberryPerl -e
winget install --id Microsoft.VisualStudioCode -e
```

Después de instalar, cierra y vuelve a abrir la terminal y actualiza MiKTeX:

```powershell
miktex packages update
```

- **MiKTeX**: compila los `.tex` (junto con `latexmk` y `biber`, configurados en `.latexmkrc`).
- **uv**: gestiona los entornos de Python usados en los notebooks.
- **Perl (Strawberry Perl)**: lo necesita `latexindent` para formatear el código LaTeX.
- **VS Code**: editor donde se trabaja el proyecto.

**Opción con prompt**: abre Opencode en la carpeta del proyecto y pega:

> Instala en Windows, usando winget, MiKTeX, uv, Strawberry Perl y Visual Studio Code. Verifica con `winget list` y dime qué queda pendiente.

### 1.3 Extensiones para VS Code

```powershell
code --install-extension ms-python.python
code --install-extension James-Yu.latex-workshop
code --install-extension ms-toolsai.jupyter
```

- **Python**: lenguaje y entornos para el análisis de datos.
- **LaTeX Workshop**: compila y muestra el PDF dentro de VS Code.
- **Jupyter Notebook**: abre y ejecuta los `.ipynb`.

## 2. Abrir Opencode y árbol de archivos

```powershell
cd %USERPROFILE%\dev\tex\gdg
opencode
```

Estructura del repositorio (más estructurada que la vista inicial):

```text
gdg/
├── img/                 imágenes usadas en el documento (fenomeno-de-El-Nino.webp)
├── notebooks/           análisis en Jupyter
│   └── data/            datos crudos (temperature.csv)
├── p1-obj/              Parte 1: objetivos (general.tex, mod.tex, particular.tex)
├── p2-theory/           Parte 2: marco teórico (figure.tex, mod.tex, table.tex)
├── main.tex             documento raíz de LaTeX
├── introduction.tex     introducción del documento
├── references.bib       bibliografía en formato BibTeX
├── .latexmkrc           latexmk → PDF, motor biber, salida en build/
└── .gitignore           ignora la carpeta build/
```

Los «3 hidden items» de la vista inicial son `.git`, `.gitignore` y `.latexmkrc`.

## 3. NotebookLM

Herramienta web de Google: subes fuentes (artículos, PDFs, apuntes) y obtienes resúmenes, preguntas y citas. No requiere instalación. Aquí se usa para investigar y destilar información hacia LaTeX y hacia `references.bib`.

## 4. references.bib

Base de datos BibTeX: cada entrada tiene una clave que se cita desde los `.tex` con `\cite{clave}`. El archivo `.latexmkrc` define `biber` como motor de bibliografía.

```bibtex
@article{clave2024,
  author  = {Apellido, Nombre},
  title   = {Título del artículo},
  journal = {Revista},
  year    = {2024}
}
```

Los metadatos de las citas se toman de NotebookLM y las citas se conectan directamente con LaTeX.

## 5. Diagrama

```mermaid
graph LR
  N[NotebookLM<br/>fuentes, resúmenes y citas] -->|citas directas| L[LaTeX<br/>main.tex → PDF]
  B[references.bib] -->|biber| L
  N -.->|metadatos| B
  J[Jupyter Notebook<br/>análisis de Excel / CSV] -->|tablas .tex| L
  L --> T[p2-theory/table.tex]
  D[(Excel / CSV)] --> J
```

Las citas de NotebookLM llegan directo a LaTeX mediante `\cite{clave}`; `references.bib` es el archivo donde `biber` las resuelve.

**Qué hace cada programa instalado**

- **OpenCode**: agente que crea y edita archivos del proyecto desde la terminal.
- **winget**: gestor de paquetes de Windows para instalar las herramientas.
- **MiKTeX**: distribución de LaTeX que compila el documento.
- **Perl (Strawberry)**: ejecuta `latexindent` para formatear los `.tex`.
- **uv**: crea y gestiona entornos de Python para los notebooks.
- **VS Code**: editor de código, con LaTeX Workshop (PDF) y Jupyter (notebooks).
- **Jupyter Notebook**: analiza datos de Excel/CSV con pandas y **exporta las tablas resultantes a formato `.tex`** (`df.to_latex()`), que se incluyen en el documento con `\input{p2-theory/table.tex}`.
- **NotebookLM**: investiga las fuentes y entrega resúmenes y citas para el documento.
