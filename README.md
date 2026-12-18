# skills-frontend-ui-react

Repertorio de Skills de Frontend, Diseño UI/UX, Accesibilidad Web y Rendimiento en React/Next.js y Artefactos HTML.

## Skills Incluidas (8)

| Skill (`SKILL.md`) | Descripción y Disparador | Comando Upstream (`npx skills`) |
| :--- | :--- | :--- |
| `frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one so interfaces do not look like generic AI templates. | `npx skills add anthropics/skills --skill frontend-design` |
| `vercel-react-best-practices` | React and Next.js performance optimization guidelines from Vercel Engineering, ranked by impact from eliminating request waterfalls to bundle size and re-renders. | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` |
| `web-design-guidelines` | Review UI code against Vercel's Web Interface Guidelines for accessibility, keyboard focus states, semantic forms, tabular numerals, and motion. | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |
| `web-artifacts-builder` | Suite of workflows for creating multi-component interactive HTML artifacts using React, TypeScript, Tailwind CSS, and shadcn/ui bundled into a single HTML file. | `npx skills add anthropics/skills --skill web-artifacts-builder` |
| `ui-ux-pro-max` | UI/UX design intelligence for web, mobile, and desktop interfaces. | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max` |
| `frontend-ui-engineering` | Builds production-quality, accessible, responsive user-facing UIs. | `npx skills add addyosmani/agent-skills --skill frontend-ui-engineering` |
| `performance-optimization` | Optimizes application performance across frontend, backend, queries, and databases. | `npx skills add addyosmani/agent-skills --skill performance-optimization` |
| `vercel-composition-patterns` | React composition patterns that scale (compound components, render props, React 19 APIs). | `npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns` |

## Cómo usar este repositorio en Cursor AI y Gemini CLI

1. **Instalación directa desde tu repositorio en cualquier proyecto nuevo:**
   ```bash
   npx skills add felipeponce926-max/skills-frontend-ui-react --all
   ```
2. **Instalación global en tu equipo (disponible en todos tus proyectos de Cursor):**
   ```bash
   npx skills add -g felipeponce926-max/skills-frontend-ui-react --all
   ```
3. **Estructura incluida:**
   - `skills/<skill>/SKILL.md`: Estructura estándar para distribución con `npx skills` y `gemini skills install`.
   - `.agents/skills/<skill>/SKILL.md` y `.cursor/skills/<skill>/SKILL.md`: Detección inmediata al abrir el repositorio en Cursor AI o Antigravity/Gemini CLI.
