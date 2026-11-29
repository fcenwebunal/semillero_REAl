# CLAUDE.md — Semillero REAl

Bitácora y contexto del proyecto para futuras sesiones de trabajo con Claude Code en esta carpeta.

## Qué es este proyecto

Sitio web estático (una sola página, `index.html` autocontenido con CSS embebido) del semillero
intersedes REAl (Representaciones de Estructuras Algebraicas), Universidad Nacional de Colombia
(sedes Bogotá y Manizales).

- `index.html` — página completa (HTML + CSS + JS inline, sin build step).
- `content.md` — borrador/esquema de contenido original del sitio.
- `resources/` — imágenes y recursos:
  - `resources/people/` — fotos circulares de integrantes y profesores, recortadas a cuadrado
    (320×320 los placeholders, 480×480 las reales) y centradas en el rostro.
  - `resources/logodoctex/` — fuente LaTeX del logo (`logoREAl.tex`) y artefactos de compilación
    (ignorados en git salvo el `.tex` y el `.pdf`).
  - `resources/other/` — fotos/logos varios aún sin usar en el sitio.
- `video/` — video de presentación del semillero que usa su página en fcen.unal.edu.co
  (https://fcen.unal.edu.co/semillero-real/): `semillero_real_video.mp4` (versión web, 720×1280,
  ~19 MB, archivo normal de git) y `semillero_real_video.jpg` (su portada). Vercel los sirve en
  https://semilleroreal.vercel.app/video/. El original (1080×1920, 293 MB) está en
  `video/original/` con **Git LFS** solo como copia maestra: `.vercelignore` lo deja fuera del
  despliegue, porque Vercel no sirve archivos LFS sin activarlo y servirlo gastaría la cuota de LFS.

## Despliegue

- Repo GitHub: https://github.com/fcenwebunal/semillero_REAl.git (rama `main`).
- Cuenta con acceso: Juanma0247.
- Vercel: el repo está conectado a un proyecto de Vercel que publica en
  https://semilleroreal.vercel.app — cada push a `main` dispara un deploy automático. No hay
  configuración de build: es HTML estático servido tal cual.

## Flujo de trabajo

- Después de cada modificación de código en esta carpeta, hacer commit y push a `main` (el repo
  está conectado a GitHub, así que aplica la regla global del usuario de commitear sin que lo pida
  cada vez).
- Añadir una entrada breve a la sección "Bitácora" de abajo por cada sesión de cambios relevante.

## Notas de diseño / convenciones

- No hay framework ni build step: todo vive en `index.html`, editable directamente. Tokens de
  diseño (colores, tipografías, espaciados) están en `:root` al inicio del `<style>`.
- Fotos de personas: recorte cuadrado centrado en el rostro antes de subir. Las fotos "reales" que
  llegan (profesores, integrantes) casi siempre vienen sin encuadrar — de cuerpo completo o de
  ambiente. Si no vienen pre-recortadas: corregir orientación EXIF con
  `PIL.ImageOps.exif_transpose` y recortar manualmente un cuadrado centrado en la cara antes de
  redimensionar. Esto evita que `object-fit: cover` corte mal la cara dentro del círculo del
  avatar cuando la persona no está centrada en la foto original.
- La sección "Profesores" (`#quienes-somos`) usa el componente `.person.is-lead`, con un
  `<span class="role">` (color magenta) entre el nombre y el departamento/sede.

## Bitácora

### 2026-08-29
- Se reemplazaron los 3 profesores de ejemplo (placeholder, nombres ficticios) de la sección
  "Profesores" por los 4 líderes reales del semillero, con foto, cargo, departamento y sede:
  - Dr. Gonzalo Medina — Director — Depto. de Matemáticas y Estadística, Sede Manizales.
  - Dra. Ivon Dorado — Codirectora — Depto. de Matemáticas, Sede Bogotá.
  - Dr. Claudio Rodríguez — Codirector — Depto. de Matemáticas, Sede Bogotá.
  - Dra. Mindy Huerta — Profesora participante internacional — Facultad de Ciencias, UNAM,
    Ciudad de México.
  - Fotos originales eran de cuerpo completo/ambiente (no headshots); se corrigió orientación
    EXIF y se recortaron a cuadrado centrado en el rostro con Pillow antes de guardarlas en
    `resources/people/{gonzalo-medina,ivon-dorado,claudio-rodriguez,mindy-huerta}.jpg`.
  - Se añadió la clase `.person .role` al CSS para mostrar el cargo en magenta entre el nombre y
    el departamento/sede.
- Se inicializó el repositorio git de esta carpeta y se conectó como remoto
  `origin` a https://github.com/fcenwebunal/semillero_REAl.git (rama `main`), primer push con
  todo el contenido existente del sitio.
- Se rediseñaron las tarjetas de "Profesores": en vez de avatar circular pequeño (estilo perfil),
  ahora la foto ocupa todo el ancho de la tarjeta en formato retrato (`aspect-ratio: 4/5`,
  esquinas cuadradas). Se reemplazó `.avatar` (span circular) por `.person-photo` +
  `.person-info` dentro de `.person`; la clase `is-lead` ya no se usa (todas las tarjetas de esta
  sección son de líderes). Las 4 fotos se re-recortaron a 900×1125 (ratio 4:5) mostrando más
  contexto ambiental de cada foto original en vez de solo la cara.

### 2026-11-29
- Se agregó `video/` con el video de presentación del semillero para la página v3 de
  fcen.unal.edu.co (ventana emergente al entrar y video dentro de la página). Versión web
  comprimida con ffmpeg (H.264 CRF 26, 720×1280, AAC 128k, `+faststart`) y portada del cuadro
  0,6 s. El original va con Git LFS (`.gitattributes`) y fuera de Vercel (`.vercelignore`).
