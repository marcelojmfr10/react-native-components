# 07-components-app

Catálogo de componentes nativos y animaciones.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.36
- TypeScript 5.9.2
- Tailwind CSS 3.4.19
- Expo Router 6.0.24
- NativeWind 4.2.6
- AsyncStorage

## Arquitectura

- `constants/Routes.ts` alimenta el menú principal.
- `ThemeChangerProvider` (en `app/_layout.tsx`) gestiona el tema con NativeWind y lo persiste en AsyncStorage (`selected-theme`).

### Estructura

| Ruta | Contenido |
|---|---|
| `app/` | Una ruta por demo (alerts, animation, modal, slides, themes...) |
| `presentation/` | Componentes temáticos, menú, imágenes |
| `constants/` | Colores y rutas |
| `hooks/` | Animación y tema |
| `presentation/context/` | `ThemeChangerContext`: tema claro, oscuro o del sistema |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |
