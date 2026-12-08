# 09-teslo-shop

Tienda e-commerce (frontend) con catálogo, autenticación y panel de administración.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.11
- daisyUI 5.0.43
- RxJS 7.8.0

## Arquitectura

- Tres áreas lazy: `/auth` (guard `NotAuthenticated`), `/admin` (guard `IsAdmin`), `/` (tienda).
- Flujo: componente → servicio → `authInterceptor` añade token → API REST.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app/store-front/` | Layout y páginas públicas (home, gender, product) |
| `src/app/auth/` | login/register, guards, interceptor JWT, servicio |
| `src/app/admin-dashboard/` | CRUD de productos (solo admin) |
| `src/app/products/` | Servicio, interfaces, cards, tabla, carrusel (Swiper) |
| `src/app/shared/` | Paginación, errores de formulario, interceptor de logging |
| `src/environments/` | `baseUrl` del backend |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Notas

- Requiere backend en `http://localhost:3000/api` (ver `Nest/04-teslo-shop`).
