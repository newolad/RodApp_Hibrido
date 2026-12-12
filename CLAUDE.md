# RodApp Híbrido — guía para trabajar en el código

App de gestión de motocicletas. Un solo código base → PWA web + Android/iOS.
Detalle funcional y de avance: `README.md`, `AVANCES.md`, `mockups/VISTAS.md`.

## Stack
- Angular 18 **standalone** (sin NgModules) + Ionic 8 (`@ionic/angular/standalone`)
- Capacitor 6 (deep link `com.rodapp.hibrido://`)
- Supabase (Auth + Postgres + Storage). Cliente único en `core/services/supabase.service.ts`.
- Estado con **signals** (no NgRx, no BehaviorSubject).
- Node 20 (`.nvmrc`); también compila con Node 22.

## Comandos
```bash
npm ci                 # instalación limpia (lockfile sincronizado)
npm start              # dev server en http://localhost:8100
npm run build          # build de PRODUCCIÓN a /www (defaultConfiguration = production)
npx ng build --configuration development
```
- `npm run lint` **no funciona**: no hay ESLint configurado.
- `npm test` no tiene specs todavía (Karma + Jasmine configurados en angular.json).

## Convenciones
- Idioma del dominio y de la UI: **español** (nombres de campos, métodos y textos:
  `registrarSoat`, `cargarPerfil`, `mensajeErrorAuth`). Comentarios en español sin tildes.
- Modelos en `core/models/models.ts` con campos **snake_case** = columnas de Supabase.
- Componentes: `standalone: true`, `ChangeDetectionStrategy.OnPush`, `inject()` en
  vez de constructor, importar cada componente Ionic individualmente.
- Rutas lazy con `loadComponent` en `app.routes.ts`; privadas bajo `/app` (`authGuard`),
  públicas con `guestGuard`.
- Alias de imports: `@core/*`, `@shared/*`, `@features/*`, `@env/*`.
- Iconos: registrarlos en `shared/ui/app-icons.ts` antes de usarlos por nombre.
- Feedback al usuario (toast/alert/loading) siempre vía `NotificationService`.
- Errores de Supabase → texto en español con `shared/utils/auth-error.util.ts`.
- Tema: tokens `--rod-*` en `src/theme/variables.scss`, utilidades `.rod-*` en `src/global.scss`.
- Vistas sin datos reutilizan `SectionPlaceholderComponent`.

## Estructura
```
src/app/core/      servicios singleton, guards, models, storage adapter
src/app/shared/    componentes, iconos, utils
src/app/features/  auth/ (login, registro, callback) · shell/ (tabs + 5 pestañas)
supabase/          config CLI; migrations/ todavía vacío (sin esquema)
```

## Deuda técnica conocida (2026-12-12)
- `AuthService.init()` sin try/catch: si `getSession()` falla, el `APP_INITIALIZER`
  rechaza y la app no arranca.
- El perfil se carga dos veces al arrancar (`init()` + evento `INITIAL_SESSION`).
- `authGuard` y `guestGuard` duplican el sondeo de `isReady` (innecesario: el
  `APP_INITIALIZER` ya espera a `init()`).
- `environment.prod.ts` usa `redirectWeb` de ejemplo (`rodapp.example.com`).
- Sin esquema SQL / RLS en `supabase/migrations/`; la fila de `users` la crea el cliente.
- Sin ESLint, sin tests.
