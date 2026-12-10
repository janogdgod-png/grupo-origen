# Grupo Origen · Sitio web del proyecto

Search Fund veterinario · Madrid. Proyecto académico multidisciplinar (IPE, DASP, SASP).

## Qué contiene

| Archivo | Qué es |
|---|---|
| `index.html` | Página principal de Grupo Origen (es la que se abre con el enlace) |
| `empleo.html` | Portal de empleo con las 4 ofertas |
| `presentacion.html` | Presentación para inversores (se navega con las flechas del teclado) |
| `matriz-riesgos.html` | Matriz de riesgos laborales sanitarios, interactiva |
| `assets/` | Isotipo y favicon usados por las páginas |
| `assets/logos/` | Logotipos en PNG de alta resolución (horizontal, fondo oscuro, vertical con lema, isotipo) |

## Cómo publicarlo con GitHub Pages (sin instalar nada)

1. Crea una cuenta gratuita en <https://github.com>.
2. Arriba a la derecha pulsa **+ → New repository**. Ponle un nombre corto, por ejemplo `grupo-origen` (irá en el enlace), márcalo como **Public** y pulsa **Create repository**.
3. En el repositorio vacío pulsa **uploading an existing file**. Descomprime este ZIP y arrastra **el contenido** de la carpeta (los 4 `.html`, el `README.md` y la carpeta `assets`), no el ZIP. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Build and deployment* elige **Source: Deploy from a branch**, **Branch: main** y carpeta **/(root)**, y pulsa **Save**.
5. En uno o dos minutos tu web estará en:
   `https://TU-USUARIO.github.io/grupo-origen/`
   Ese es el enlace que puedes compartir.

## Cómo ir actualizándola

- **Cambio pequeño:** abre el archivo en GitHub, pulsa el icono del lápiz (**Edit this file**), cambia el texto y pulsa **Commit changes**.
- **Versión nueva de una página:** **Add file → Upload files**, sube el archivo con **el mismo nombre** (por ejemplo `empleo.html`) y confirma. Sustituye al anterior.
- **Página nueva** (por ejemplo la Fase 3): súbela con un nombre en minúsculas y sin espacios (`viabilidad.html`) y enlázala desde `index.html`.
- Los cambios tardan uno o dos minutos en verse. Si no los ves, recarga con **Ctrl + F5** (o **Cmd + Mayús + R** en Mac).

## Notas

- Un repositorio público significa una web pública: cualquiera con el enlace puede verla y los buscadores podrían indexarla.
- Los formularios (contacto y candidaturas) son de demostración: no envían datos.
- El pie de página indica que es un proyecto académico con contenido ficticio, para que nadie confunda las ofertas con reales. Puedes quitarlo cuando consideres.
- Las tipografías (Cormorant Garamond e Inter) se cargan desde Google Fonts, así que hace falta conexión a internet para verlas.
