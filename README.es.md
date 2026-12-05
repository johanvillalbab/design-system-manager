# Design System Manager

[English](README.md) · **Español**

Un prototipo de front-end de un panel para gestionar un sistema de diseño: explorar componentes, auditar inconsistencias, recibir solicitudes y mirar la adopción. Es para diseñadores y desarrolladores front-end que quieren una interfaz de referencia o un punto de partida. Todos los datos son datos de ejemplo incluidos en el repo, y el estado se guarda en el localStorage del navegador. Nada se conecta a un sistema de diseño real ni a un backend.

![Panel de Design System Manager con tarjetas de métricas, filtros y tarjetas de componentes](media/01-dashboard.png)

---

## Contenido

- [Qué obtienes](#qué-obtienes)
- [Un recorrido](#un-recorrido)
- [Inicio rápido](#inicio-rápido)
- [Rutas](#rutas)
- [Qué hay en este repo](#qué-hay-en-este-repo)
- [Límites conocidos](#límites-conocidos)
- [Créditos y licencia](#créditos-y-licencia)

## Qué obtienes

- **Panel de componentes** (`/dashboard`): cuadrícula con versión y estadísticas de uso, filtros por plataforma, categoría y estado, y el buscador de la cabecera, que filtra la cuadrícula.
- **Detalle de componente** (`/component/:id`): vista previa de variantes con controles de props (variante, tamaño, deshabilitado, cargando) sobre un botón genérico, pestañas de documentación, código por plataforma, línea de versiones y comentarios que viven en memoria.
- **Auditoría** (`/audit`): lista de inconsistencias que se puede filtrar por severidad. "Fix All" marca como resueltas las que se pueden corregir solas y lo guarda en localStorage.
- **Solicitudes** (`/requests`): asistente de varios pasos, votación y seguimiento de estado, con sugerencias de componentes similares.
- **Analítica** (`/analytics`): gráficas de adopción, componentes más usados, cobertura y una vista de dependencias.
- **Issues, contribuciones y docs** (`/issues`, `/contributions`, `/docs`): vistas extra con datos de ejemplo.
- **Chat** (`/`): un asistente basado en reglas con comandos `/`. No usa un LLM.

## Un recorrido

### Panel

Cuatro tarjetas de métricas, filtros por plataforma, estado y categoría, y una cuadrícula de componentes con versión, issues y uso.

### Auditoría

Filtros de severidad, tarjetas de issues con una sugerencia de arreglo, barras de cobertura por proyecto y un marcador del mapa de calor.

![Página de auditoría con filtros de severidad, tarjetas de issues y cobertura por proyecto](media/02-audit.png)

## Inicio rápido

Requiere Node.js 20.19+ o 22.12+, las versiones que admite Vite 7.

```bash
npm ci
npm run dev
```

Vite imprime una URL local (por defecto `http://localhost:5173`). Otros comandos:

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Revisa tipos con `vue-tsc` y compila a `dist/` |
| `npm run preview` | Sirve la app compilada |

## Rutas

| Ruta | Descripción |
| --- | --- |
| `/` | Chat |
| `/dashboard` | Panel de componentes |
| `/component/:id` | Detalle de componente |
| `/issues` | Issues |
| `/contributions` | Contribuciones |
| `/audit` | Auditoría de inconsistencias |
| `/requests` | Flujo de solicitudes |
| `/analytics` | Analítica de adopción |
| `/docs` | Docs |

## Qué hay en este repo

```
src/
├── components/   # chat, common, layout, charts, ui
├── data/         # Datos de ejemplo
├── pages/        # Vistas principales
├── router/       # Rutas
├── services/     # Ayudante de localStorage
├── stores/       # Stores de Pinia
└── types/        # Interfaces de TypeScript
```

Stack: Vue 3, Vite, TypeScript, Tailwind CSS v4, Vue Router, Pinia, Chart.js con vue-chartjs e iconos Lucide. `vercel.json` reescribe toda ruta a `index.html` para alojarlo como app de una sola página.

## Límites conocidos

- Los datos son de ejemplo. La analítica, las alertas, las notificaciones y la vista de dependencias no leen uso real.
- En la auditoría, "Run Full Audit", "Export PDF" y "Generate Report" solo simulan trabajo y no generan archivo. El mapa de calor de archivos es un marcador visual.
- Los controles de props solo actúan sobre una vista previa de un botón genérico.
- Los enlaces de los datos de ejemplo apuntan a dominios de prueba (`example.com`, `avatar.example`) o a archivos de Figma que no existen (`figma.com/file/...`).
- Parte del texto de la interfaz está en español: el chat, el asistente de solicitudes y el botón "Modo Chat" de la cabecera.
- Las fuentes se cargan desde Google Fonts, los avatares desde `i.pravatar.cc` y algunas imágenes desde `placehold.co`, así que algunos recursos necesitan internet.

## Créditos y licencia

Por [Sho](https://github.com/johanvillalbab). Publicado bajo la [licencia MIT](LICENSE), que cubre todo el repositorio. Las dependencias conservan sus propias licencias.
