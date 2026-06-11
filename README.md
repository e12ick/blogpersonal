# Bitácora de Erick — Guía de instalación

## Qué es este proyecto

Un blog personal con panel de administración visual (CMS). Puedes escribir posts,
subir imágenes y publicar sin tocar código. Todo funciona con:

- **GitHub** → guarda tus posts como archivos de texto
- **Netlify** → publica el sitio automáticamente cada vez que guardas un post
- **Decap CMS** → el panel visual en `/admin` desde donde escribes

---

## PASO 1 — Crear cuenta en GitHub (si no tienes)

1. Ve a https://github.com y crea una cuenta gratuita
2. Anota tu **nombre de usuario** (lo necesitarás más adelante)

---

## PASO 2 — Subir los archivos a GitHub

1. En GitHub, haz clic en **"New repository"**
2. Nombre del repositorio: `bitacora` (o el que prefieras)
3. Asegúrate de que sea **Public**
4. Haz clic en **"Create repository"**
5. Sube todos estos archivos al repositorio:
   ```
   index.html
   netlify.toml
   admin/
     index.html
     config.yml
   content/
     posts/   ← carpeta vacía (crea un archivo .gitkeep adentro)
   static/
     img/     ← carpeta vacía (crea un archivo .gitkeep adentro)
   ```

   La forma más fácil: en la página del repositorio vacío, haz clic en
   **"uploading an existing file"** y arrastra todos los archivos.

---

## PASO 3 — Crear cuenta en Netlify y conectar GitHub

1. Ve a https://netlify.com y crea una cuenta gratuita (puedes entrar con GitHub)
2. Haz clic en **"Add new site"** → **"Import an existing project"**
3. Selecciona **GitHub** y autoriza el acceso
4. Elige el repositorio `bitacora` que creaste
5. En la configuración de build:
   - **Build command:** (dejar vacío)
   - **Publish directory:** `.`
6. Haz clic en **"Deploy site"**

Netlify te dará una URL como `https://nombre-aleatorio.netlify.app` — ese es tu sitio.

---

## PASO 4 — Conectar tu dominio propio

1. En Netlify, ve a **Site configuration** → **Domain management**
2. Haz clic en **"Add custom domain"**
3. Escribe tu dominio (ej: `erick.pe` o `blog.erick.pe`)
4. Netlify te dará unos registros DNS que debes agregar en el panel de tu dominio:
   - Si usas Cloudflare, GoDaddy, Namecheap, etc., busca "DNS records" y agrega los que te indica Netlify
5. El SSL (https) se activa automáticamente en 1-2 minutos

---

## PASO 5 — Activar Netlify Identity (para el panel de administración)

1. En Netlify, ve a **Site configuration** → **Identity**
2. Haz clic en **"Enable Identity"**
3. Baja hasta **"Git Gateway"** y haz clic en **"Enable Git Gateway"**
   - Esto permite que el CMS pueda guardar archivos en GitHub desde el navegador
4. En **Registration**, selecciona **"Invite only"** (solo tú tendrás acceso)
5. Haz clic en **"Invite users"** y escribe tu email
6. Revisa tu correo, acepta la invitación y crea tu contraseña

---

## PASO 6 — Configurar tu usuario de GitHub en el blog

Abre `index.html` con cualquier editor de texto (Bloc de notas funciona) y busca
estas dos líneas cerca del final del archivo:

```javascript
const GITHUB_USER = 'TU_USUARIO_GITHUB';
const GITHUB_REPO = 'TU_REPOSITORIO';
```

Cámbialas por tus datos reales. Por ejemplo:

```javascript
const GITHUB_USER = 'erick-peru';
const GITHUB_REPO = 'bitacora';
```

Guarda el archivo y vuelve a subirlo a GitHub (reemplaza el anterior).
Netlify detectará el cambio y republicará el sitio en 30 segundos.

---

## PASO 7 — Escribir tu primer post

1. Ve a `https://tu-dominio.com/admin/`
2. Entra con el email y contraseña que configuraste
3. Haz clic en **"New Post"**
4. Rellena los campos:
   - **Título** → el título del post
   - **Categoría** → IT, Crypto o Lecciones
   - **Extracto** → 2-3 líneas que aparecen en el feed
   - **Imagen de portada** → opcional, arrastra o selecciona una imagen
   - **Contenido** → editor con formato, puedes escribir en modo visual o markdown
   - **Publicado** → activa el toggle para publicar (desactivado = borrador)
5. Haz clic en **"Publish"** (arriba a la derecha)

El post aparecerá en el blog en menos de 1 minuto.

---

## Estructura de archivos

```
bitacora/
├── index.html          ← El blog público
├── netlify.toml        ← Configuración de Netlify
├── admin/
│   ├── index.html      ← Panel de administración
│   └── config.yml      ← Configuración del CMS (campos, categorías)
├── content/
│   └── posts/          ← Aquí se guardan los posts (archivos .md)
└── static/
    └── img/            ← Aquí se guardan las imágenes subidas
```

---

## Agregar una nueva categoría

Abre `admin/config.yml` y busca la sección `options` bajo `Categoría`.
Agrega una línea nueva:

```yaml
- { label: "Mi nueva categoría", value: "nueva" }
```

Luego en `index.html`, busca `TAG_META` y agrega:

```javascript
nueva: { label: 'Mi nueva categoría', cls: 'tag-it' },
```

---

## Preguntas frecuentes

**¿Puedo escribir desde el celular?**
Sí. El panel `/admin/` funciona en móvil.

**¿Qué pasa si borro un post desde el panel?**
Se elimina el archivo de GitHub y desaparece del blog. No hay papelera.

**¿Puedo tener borradores?**
Sí. Crea el post con el toggle "Publicado" desactivado. No aparece en el blog
hasta que lo actives.

**¿Tiene costo?**
GitHub gratuito + Netlify gratuito = $0/mes. Solo pagas tu dominio
(~$10-15 USD/año según el proveedor).

---

## Soporte

Si algo no funciona, los lugares donde buscar ayuda:
- Decap CMS docs: https://decapcms.org/docs/
- Netlify docs: https://docs.netlify.com
- Netlify Identity: https://docs.netlify.com/visitor-access/identity/
