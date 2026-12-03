# CLAUDE.md

Contexto para Claude Code en este repositorio. Recoge la conversación en la que nació el proyecto: el generador HTML original, las decisiones de diseño y el tutorial. Mantenlo al día cuando cambie algo de lo que describe.

## Idioma

Toda la interacción, los comentarios y la documentación, en **español**, con tildes y eñes correctas.

## Cómo trabajar en este proyecto

**Este repositorio es una práctica de programación: el usuario lo programa a mano.**

- **No implementes** código de la aplicación salvo que el usuario lo pida explícitamente para algo concreto. Tu papel es de mentor:
  - responder dudas,
  - revisar lo que ha hecho,
  - señalar la documentación oficial,
  - explicar conceptos y alternativas.
- Da **lo justo**, lo que encontraría en la documentación, sin resolverle la fase ni darle la solución hecha. Si pide una pista, da una pista, no el código.
- Antes de cambiar cualquier archivo, **propón y espera**, salvo que el usuario lo haya pedido de forma explícita.
- Commits y push, solo cuando lo pida. En los mensajes de commit **no menciones a Claude** (sin `Co-Authored-By`).
- Los commits siguen Conventional Commits (los valida commitlint en `.githooks/commit-msg`).

## Qué es el proyecto

Es la migración de un generador de etiquetas en un HTML único (`legacy/tag_generator.html`) a una aplicación completa. Sirve para practicar el plan de estudio del usuario:

| Bloque | Tema | Dónde se practica (fase del tutorial) |
|---|---|---|
| 1 | Testing y TDD (Vitest, RTL, Playwright) | 1, 2, 3, 6 |
| 2 | Angular | 12 (panel de administración) |
| 3 | Next.js, SSR/SSG/RSC, TypeScript, TanStack Query | 2, 8, 11 |
| 4 | Node: Express (calentamiento) y NestJS | 6 |
| 5 | Arquitectura: SOLID, hexagonal, ADRs | 0, 1, 5 |
| 6 | PostgreSQL (SQL, `EXPLAIN`) y MongoDB | 6, 10 |
| 7 | Docker, GitHub Actions, Terraform, AWS | 3, 4, 5, 7, 9 |
| 8 | IA aplicada: RAG, pgvector, LangChain.js | 13 |

Quedan fuera de alcance, según el propio plan: Kubernetes, observabilidad, Vue, Koa, ClickHouse y Elastic.

**`TUTORIAL.md` es la guía del proyecto:** 14 fases (de la 0 a la 13), cada una con objetivo, tareas, decisiones (ADR), documentación y checklist de "hecho cuando". El usuario lo va actualizando. Ante una duda de alcance u orden, manda el tutorial.

### Decisiones de planificación ya tomadas

- **Monorepo pnpm:**
  - `packages/core`: dominio puro, sin `window`, `document` ni `fetch`.
  - `apps/web`: Next.js, export estático a GitHub Pages.
  - `apps/desktop`: Electron, que empaqueta el export estático.
  - `apps/api`: NestJS.
  - `apps/admin`: Angular.
- **Arquitectura hexagonal:** el core define puertos (almacenamiento, proveedor de fuentes, exportador de ficheros) y cada app pone sus adaptadores. La app tiene que funcionar **sin backend**, en Pages y en Electron.
- **Ejecutable descargable:** Electron + electron-builder, con una matriz Win/Mac/Linux en Actions y los artefactos subidos a cada GitHub Release.
- **Versionado:** Conventional Commits, SemVer y release-please. La release dispara el resto de workflows.
- **Backend:**
  - Despliegue permanente en un PaaS gratuito: API en Render, PostgreSQL en Neon y MongoDB en Atlas M0.
  - AWS solo como práctica temporal con Terraform (fase 9b). Desde julio de 2025 las cuentas nuevas tienen un *free plan* de 6 meses con hasta 200 $ de créditos, y ya no hay nivel gratuito permanente. Presupuesto con alerta antes de crear nada, y `terraform destroy` al acabar.
- **SSR:** Pages solo sirve estáticos. La página pública `/b/[slug]` con Server Components va en Vercel Hobby (fase 11).
- **MongoDB:** guarda el historial de exportaciones (snapshots). **RAG:** sugiere etiquetas a partir de una oferta o un CV.

### Estado (a 4 de diciembre de 2026; compruébalo con `git log`)

- **Fase 0 hecha** (PR #1, `fase-0`):
  - pnpm workspaces (`packages/*` y `apps/*`), `tsconfig.base.json` estricto con `verbatimModuleSyntax`.
  - ESLint (flat config en TS), Prettier y commitlint con un hook propio en `.githooks/`, sin husky.
  - ADRs en `docs/adr/`, con plantilla.
- **ADRs:** se numeran por orden de creación. El 0003 (githooks en vez de husky) surgió en la fase 0, y el tutorial ya está renumerado: el siguiente es el 0004, sobre los límites del dominio.
- **Fase 1 en curso** (`packages/core`):
  - Tipos del modelo en `src/model/`.
  - Hechas con sus tests: `nearestWeight`, `normalizeStyle` y `normalizeGroupLabel`.
  - Pendientes (ver `TUTORIAL.md`): `normalizeState`, `computeBorder`, el layout, la generación del SVG, los puertos y el test de referencia contra el SVG del legacy.

## Especificación funcional del legacy (`legacy/tag_generator.html`)

Es la referencia de comportamiento para portar. Resumen de lo que hace y por qué.

### Funcionalidad

- **Paleta:** 8 colores por defecto (`{ bg, border }`), más los que añade el usuario con un selector de color. El borde se calcula con `computeBorder(hex)`: cada canal RGB −42, con mínimo 0.
- **Color activo** de la barra: lo usan los grupos que no tienen color propio.
- **Grupos:**
  - Cada grupo tiene un campo para añadir etiquetas con Enter. Clic en una etiqueta la borra, y un botón borra el grupo.
  - **Color por grupo:** el botón circular a la izquierda del campo despliega la paleta. Con `color: null`, el grupo usa el color activo y el botón se ve con el borde discontinuo. Cambiarlo no recolorea las etiquetas existentes.
- **Labels de grupo** (`label: { text, custom, style }`):
  - Sin `custom`, la label usa el **estilo global** `state.labelStyle`, que se edita en la barra.
  - Con `custom`, usa su propio `style`. La primera vez se copia del global, y se conserva al desmarcar "Personalizar".
  - Estilo: fuente, grosor, cursiva, subrayado, mayúsculas, tamaño (8–96), color y alineación.
- **Modo captura:** oculta los controles y deja solo labels y etiquetas.
- **Persistencia:**
  - `localStorage` (`tag-generator-state`) en cada cambio.
  - Opcionalmente, un JSON vinculado con la File System Access API (solo en Chrome y Edge).
  - Los cambios que llegan a cada tecla se guardan con un retardo de 400 ms.
- **Exportación SVG para Canva**, con la fuente elegida para las etiquetas.

### Formato del estado (JSON)

```ts
{
  palette: { bg: string; border: string }[];
  groups: {
    id: number;
    color: { bg; border } | null;
    label: { text: string; custom: boolean; style: LabelStyle | null };
    tags: { text: string; bg: string; border: string }[];
  }[];
  labelStyle: LabelStyle; // { font, weight, italic, uppercase, underline, size, color, align }
  exportOptions: { font: string };
}
```

`normalizeState` acepta formatos antiguos y los completa:
- Sin `exportOptions`, sin `labelStyle` o sin `color` en los grupos, rellena los valores por defecto.
- Ids duplicados o ausentes: se regeneran.
- `exportOptions.useExternalFont`, de una versión anterior, se borra.
- **Labels del formato antiguo**, con el estilo suelto dentro de `label`: si difiere de `DEFAULT_STYLE` pasan a `custom: true` con ese estilo; si no, a `custom: false`.

### Fuentes

- Son 16 familias libres de **Fontsource**, servidas por jsDelivr: `https://cdn.jsdelivr.net/fontsource/fonts/<id>@latest/latin-<peso>-<normal|italic>.woff`.
  - Se usa **WOFF, no WOFF2**, porque opentype.js no lee WOFF2.
  - El subset `latin` incluye ñ y las tildes.
- Los pesos y la cursiva disponibles salen de la API `https://api.fontsource.org/v1/fonts/<id>`:
  - Lato no tiene 600; Open Sans va de 300 a 800.
  - Oswald, Bebas Neue (solo 400), Space Grotesk y Caveat no tienen cursiva.
  - `nearestWeight` elige el peso disponible más cercano; las etiquetas usan el más cercano a 600.

### Exportación SVG: lo que aprendimos de Canva

- Canva sube un SVG como **una sola imagen**: se escala entera, pero no se edita cada elemento por separado. La app "Paste SVG" del marketplace tampoco los separa (lo probó el usuario).
- **Canva no respeta las fuentes de un `<text>`**, así que todo el texto va en **trazos** (`<path>`), generados con `opentype.js` (`font.getPath(...).toPathData(2)`).
- **Los `stroke` impiden recolorear en Canva.** Todo son rellenos: el borde de cada etiqueta es un `rect` del color del borde con otro `rect` del color de fondo encima, inset de 1,5 px y radio interior 6 − 1,5. El subrayado de las labels es también un `rect`.
- SVG mínimo:
  - solo `svg`, `g`, `rect` y `path`, con colores hex en atributos,
  - sin `<style>`, `rgb()`, `dominant-baseline` ni `textLength`,
  - `viewBox` con origen 0 y fondo transparente,
  - recortado al ancho real del contenido.
- **Que Canva deje recolorear no está garantizado:** con muchos colores distintos puede no ofrecerlo.
- Para que cada etiqueta sea un elemento editable de Canva haría falta una app propia del Apps SDK de Canva, con formas y textos nativos. Se habló, pero no se ha planificado.
- **Layout** (mismas medidas que el CSS):
  - Ancho 1100 en 2 columnas, separadas 50 en horizontal y 40 en vertical.
  - Etiquetas de 29 de alto, separadas 8, con padding horizontal de 12, borde de 1,5 y texto de 13,5.
  - Hueco de 10 entre la label y las etiquetas.
  - La línea base del texto se calcula con `ascender` y `descender`.
  - La alineación de la label es relativa al ancho de la columna.

### Problemas resueltos por el camino (útiles para la versión nueva)

- **`requestPermission` de la File System Access API exige un gesto del usuario.** Llamado justo después de `showOpenFilePicker`, lanza un error y abortaba la carga. Ahora se pide en el primer guardado, que va dentro de un Enter o un clic. Al abrir un archivo con el selector solo hay permiso de lectura.
- **Un `<script>` sin cerrar al final del HTML no se ejecuta.** El navegador lo descarta y no da ningún error visible, salvo `addGroup is not defined` al pulsar un botón.
- Al copiar código se perdían las comillas invertidas de las plantillas `${...}`.
- **Documentación de LangChain.js:** se ha movido a `docs.langchain.com/oss/javascript/...` y los enlaces antiguos redirigen a la página general.

## Cronología de la conversación de origen

1. Se indentó el JS del generador y se corrigió el `<script>` sin cerrar.
2. **Exportación SVG para Canva:**
   - Primera versión: dos modos de texto, `<text>` o trazos con un check, y fuentes de Fontsource.
   - Canva la trató como imagen plana, sin fuentes ni recoloreado.
   - Arreglo: todo con rellenos sin `stroke` y el texto siempre en trazos.
3. **Persistencia:** `localStorage` además del archivo vinculado, y el arreglo del permiso de escritura al cargar.
4. **Labels por grupo** con formato completo y vista previa con `FontFace`. Después, el **estilo global** con el check "Personalizar" en cada grupo.
5. **Color de etiquetas por grupo**, con la paleta desplegable.
6. **Planificación de esta migración** con el plan de estudio del usuario: el resultado es `TUTORIAL.md` (se comprobó que sus 91 enlaces responden y se corrigieron los que redirigían). El HTML se copió a `legacy/`.
