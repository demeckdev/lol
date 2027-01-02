# Leads al Toque

Landing del asistente de WhatsApp para inmobiliarias de Emiliano Decker.

- Sitio publicado: https://leads-al-toque.netlify.app
- Netlify: https://app.netlify.com/projects/leads-al-toque
- ID del sitio: `b7411b58-c265-4600-84d8-8a948260790a`

## Archivos

- `index.html`: contenido de la página. Cada sección está marcada con un comentario.
- `styles.css`: estilos, primero para celular y después para pantallas más grandes.
- `404.html`: página de error.
- `robots.txt` y `sitemap.xml`: archivos para Google.
- `assets/`: video de la demo, portada del video, imagen para compartir el link, íconos y tipografía Inter (licencia incluida).
- `CLAUDE.md`: reglas para editar con Claude Code.
- `netlify.toml`: configuración de publicación en Netlify.
- `_headers`: encabezados de seguridad y caché.

## Secciones

1. **Hero:** título principal, bajada y botones de contacto.
2. **Demo (`#demo`):** video vertical de 67 segundos y transcripción de la conversación. En pantallas grandes se muestra al lado del hero.
3. **Problemas (`#consultas`):** cinco consultas que se enfrían cuando no se contestan a tiempo.
4. **Cómo funciona (`#como-funciona`):** cuatro pasos del asistente.
5. **Qué recibe la inmobiliaria (`#que-recibis`):** planilla, propiedades, alertas y derivación a un asesor. La planilla es un ejemplo.
6. **Preguntas frecuentes (`#preguntas`):** diez preguntas desplegables. La de la página web tiene el link a la web de ejemplo.
7. **Contacto final (`#contacto`):** invita a escribir por Instagram o por mail.

El contacto principal es Instagram (@leadsaltoque1) y el secundario es el mail. Si cambiás alguno, actualizá todas sus apariciones en `index.html`, incluido el pie de página.

Si cambiás el video, actualizá también la portada y la transcripción.

## Palabras clave

Las que aparecen en el autocompletado de Google Argentina (enero de 2027) y usa la página: "chatbot para inmobiliarias", "chatbot whatsapp inmobiliaria", "ia para inmobiliarias", "agente ia para inmobiliarias" e "inteligencia artificial para inmobiliarias".

## Ver la página en tu computadora

Abrí `index.html` en el navegador o corré:

```bash
python3 -m http.server 8000
```

Después entrá a http://localhost:8000. No necesita instalar dependencias.

## Publicar en Netlify

Con Netlify CLI, desde la carpeta del proyecto:

```bash
npx netlify-cli login
npx netlify-cli deploy --prod --build --site b7411b58-c265-4600-84d8-8a948260790a
```

El login solo hace falta la primera vez. Para una vista previa, usá el mismo comando sin `--prod`.

También se puede publicar con el conector de Netlify usando el mismo ID del sitio.

Netlify copia solamente `index.html`, `404.html`, `styles.css`, `robots.txt`, `sitemap.xml`, `favicon.ico`, `_headers` y `assets/` a la carpeta `public/`, que no se guarda en Git. Si agregás un archivo público fuera de esas rutas, sumalo al comando de `netlify.toml`.

Para subir los cambios a mano, prepará la carpeta con:

```bash
rm -rf public && mkdir -p public && cp -R index.html 404.html styles.css robots.txt sitemap.xml favicon.ico _headers assets public/
```

Después abrí el mismo proyecto en Netlify y arrastrá la carpeta `public/` al área de **Production deploys**.

Si cambiás el dominio, actualizá también la URL canónica, las etiquetas Open Graph y los datos estructurados de `index.html`, además de `robots.txt` y `sitemap.xml`.
