# FORM-IC-01 · Arquitectura orientada a eventos en Loop

Este borrador documenta la asistencia de Codex y conserva las capturas originales aportadas por el estudiante.

El archivo principal es `main.tex`. Las referencias se cargan desde `referencias.bib`. Durante la compilación, LaTeX recorta y marca los fragmentos visibles de `evidencias/loop-costos.png` y `evidencias/loop-cpu.png`.

## Compilación

Se requiere una distribución de LaTeX con `pdflatex` y `biber`, como MiKTeX o TeX Live. Instala los paquetes `babel` con soporte de español, `geometry`, `graphicx`, `xcolor`, `hyperref`, `csquotes`, `biblatex` y `biblatex-ieee`.

Ejecuta estos comandos desde la raíz del repositorio, en el orden indicado.

    pdflatex -interaction=nonstopmode -halt-on-error main.tex
    biber main
    pdflatex -interaction=nonstopmode -halt-on-error main.tex
    pdflatex -interaction=nonstopmode -halt-on-error main.tex

El archivo `main.pdf` es el PDF compilado del informe.
