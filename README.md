# Ingeniería de Requerimientos (ISR-401) — Portafolio

Estudiante: Rivera Suarez Jonathan Javier · 4.º nivel · Paralelo B

Cada evaluación está en su propia carpeta. Las fotografías de las hojas escritas a mano están en `evidencias/` dentro de cada carpeta.

## Requisitos para compilar

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` (TeX Live 2023 o superior, o MiKTeX) |
| Orden | `pdflatex main.tex` dos veces (la segunda pasada resuelve tablas largas y el total de páginas) |

## EV-PRAC-01 · Evaluación de la Unidad I

- Archivo principal: `EV-PRAC-01/main.tex` → salida `EV-PRAC-01/main.pdf`
- Dependencias: `inputenc`, `fontenc`, `geometry`, `array`, `longtable`, `xcolor`, `hyperref`

```bash
git clone https://github.com/jriveras4-cmyk/ISR-401-Ingenieria-Requerimientos.git
cd ISR-401-Ingenieria-Requerimientos/EV-PRAC-01
pdflatex main.tex
pdflatex main.tex
```

## EV-PRAC-02 · Evaluación práctica 02

- Archivo principal: `EV-PRAC-02/main.tex` → salida `EV-PRAC-02/main.pdf`
- Archivo adicional: `EV-PRAC-02/logo-uteq.png` (logo de la portada)
- Dependencias: `inputenc`, `fontenc`, `mathptmx`, `geometry`, `graphicx`, `array`, `longtable`, `colortbl`, `xcolor`, `fancyhdr`, `lastpage`, `needspace`, `hyperref`

```bash
git clone https://github.com/jriveras4-cmyk/ISR-401-Ingenieria-Requerimientos.git
cd ISR-401-Ingenieria-Requerimientos/EV-PRAC-02
pdflatex main.tex
pdflatex main.tex
```

En Overleaf: subir la carpeta de la evaluación, compilador **pdfLaTeX**, documento principal `main.tex`.
