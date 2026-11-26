# TAGGS · Consorcio Jurídico Empresarial

Sitio web del **Consorcio Jurídico Empresarial TAGGS**, despacho con más de 20 años de experiencia en atención legal integral, personalizada y preventiva para empresas y particulares.

🌐 **Sitio publicado:** https://tbsradial.github.io/TAGGSJURIDICO/

---

## Contenido del sitio

**Página principal (`index.html`)**

1. Navbar con enlaces a las secciones y botón flotante de WhatsApp
2. Hero con llamado a la acción
3. ¿Por qué elegirnos?
4. Nuestros servicios (cuatro tarjetas)
5. Cómo trabajamos (3 pasos)
6. Formulario de contacto
7. Redes sociales y footer

**Páginas internas (`pages/`)**

| Página | Descripción |
|---|---|
| `defensa-fiscal-administrativa.html` | Auditorías IMSS, INFONAVIT y SAT, juicio de nulidad, amparos, embargos y devoluciones |
| `defensa-civil-familiar.html` | Contratos, testamentos, divorcios, pensiones alimenticias y más |
| `defensa-mercantil.html` | Cobro de cheques, pagarés y facturas; ejecución de contratos |
| `compliance.html` | Cumplimiento normativo empresarial |
| `Contacto.html` | Oficinas (CDMX y Cuernavaca), teléfono, WhatsApp y correo |
| `gracias.html` | Confirmación después de enviar el formulario |
| `aviso-privacidad.html` | Aviso de privacidad |
| `terminos-condiciones.html` | Términos y condiciones |

---

## Tecnologías

- HTML5 y **Bootstrap 5.3.3** (CDN): rejilla, navbar responsiva
- **Bootstrap Icons 1.11.3** (CDN)
- **SCSS** modular compilado a CSS con [Sass](https://sass-lang.com/)
- **JavaScript** sin librerías (solo el formulario de contacto)
- Tipografías de Google Fonts: **Sora** (títulos) e **Inter** (texto)
- [FormSubmit](https://formsubmit.co/) para recibir las solicitudes por correo
- Hospedaje en **GitHub Pages** (sitio estático, sin backend)

### Paleta

| Uso | Variable | Color |
|---|---|---|
| Fondo | `--color-fondo` | `#FFFFFF` |
| Superficie | `--color-superficie` | `#FBF5F4` |
| Primario (rojo) | `--color-primario` | `#9A0000` |
| Acento (vino) | `--color-acento` | `#5E110A` |
| Texto | `--color-texto` | `#221B1B` |
| Texto suave | `--color-texto-suave` | `#6B5F5F` |
| Acento claro | `--color-acento-claro` | `#F8E8E6` |
| Bordes | `--color-borde` | `#EDE3E2` |

Las variables se definen en `styles/scss/abstracts/_variables.scss`, y de ahí se generan las variables CSS de `:root`.

---

## Estructura del proyecto

```
TAGGSJURIDICO/
├── index.html
├── package.json
├── .gitignore
├── assets/
│   ├── Logo.png
│   ├── justicia.jpg
│   ├── facebook.png
│   ├── instagram.png
│   └── linkedin.png
├── pages/
│   ├── Contacto.html
│   ├── compliance.html
│   ├── defensa-civil-familiar.html
│   ├── defensa-fiscal-administrativa.html
│   ├── defensa-mercantil.html
│   ├── gracias.html
│   ├── aviso-privacidad.html
│   └── terminos-condiciones.html
├── scripts/
│   └── formulario.js
└── styles/
    ├── style.css            ← GENERADO, no editar a mano
    └── scss/
        ├── main.scss        ← importa todos los módulos
        ├── abstracts/       (_variables, _mixins, _index)
        ├── base/            (_base)
        ├── layout/          (_navbar, _secciones, _footer)
        ├── components/      (_botones, _formulario)
        └── pages/           (_inicio, _contacto, _servicio, _legal)
```

---

## Cómo trabajar en local

Requisitos: [Node.js](https://nodejs.org/) (solo para compilar los estilos).

```bash
# 1. Instalar dependencias (una sola vez)
npm install

# 2. Compilar los estilos una vez
npm run sass

# 3. O recompilar automáticamente al guardar
npm run sass:watch
```

> ⚠️ **No edites `styles/style.css` directamente.** Se genera a partir de `styles/scss/`; cualquier cambio manual se pierde al volver a compilar. Edita los archivos `.scss` y compila.

Para ver el sitio, abre `index.html` en el navegador o usa un servidor estático (por ejemplo, la extensión *Live Server* de VS Code). Después de cambiar un `.scss`, **compila antes de subir**: el sitio publicado usa `style.css`, no los `.scss`.

---

## Formulario de contacto

El formulario de `index.html` (`#form-contacto`) envía cada solicitud por correo con FormSubmit.

- **Campos:** nombre, empresa y cargo (opcionales), teléfono, correo, servicio de interés, descripción del caso (opcional) y aceptación del Aviso de Privacidad.
- **Con JavaScript** (`scripts/formulario.js`): envía por AJAX, muestra "Enviando…", bloquea el botón para evitar envíos dobles y redirige a `pages/gracias.html` con ruta relativa. Si algo falla, muestra un aviso con la opción de escribir por WhatsApp. Espera hasta 20 segundos.
- **Sin JavaScript:** el envío normal funciona, pero termina en la página de confirmación de FormSubmit.
- **Antispam:** campo trampa `_honey` (sin captcha).
- **Correo:** el destinatario es el que aparece en el `action` del formulario. Cada correo llega con formato de tabla e incluye la aceptación del aviso de privacidad.

> **Activación obligatoria:** la primera vez que se envía el formulario, FormSubmit manda un correo de activación a la dirección del `action`. Hay que **confirmarlo una vez**; mientras no se confirme, el formulario mostrará el aviso de error.

---

## Publicación (GitHub Pages)

El sitio se sirve directamente desde la rama `main` del repositorio. Para publicar cambios:

1. Si modificaste estilos, ejecuta `npm run sass` para actualizar `styles/style.css`.
2. Sube los archivos modificados al repositorio (incluido `style.css`).
3. GitHub Pages actualiza el sitio en unos minutos.

### Cuando haya dominio propio

El proyecto no tiene direcciones fijas: todas las rutas son relativas, así que el sitio funciona igual en cualquier dominio. Al migrar, conviene además agregar:

- `<link rel="canonical">` en cada página
- `sitemap.xml` y `robots.txt`
- Archivo `CNAME` en la raíz, si se usa GitHub Pages con dominio propio

---

## Pendientes

- [ ] Reemplazar el logo del navbar (hay un comentario `REEMPLAZAR` en cada página) y el favicon
- [ ] Optimizar `assets/justicia.jpg` (pesa ~4.3 MB): comprimir y convertir a WebP
- [ ] Actualizar el Aviso de Privacidad: mencionar que los datos del formulario se procesan mediante FormSubmit (revisar con el abogado)
- [ ] Confirmar la activación de FormSubmit con un envío de prueba
- [ ] Dominio propio, `canonical`, `sitemap.xml` y `robots.txt`

---

## Licencia

Proyecto privado desarrollado para el Consorcio Jurídico Empresarial TAGGS. © 2026 Consorcio Jurídico Empresarial TAGGS. Todos los derechos reservados.
