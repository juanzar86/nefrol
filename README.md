# Cursos de nefrología

Material educativo de nefrología organizado por tema. Cada curso tiene una carpeta propia y separa sus paquetes web (`web/`) de las exportaciones SCORM (`scorm/`). Las exportaciones web extraídas se guardan en `web/extraidos/`.

## Cursos disponibles

- **Anatomía, Fisiología y Terapias de Sustitución Renal: Imágenes y Práctica Clínica**:
  - [Paquete web anterior](cursos/anatomia-fisiologia-terapias-sustitucion-renal/web/anatomia-fisiologia-y-terapias-de-sustitucion-renal-imagenes-y-practica-clinica-raw-1Jk4Hew3.zip).
  - [Nueva exportación web extraída](cursos/anatomia-fisiologia-terapias-sustitucion-renal/web/extraidos/anatomia-fisiologia-y-terapias-de-sustitucion-renal-imagenes-y-practica-clinica-raw-gFJ8Y8As/content/index.html); se conserva además la versión anterior.
  - SCORM 1.2 en `cursos/anatomia-fisiologia-terapias-sustitucion-renal/scorm/` (solo local).
- **Diálisis en Casa: Guía Completa para Familias**:
  - [Paquete web](cursos/dialisis-en-casa/web/dialisis-en-casa-guia-completa-para-familias-raw-12mTUVIE.zip).
  - [Copia web extraída](cursos/dialisis-en-casa/web/extraidos/dialisis-en-casa-guia-completa-para-familias-raw-12mTUVIE/content/index.html), coincidente con el ZIP.
  - SCORM 1.2 en `cursos/dialisis-en-casa/scorm/` (solo local).
- **Fundamentos y Prácticas Esenciales en Hemodiálisis para Enfermería**:
  - [Paquete web extraído](cursos/fundamentos-hemodialisis-enfermeria/web/extraidos/fundamentos-y-practicas-esenciales-en-hemodialisis-para-enfermeria-raw-49ECngoe/content/index.html).
  - SCORM 1.2 en `cursos/fundamentos-hemodialisis-enfermeria/scorm/` (solo local).

## Cómo abrir un curso

1. Si el paquete está en ZIP, extráelo. Si ya está en `web/extraidos/`, usa esa carpeta.
2. Sirve la carpeta raíz del paquete con un servidor web local.
3. Abre `content/index.html` desde ese servidor.

## Publicación en GitHub Pages

La página de inicio del repositorio enlaza los tres cursos. Para publicarla, ve a **Settings > Pages**, selecciona **Deploy from a branch**, elige `main` y la carpeta `/(root)`, y guarda los cambios. GitHub Pages publicará el sitio en `https://juanzar86.github.io/nefrol/`.

## Publicación y derechos

Este repositorio no incluye una licencia. Hacer público el material en GitHub no concede por sí mismo permisos para reutilizarlo, modificarlo o redistribuirlo. Añade una licencia solo si tienes autorización y quieres especificar esos permisos.

## Seguridad

Las exportaciones SCORM 1.2 están guardadas en las subcarpetas `scorm/`, pero se excluyen de Git: contienen tokens de acceso y cargan contenido alojado externamente. Revoca o rota esos tokens y genera nuevas exportaciones antes de compartir paquetes SCORM.
