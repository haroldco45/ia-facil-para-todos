# IA Fácil para Todos

Taller autoguiado de inteligencia artificial en 7 fases, en español, orientado a personas sin conocimientos técnicos: comerciantes, empleados, docentes, líderes comunitarios y emprendedores.

Todo el taller se apoya en **herramientas 100% gratuitas** (ChatGPT, Gemini, Claude, Copilot, Canva, Gamma) y entrega **prompts listos para copiar y pegar**.

---

## Contenido del taller

| Fase | Título | Qué aprende el participante |
|------|--------|------------------------------|
| 1 | IA desde Cero | Qué es la IA generativa, la regla de oro, las 4 herramientas gratuitas, su primer prompt |
| 2 | Prompts que Funcionan | Framework **CREA** (Contexto, Rol, Especificaciones, Acción), plantilla reutilizable, 3 técnicas de iteración |
| 3 | Investigar con IA | Alucinaciones, regla de las 3 verificaciones, prompt de investigación con fuentes, comparador de opciones |
| 4 | Analizar Documentos | Resumen ejecutivo de PDFs, revisión de contratos, extracción de datos a tabla/CSV, Habeas Data (Ley 1581 de 2012) |
| 5 | Organizar y Transformar | Notas → acta con compromisos, reescritura por público, información → plan de trabajo |
| 6 | Imágenes y Presentaciones | Anatomía de un prompt visual (5 ingredientes), plantilla de imagen, guion de presentación para Gamma |
| 7 | Nivel Jefe: Tu Asistente Personal | Instrucciones permanentes, rutina semanal con IA, los 7 errores comunes, checklist de dominio |

---

## Características técnicas

- **Un solo archivo** `index.html`, sin dependencias ni build. Funciona abriéndolo directamente en el navegador.
- **Sin llamadas a APIs externas** — compatible con GitHub Pages, Netlify o cualquier hosting estático.
- **Progreso persistente**: cada fase se marca como completada y la barra de avance se guarda en el navegador. Incluye respaldo en memoria si el almacenamiento local está bloqueado.
- **14 prompts copiables** con un clic, con confirmación visual y respaldo para navegadores antiguos.
- **Responsive**: menú lateral deslizable en móvil, navegación con flechas ← → en escritorio.
- **Accesibilidad**: foco visible por teclado, cierre con `Esc`, soporte de `prefers-reduced-motion`.
- **SEO y redes sociales**: bloque completo de Open Graph + Twitter Card con `og:image` absoluta de 1200×630 px.

---

## Instalación

### Opción A — GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `ia-facil-para-todos`).
2. Sube `index.html`, `README.md` y `og-image.png`.
3. Ve a **Settings → Pages** y selecciona la rama `main`, carpeta `/root`.
4. Tu taller queda publicado en `https://TU-USUARIO.github.io/ia-facil-para-todos/`

### Opción B — Netlify
Arrastra la carpeta completa a [app.netlify.com/drop](https://app.netlify.com/drop). Queda en línea en segundos.

---

## Antes de publicar

1. **Reemplaza la URL en las etiquetas Open Graph.** En el `<head>` de `index.html` aparece `https://ia-facil-para-todos.netlify.app/`. Cámbiala por tu dominio real en `og:url`, `og:image` y `twitter:image`.
2. **Crea la imagen `og-image.png`** de 1200×630 px y súbela a la raíz del sitio. Es la que se ve cuando compartes el enlace por WhatsApp, Facebook o LinkedIn.
3. Verifica la vista previa en [opengraph.xyz](https://www.opengraph.xyz/).

---

## Uso presencial

El taller también funciona como material de clase:

- Proyecta la fase en pantalla y ejecuta los prompts en vivo con los asistentes.
- Cada fase termina con un ejercicio **"Practica ahora"** y un **error común** — úsalos como pausa activa.
- Duración sugerida: 25–30 minutos por fase, o 3 sesiones de 1 hora agrupando las fases 1-2, 3-4 y 5-7.

---

## Personalización

Todo el contenido vive en el arreglo `P` dentro del `<script>`. Cada fase es un objeto con:

```js
{
  id: 1,
  ico: '⚡',
  t: 'Fase 1: IA desde Cero',
  d: 'Descripción corta para el menú lateral',
  sub: 'Subtítulo del encabezado',
  html: `...contenido HTML de la fase...`
}
```

Para agregar un prompt copiable dentro de una fase:

```js
${promptBox('Nombre del prompt', 'Texto completo del prompt...')}
```

La paleta de colores se controla desde las variables CSS en `:root` (`--gold`, `--blue`, `--green`, `--violet`, `--rose`).

---

## Licencia

**Desarrollada por Vibras Positivas HM — Derechos de Autor Reservados**

Caucasia, Antioquia, Colombia · 2026
