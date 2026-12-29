# EDGA-MC · Maqueta navegable (v2)

Maqueta estática del portal: **parte pública** (Inicio, Historia, Catálogo) e **ingreso con perfiles** que muestra una plataforma interna con menú lateral distinto según el perfil.

No es el sistema real: no hay base de datos, usuarios ni correos. Los datos son ilustrativos y los [marcadores] están por completar.

## Cómo verla
Abre `index.html` en el navegador. Desde *Ingresar* eliges un perfil de demostración.

## Estructura
| Archivo | Contenido |
|---|---|
| index.html, historia.html, catalogo.html | Portal público |
| ingreso.html | Pantalla de ingreso con perfiles de demostración |
| app.html | Plataforma interna: menú lateral por perfil (`app.html?rol=admin`, `supervisor`, `gestion`, `desconcentrado`, `operador`) |
| content/*.html | Pantallas internas: panel de cada perfil, inventario, transferencias, servicios, asistencias, eliminación, normativa, tablero y usuarios |
| roles.json | Menú de cada perfil |

## Publicar en GitHub Pages
Repositorio **privado** recomendado. En *Settings → Pages*, rama `main`, carpeta raíz.

## Privacidad
Nombres de personal y números de documentos internos fueron reemplazados por marcadores.
