# AGENTS.md — 09-teslo-shop

Tienda e-commerce (frontend) con catálogo, autenticación y panel de administración.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.11
- daisyUI 5.0.43
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/store-front/` | Layout y páginas públicas (home, gender, product) |
| `src/app/auth/` | login/register, guards, interceptor JWT, servicio |
| `src/app/admin-dashboard/` | CRUD de productos (solo admin) |
| `src/app/products/` | Servicio, interfaces, cards, tabla, carrusel (Swiper) |
| `src/app/shared/` | Paginación, errores de formulario, interceptor de logging |
| `src/environments/` | `baseUrl` del backend |

## Arquitectura

- Tres áreas lazy: `/auth` (guard `NotAuthenticated`), `/admin` (guard `IsAdmin`), `/` (tienda).
- Flujo: componente → servicio → `authInterceptor` añade token → API REST.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.
- Feature nueva = carpeta propia con su `*.routes.ts`.
- Tailwind 4 + daisyUI.

## Precauciones

- Requiere backend en `http://localhost:3000/api` (ver `Nest/04-teslo-shop`).

Más detalle en [README.md](./README.md).
