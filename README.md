# Val Martínez — Portfolio Web
# Deployable en GitHub + Cloudflare Pages

## Estructura de archivos

```
val-portfolio/
├── index.html          ← Inicio
├── index.css           ← Estilos de inicio
├── portfolio.html      ← Portfolio
├── portfolio.css       ← Estilos de portfolio
├── servicios.html      ← Servicios con paquetes
├── servicios.css       ← Estilos de servicios
├── adn.html            ← ADN / Valores
├── adn.css             ← Estilos de ADN
├── contacto.html       ← Formulario de contacto
├── contacto.css        ← Estilos de contacto
├── trabajo-minami.html ← Caso de estudio Minami World
├── trabajo.css         ← Estilos compartidos de casos de estudio
├── style.css           ← Estilos globales + tokens
├── main.js             ← JS compartido
└── _redirects          ← Reglas de Cloudflare Pages
```

## Cómo deployar en Cloudflare Pages

### Paso 1: Subir a GitHub
1. Crear repositorio en github.com (puede ser privado)
2. Subir todos estos archivos al repositorio

### Paso 2: Conectar con Cloudflare Pages
1. Ir a dash.cloudflare.com → Pages → Create a project
2. Conectar con GitHub → seleccionar el repositorio
3. Build settings:
   - Framework preset: None
   - Build command: (dejar vacío)
   - Build output directory: / (root)
4. Hacer clic en "Save and Deploy"

¡Listo! Cloudflare Pages va a publicar el sitio automáticamente.
Cada push al repositorio va a actualizar el sitio.

## Conectar formulario de contacto

Para que el formulario envíe mails reales, usá Formspree (gratis):
1. Registrarte en formspree.io
2. Crear un nuevo formulario → obtenés una URL tipo https://formspree.io/f/XXXXXXXX
3. En contacto.html, reemplazar:
   ```html
   <form id="contact-form" ...>
   ```
   por:
   ```html
   <form id="contact-form" action="https://formspree.io/f/XXXXXXXX" method="POST" ...>
   ```
4. Comentar/eliminar el setTimeout del JS que simula el envío

## Para agregar tu foto en Inicio
En index.html, dentro de `.about-photo-placeholder`, reemplazá:
```html
<div class="about-photo-placeholder" aria-label="Foto de Val">
  ...SVG placeholder...
</div>
```
por:
```html
<div class="about-photo-placeholder" aria-label="Foto de Val">
  <img src="img/val-foto.jpg" alt="Val Martínez" />
</div>
```

## Para agregar imágenes del proyecto Minami
En trabajo-minami.html, reemplazá los `.trabajo-gallery-placeholder` con:
```html
<img src="img/minami-propuesta-1.jpg" alt="Propuesta visual Minami World" />
```
