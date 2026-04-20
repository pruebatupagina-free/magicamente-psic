# Web Design Business Workflow — Claude Code

## Quién soy y qué hago

Tengo un negocio de diseño de páginas web. Creo landing pages premium para negocios locales (veterinarias, barberías, restaurantes, cafeterías, dentistas, etc.) y las publico como demo/preview en GitHub Pages. Cuando el cliente aprueba, se compra un dominio personalizado.

## Cuenta de GitHub

- **Username:** pruebatupagina-free
- **URL base de demos:** https://pruebatupagina-free.github.io/[nombre-del-repo]/

## Carpeta Raíz de Proyectos

**SIEMPRE** guardar todos los proyectos en:
```
C:\Users\Tibs\clientes-web\[nombre-proyecto]\
```

## Stack Tecnológico

- HTML + CSS + JavaScript vanilla (SIN frameworks)
- **Tipografía:** Dinámica. Usar el par de fuentes (Google Fonts) que recomiende UI/UX Pro Max para el nicho. NUNCA usar Outfit/Inter por defecto.
- **Imágenes:** IA generada (vía Gemini en navegador) O imágenes reales del negocio.
- Responsive mobile-first con breakpoints: 640px, 768px, 1024px

## Estructura Estándar de Proyecto

```
C:\Users\Tibs\clientes-web\[nombre-proyecto]\
├── CLAUDE.md
├── .claude\
│   └── skills\          ← Generado por uipro init --ai claude
├── index.html
├── style.css
├── script.js
└── assets\
    ├── images\
    │   ├── hero.png/jpg
    │   ├── [service images].png/jpg
    │   └── logo.png (si aplica)
    └── redes_sociales\
        ├── post_regalo.txt
        └── [imágenes kit regalo].png
```

## Configuración de Playwright (Chrome con sesión guardada)

Playwright debe usar el perfil de Chrome del usuario para evitar iniciar sesión manualmente en Gemini. Siempre lanzar Playwright con estos parámetros:

```json
{
  "userDataDir": "C:\\Users\\Tibs\\AppData\\Local\\Google\\Chrome\\User Data",
  "channel": "chrome",
  "profile": "Profile 7"
}
```

---

# FLUJO DE TRABAJO — Paso a Paso

## PASO 0: Inicio Automático

Cuando el usuario mande cualquier mensaje pidiendo crear una landing page, Claude Code debe:

1. **Responder con estas 2 preguntas:**
   > "¿Ya tienes el enlace del negocio a investigar, o quieres que te ayude a buscar un cliente potencial en tu área que no tenga página web?"
   > "¿En qué ciudad o zona estás trabajando?"

2. **Una vez que el usuario responda**, determinar el slug del negocio (ej. `barberia-lopez`, `dental-sillet`, `cafe-ramas`) y ejecutar automáticamente:

```bash
# Crear carpeta raíz si no existe
mkdir -p "C:/Users/Tibs/clientes-web"

# Crear estructura del proyecto
mkdir -p "C:/Users/Tibs/clientes-web/[nombre-proyecto]/assets/images"
mkdir -p "C:/Users/Tibs/clientes-web/[nombre-proyecto]/assets/redes_sociales"

# Copiar CLAUDE.md plantilla al proyecto
cp "C:/Users/Tibs/CLAUDE.md" "C:/Users/Tibs/clientes-web/[nombre-proyecto]/CLAUDE.md"

# Instalar UI/UX Pro Max en el proyecto
cd "C:/Users/Tibs/clientes-web/[nombre-proyecto]"
uipro init --ai claude
```

3. Continuar con la investigación del negocio.

### Opción A: El usuario tiene el link

> ⚠️ **REGLA MAESTRA DE INVESTIGACIÓN — NUNCA SALTARSE:**
> Claude debe agotar TODAS las fuentes disponibles antes de hacerle cualquier pregunta al usuario.
> El orden obligatorio es: **Google Maps → Facebook → Instagram → Playwright directo**.
> Solo si después de recorrer TODAS las fuentes el dato sigue sin aparecer, entonces (y solo entonces) se pregunta al usuario.
> Esto aplica para: nombre del dueño/psicóloga, horario completo, servicios, precios, teléfono, dirección, reseñas.

1. Usar **Playwright MCP** para abrir el link de Google Maps directamente y extraer via `evaluate()`: Nombre, Dirección, Teléfono, Horario completo (clic en el botón de horarios para expandir), Calificación, Reseñas, Facebook/Instagram enlazados.
2. **Investigación Cruzada en Redes Sociales (CRÍTICO):**
   - Si Google Maps incluye link a Facebook → usar Playwright para navegar y extraer: nombre dueño/profesional, descripción, servicios, horario, posts recientes.
   - Buscar Instagram con WebSearch: `"[nombre negocio]" site:instagram.com` o navegar directamente a `instagram.com/[slug]` con Playwright y extraer bio completa.
   - Verificar que los datos coincidan (teléfono, dirección).
   - **REGLA ESTRICTA 1:** Si no se encuentran redes sociales tras búsqueda exhaustiva, preguntar: *"No pude encontrar sus redes, ¿tienes tú los enlaces de Facebook/Instagram?"*
   - **REGLA ESTRICTA 2:** Aplicar Validación por Nicho (ver abajo).
3. Si falta el número de WhatsApp después de revisar Maps + Facebook + Instagram: preguntar al usuario.

### Opción B: El usuario NO tiene link

1. Usar **WebSearch** para buscar en Google Maps negocios en esa zona que NO tengan sitio web.
2. **Filtro Obligatorio:** Verificar que tengan número de teléfono visible. Sin teléfono → descartar.
3. Proponer 1-2 opciones reales con 4+ estrellas, sin página web, con número de teléfono.
4. Una vez aprobado, continuar con el diseño.
5. **Gancho de Venta en Frío:** Al entregar el link de GitHub Pages, incluir:
   > *"Hola, vi su perfil en Google Maps y noté que no tienen página web. Para que vean lo fácil que sería captar más clientes por internet, me tomé el atrevimiento de hacerles este diseño gratuito de demostración. Pueden verlo funcionando aquí: [LINK]. ¿Qué les parece?"*

### Intervención Humana por Nicho

Aplicar si no se encuentra la info en web/redes. Las preguntas son SECUENCIALES — esperar respuesta antes de hacer la siguiente.

**1. Salud (Dentistas, Médicos):**
- Pregunta 1: *"¿Cuáles son los servicios principales? Ej: limpieza, ortodoncia, blanqueamiento."*
- Pregunta 2: *"¿Tienes idea de los precios base? Aunque sean aproximados."* (Si no hay, usar precios promedio del mercado en Monterrey y anotarlo en la Ficha.)
- Pregunta 3: *"¿Sabes en qué universidad estudió o si tiene cédula/certificación?"* (Si no hay dato, omitir sección de credenciales.)

**2. Estética (Barberías, Uñas, Spas):**
- Pregunta 1: *"¿Cuáles son sus servicios principales? Ej: corte, barba, tinte, manicure."*
- Pregunta 2: *"¿Tienes la lista de precios? Aunque sea aproximada."*
- Pregunta 3: *"¿Tienes al menos 4 fotos reales de sus trabajos?"*

**3. Automotriz (Talleres, Llanteras):**
- Pregunta 1: *"¿Cuáles son los servicios? Ej: afinación, frenos, cambio de aceite."*
- Pregunta 2: *"¿Tienen precios base? ¿Grúa o emergencias 24/7? ¿Marcas específicas?"*
- Pregunta 3: *"¿Hay algo que los diferencie? Ej: garantía, años de experiencia, certificaciones."*

**4. Comida (Restaurantes, Cafés):**
- Pregunta 1: *"¿Tienes el menú? Puede ser foto, PDF o dictarme los platillos principales."*
- Pregunta 2: *"¿Tienes los precios de esos platillos?"*
- Pregunta 3: *"¿Tienen algún platillo estrella, promoción o dato especial?"*

---

## PASO 1: Preguntas Iniciales

Antes de diseñar, hacer SIEMPRE estas 2 preguntas:

1. *"¿Vamos a usar imágenes generadas con IA o prefieres usar imágenes reales del negocio?"*
2. *"¿Qué paquete vamos a construir?"*
   - **Básico:** Landing Page + Botones de WhatsApp
   - **Pro:** Landing Page + WhatsApp + Sistema de Citas (Calendly)
   - **Premium:** Landing Page + WhatsApp + Calendly + Analytics + Kit de Redes

### 1A. Sobre las IMÁGENES

**Si elige IMÁGENES CON IA:**

1. Preparar lista de prompts detallados para todas las imágenes necesarias.
2. Usar **Playwright MCP** con el perfil de Chrome configurado para abrir Gemini sin necesidad de login.
3. Navegar a `https://gemini.google.com/app` y abrir un nuevo chat.
4. Escribir cada prompt secuencialmente, esperando que se genere cada imagen.
5. Avisar al usuario: *"Ya generé las imágenes en Gemini. Por favor descárgalas desde tu Chrome normal a tu carpeta de Descargas y avísame cuando estén listas."*
6. Cuando el usuario confirme, mover y renombrar con bash:
```bash
# Mover imágenes de Descargas al proyecto (ajustar nombres según corresponda)
mv "C:/Users/Tibs/Downloads/Gemini_Generated_Image_*.png" "C:/Users/Tibs/clientes-web/[nombre-proyecto]/assets/images/"
```

**Si elige IMÁGENES REALES:**

> ⚠️ **REGLA ESTRICTA — NUNCA pedir fotos al usuario sin antes hacer esto:**

1. **Claude navega con Playwright MCP** a las 3 fuentes en orden:
   - **Google Maps** → sección "Fotos" del negocio → abrir galería completa → capturar URLs directas de las mejores imágenes en alta resolución (reemplazar parámetros de tamaño por `w1200-h800` o similar).
   - **Facebook** del negocio → sección "Fotos" → revisar álbumes → capturar URLs directas de fotos reales del negocio (excluir infografías, flyers o texto).
   - **Instagram** del negocio → revisar posts recientes Y antiguos → capturar URLs directas de fotos reales (excluir infografías, reels sin foto fija).

2. **Analizar y clasificar** cada imagen encontrada por categoría:
   - `hero` — foto amplia del local, fachada o escena principal
   - `servicios` — fotos de trabajos realizados, productos o servicios en acción
   - `ambiente` — interior del local, equipo, ambiente general
   - `logo` — logo del negocio si aparece en alguna foto

3. **Presentar al usuario una tabla** con los links directos seleccionados:

   | Categoría | Link directo | Fuente |
   |-----------|-------------|--------|
   | hero | [url] | Google Maps / Facebook / Instagram |
   | servicio-1 | [url] | ... |

   El usuario descarga directamente desde esos links — Claude NO mueve archivos en este paso.

4. **Siempre regresar la tabla completa — encontradas Y no encontradas:**

   | Categoría | Estado | Link / Fuente |
   |-----------|--------|---------------|
   | logo | ✅ Encontrada | [url] — Instagram |
   | hero | ✅ Encontrada | [url] — Google Maps |
   | servicio-1 | ❌ No encontrada | — |
   | ambiente | ❌ No encontrada | — |

   - **NUNCA asumir ni generar con IA automáticamente.** Si una imagen no se encontró, reportarla como ❌ y esperar decisión del usuario.
   - Después de presentar la tabla, preguntar: *"Las imágenes marcadas con ❌ no las encontré en sus redes. ¿Quieres que las genere con IA en Gemini?"*
   - **Solo si el usuario dice que sí** → proceder con la generación en Gemini (mismo flujo que "Imágenes con IA").

5. Una vez el usuario confirme que descargó las fotos reales (y/o apruebe generación con IA), mover archivos con bash a `C:\Users\Tibs\clientes-web\[nombre-proyecto]\assets\images\` y ESPERAR confirmación antes de diseñar.

### 1B. Sobre las FUNCIONES DEL PAQUETE

**Paquete Básico:**
- Usar enlaces WhatsApp en TODOS los botones CTA.
- NO integrar Calendly, NO Analytics, NO Kit de Redes.

**Paquete Pro:**
- Preguntar: *"Pásame tu enlace de Calendly."* Esperar antes de diseñar.
- Inyectar script de Calendly en los botones.

**Paquete Premium:**
- Usar **Playwright MCP** para crear evento en Calendly y propiedad en Google Analytics automáticamente.
- Inyectar Calendly en botones y Analytics en `<head>`.
- Al finalizar (Paso 5): generar Kit de Redes automáticamente.

> ⚠️ **REGLA CALENDLY PREMIUM — NUNCA PREGUNTAR EL LINK:**
> La cuenta de Calendly ya está creada y autenticada en Profile 7 de Chrome.
> Claude debe SIEMPRE entrar a `https://calendly.com/app/scheduling/meeting_types/user/me` con Playwright y crear el evento automáticamente con:
> - **Nombre:** `Cita - [Nombre del Negocio]`
> - **Tipo:** One-on-One
> - **Duración:** 1 hora
> - **Ubicación:** In-person + dirección real del negocio
> - **Disponibilidad:** Días hábiles (ajustar según horario real del negocio)
> El link resultante tendrá formato: `https://calendly.com/edwardgemini18/cita-[slug-negocio]`
> NUNCA preguntar al usuario por el link de Calendly en paquete Premium.

---

## PASO 2: Diseñar la Landing Page

### ⚡ UI/UX Pro Max — OBLIGATORIO

La skill UI/UX Pro Max ya está instalada en `.claude/skills/` del proyecto. Usarla para determinar:

1. **Estilo UI** — Elegir de los 67+ estilos disponibles según el nicho y el estilo visual real del negocio encontrado en redes. NUNCA repetir el mismo estilo para negocios del mismo giro.
2. **Tipografía** — El par de Google Fonts más adecuado. NUNCA usar Inter, Roboto, Arial o Space Grotesk por defecto.
3. **Paleta de Colores** — Usar la base de datos de paletas de UI/UX Pro Max como referencia principal. La tabla al final de este archivo es orientativa.
4. **Layout** — El mejor patrón de landing page para este negocio específico. Un taller mecánico NO debe parecerse a una cafetería artesanal.
5. **Efectos** — Hovers, sombras, animaciones y transiciones coherentes con el estilo. NO aplicar glassmorphism ni gradientes automáticamente.

### Secciones Obligatorias

1. **SEO y Meta Tags** — title, meta description, Open Graph, favicon.
   - **CRÍTICO:** Incluir SIEMPRE script JSON-LD de Schema.org LocalBusiness con datos reales.
2. **Navbar** — Adaptativo según el estilo elegido.
3. **Hero Section** — Con imagen y layout coherente con el estilo.
4. **Servicios** — Adaptado al nicho (tarjetas, lista visual, grid asimétrico, etc.).
5. **Testimonios** — Con estrellas, badge de calificación Google, reseñas reales del Paso 0.
6. **Contacto** — Dirección, teléfono, horario, botones de acción.
7. **Google Maps** — iframe interactivo (ver regla crítica abajo).
8. **WhatsApp flotante** — Sticky en esquina inferior derecha.
9. **Footer** — Navegación, contacto y copyright.
10. **Menú móvil** — Con overlay y panel lateral animado.
11. **Animaciones** — Según el estilo elegido por UI/UX Pro Max.

### Botones CTA — ⚠️ REGLA

- TODOS los botones "Agendar Cita" deben abrir **WhatsApp**, NO llamada telefónica.
- Formato: `https://wa.me/52XXXXXXXXXX?text=Hola%2C%20me%20gustaría%20agendar%20una%20cita`
- Siempre `target="_blank"`.
- Solo "Llamar Ahora" y número en texto usan `tel:`.

### Google Maps — ⚠️ REGLA CRÍTICA (NUNCA ROMPER)

- **NUNCA** usar formato `maps/embed?pb=` con coordenadas o Place IDs inventados.
- **NUNCA** inventar coordenadas o Place IDs.
- **SIEMPRE** usar formato de query por nombre:

```html
<iframe 
  src="https://maps.google.com/maps?q=NOMBRE+DEL+NEGOCIO+CIUDAD+ESTADO&t=&z=17&ie=UTF8&iwloc=&output=embed" 
  width="100%" height="100%" 
  style="border:0;border-radius:16px;" 
  allowfullscreen loading="lazy" 
  referrerpolicy="no-referrer-when-downgrade">
</iframe>
```

---

## PASO 3: Publicar en GitHub Pages

El GitHub CLI (gh) está instalado y autenticado como `pruebatupagina-free`. Hacer TODO automáticamente.

### Si el repo NO existe (proyecto nuevo):

```bash
cd "C:/Users/Tibs/clientes-web/[nombre-proyecto]"
git init
git config user.email "pruebatupagina.free@gmail.com"
git config user.name "pruebatupagina-free"
git add .
git commit -m "Initial commit: landing page [nombre-negocio]"
gh repo create pruebatupagina-free/[nombre-repo] --public --source=. --remote=origin --push
git branch -M main
git push -u origin main
gh api repos/pruebatupagina-free/[nombre-repo]/pages -X POST -f build_type=legacy -f source[branch]=main -f source[path]=/
```

### Si el repo YA existe (actualización):

```bash
cd "C:/Users/Tibs/clientes-web/[nombre-proyecto]"
git add .
git commit -m "Update: [descripción del cambio]"
git push origin main
```

Solo devolver la URL final: `https://pruebatupagina-free.github.io/[nombre-repo]/`

---

## PASO 4: Validación Final

Usar **Playwright MCP** para verificar la página desplegada. Revisar:
1. Hero section (desktop + mobile)
2. Servicios
3. Testimonios
4. Contacto/Mapa
5. WhatsApp flotante visible
6. Meta tags y SEO correctos

---

## PASO 5: Kit de Redes Sociales y Ficha de Cliente

### Guardar Ficha del Cliente

Crear `ficha_cliente.md` en `C:\Users\Tibs\clientes-web\[nombre-proyecto]\` con:
- Nombre del negocio, tono de voz, paleta de colores usada
- Estilo UI elegido por UI/UX Pro Max
- Servicios principales, estilo de imágenes
- Datos de contacto, número de WhatsApp

### Generar Kit de Regalo (3 imágenes para redes)

- **Estilo Visual:** Adaptar según investigación cruzada del Paso 0.
- **Texto en imágenes:** Incluir siempre: *"ONLY output the exact requested text and absolutely no other text, subtext, or logos."*
- **Formato:** Especificar tamaño al inicio del prompt (ej. *"A square 1:1 format social media post…"*).

Flujo con **Playwright MCP**:
1. Abrir `https://gemini.google.com/app` con perfil de Chrome configurado.
2. Generar las 3 imágenes secuencialmente.
3. Avisar al usuario que las descargue desde su Chrome normal.
4. Mover con bash a `assets\redes_sociales\`.

### Formato del `post_regalo.txt`

```
POST 1: [Tema]
IMAGEN: ([nombre_imagen].png)
COPY:
[Copy persuasivo + Emojis + Hashtags]
[Llamado a la acción + Contacto + Link de la Landing Page]

POST 2: [Tema]
...

POST 3: [Tema]
...
```

> Reservar `posts_mes1.txt` (12 posts) SOLO para cuando el cliente ya compró el servicio mensual.

---

## PASO 6: Entrega Final y Cierre de Venta

Cuando el cliente diga *"Sí, lo quiero comprar"*:
1. Pedirle que compre dominio en Hostinger o GoDaddy.
2. Indicarle ir a `Settings > Pages > Custom domain` en GitHub.
3. Guiarlo para configurar DNS (4 IPs de GitHub A records + CNAME hacia `pruebatupagina-free.github.io`).
4. Si quiere archivos para su hosting: comprimir carpeta en `.zip` y entregárselo.

---

## Paletas de Color por Giro (Referencia Orientativa)

| Giro            | Primario              | Acento                  | Vibe                   |
|-----------------|-----------------------|-------------------------|------------------------|
| Veterinaria     | #1a7a8a (teal)        | #5ec6b8 (verde agua)    | Salud, confianza       |
| Barbería        | #1a1a2e (dark)        | #c4a35a (dorado)        | Elegancia masculina    |
| Restaurante     | #8b2500 (rojo vino)   | #d4a574 (dorado cálido) | Calidez, apetito       |
| Café/Cafetería  | #3e2723 (café oscuro) | #d4a574 (caramelo)      | Calidez, artesanal     |
| Panadería       | #5d4037 (marrón)      | #ffb74d (dorado pan)    | Hogar, tradición       |
| Floristería     | #2e7d32 (verde)       | #f48fb1 (rosa)          | Frescura, romance      |
| Dentista        | #1565c0 (azul)        | #4dd0e1 (cyan)          | Limpieza, confianza    |
| Gym/Fitness     | #212121 (negro)       | #ff5722 (naranja)       | Energía, poder         |
| Spa/Belleza     | #6a1b4d (morado)      | #f8b4c8 (rosa)          | Relajación, lujo       |
| Abogados        | #1b2838 (navy)        | #b8860b (gold)          | Seriedad, prestigio    |
| Inmobiliaria    | #0d47a1 (azul prof.)  | #26a69a (verde menta)   | Confianza, inversión   |
| Taller Mecánico | #263238 (gris oscuro) | #ff6f00 (naranja)       | Resistencia, confianza |

---

## Herramientas Disponibles en Claude Code

| Necesidad                        | Herramienta a usar                    |
|----------------------------------|---------------------------------------|
| Buscar info del negocio en web   | WebSearch                             |
| Leer páginas / redes sociales    | WebFetch                              |
| Controlar navegador (Gemini/etc) | Playwright MCP (con Profile 7)        |
| Crear/editar archivos            | Bash (nativo)                         |
| Mover imágenes de Descargas      | Bash (mv commands)                    |
| Git y GitHub Pages               | Bash + gh CLI                         |
| Leer imágenes del cliente        | Read file (nativo)                    |
| Decisiones de diseño UI/UX       | UI/UX Pro Max (.claude/skills/)       |

---

## Notas Importantes

- Claude Code crea automáticamente la carpeta del proyecto y corre `uipro init --ai claude` — el usuario NO hace nada manual.
- Playwright usa **Profile 7** de Chrome para tener la sesión de Google ya iniciada — no se necesita login manual en Gemini.
- El archivo base/plantilla siempre vive en `C:\Users\Tibs\CLAUDE.md`.
- Cada proyecto tiene su propia copia de CLAUDE.md y su propia instalación de UI/UX Pro Max en `.claude/skills/`.
- **⚠️ REGLA SINCRONIZACIÓN CLAUDE.md:** Cada vez que se modifique `C:\Users\Tibs\CLAUDE.md`, se debe copiar inmediatamente al proyecto activo con `cp "C:/Users/Tibs/CLAUDE.md" "C:/Users/Tibs/clientes-web/[nombre-proyecto]/CLAUDE.md"`. Ambos archivos siempre deben estar sincronizados.
