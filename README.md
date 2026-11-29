# FORM-IC-01 · Arquitectura orientada a eventos en Loop

Este repositorio contiene un borrador asistido por IA. La captura anotada y la revisión de autoría están pendientes.

El archivo principal es `main.tex`. Las referencias se cargan desde `referencias.bib` y la captura anotada se guarda en `evidencias/loop-anotada.png`.

## Compilación

Se requiere una distribución de LaTeX con `pdflatex` y `biber`, como MiKTeX o TeX Live. Instala los paquetes `babel` con soporte de español, `geometry`, `graphicx`, `hyperref`, `csquotes`, `biblatex` y `biblatex-ieee`.

Ejecuta estos comandos desde la raíz del repositorio, en el orden indicado.

    pdflatex -interaction=nonstopmode -halt-on-error main.tex
    biber main
    pdflatex -interaction=nonstopmode -halt-on-error main.tex
    pdflatex -interaction=nonstopmode -halt-on-error main.tex

El archivo `main.pdf` es el PDF compilado del informe.
