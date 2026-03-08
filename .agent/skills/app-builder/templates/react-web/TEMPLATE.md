---
name: react-web
description: Modern template for React 18, Vite 5 & Shopify Polaris. Optimized for Shopify App development.
---

# React Web Template (Shopify App Edition)

## Tech Stack

| Component        | Technology       | Notes                                               |
| ---------------- | ---------------- | --------------------------------------------------- |
| Framework        | Vite             | Powered by Rolldown, fast dev server                |
| Core             | React 18         | Component-based UI library                          |
| Language         | TypeScript       | Strict Mode enabled                                 |
| Styling          | Shopify Polaris  | Shopify's official design system & React components |
| State Management | Redux Toolkit    | Global state management with Redux Persist          |
| Routing          | React Router v7+ | Client-side routing (`react-router-dom`)            |
| API Types        | Swagger TS API   | Auto-generated TypeScript interfaces                |
| Localization     | i18next          | Internationalization (`react-i18next`)              |

---

## Directory Structure

Structured for scalable modular Shopify React applications.

```
project-name/
├── docs/                 # Application documentation
├── k8s/                  # Kubernetes deployment configurations
├── src/
│   ├── assets/           # Static assets (images, fonts, svg)
│   ├── components/       # Reusable modular UI components
│   ├── config/           # Application configurations (App Bridge etc.)
│   ├── constants/        # Application-wide constants
│   ├── helpers/          # Utility and helper functions
│   ├── hooks/            # Custom React hooks
│   ├── pages/            # View/Page components
│   ├── redux/            # Redux store, slices, and selectors
│   ├── routes/           # Routing definitions
│   ├── types/            # TypeScript type declarations (API, domain)
│   ├── App.tsx           # Application root layout component
│   ├── i18n.ts           # i18next configuration
│   ├── index.css         # Global stylesheet
│   └── main.tsx          # React application entry point
├── .gitlab-ci.yml        # GitLab CI/CD pipeline
├── package.json          # Dependencies and scripts definitions
└── vite.config.ts        # Vite Build Configuration
```

---

## Build Configuration (Vite)

Using `vite.config.ts` for efficient bundling and developer experience.

```typescript
// vite.config.ts
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");
  return {
    plugins: [react()],
    resolve: {
      alias: {
        "@": path.resolve(__dirname, "./src"),
      },
    },
    build: {
      rollupOptions: {
        output: {
          manualChunks(id) {
            // Chunk splitting for better caching & load times
            if (id.includes("node_modules")) {
              if (id.includes("@shopify")) return "shopify";
              if (id.includes("react") || id.includes("redux")) return "vendor";
            }
          },
        },
      },
    },
  };
});
```

---

## API & Type Generation

The application automatically generates typescript types and properties via Swagger:

```json
// package.json script
"gen:types": "swagger-typescript-api generate -p ./swagger.json -o ./src/types -n swagger.types.ts --no-client --route-types"
```

To build types, run: `npm run gen:types`.

---

## Shopify App Core Components

| Component        | Purpose                              | Example Path             |
| ---------------- | ------------------------------------ | ------------------------ |
| App Provider     | App Bridge & Polaris initialization  | `src/App.tsx`            |
| Redux Provider   | Expose store for global state        | `src/main.tsx`           |
| Layout component | Application global layout shell      | `src/components/layout/` |
| View Pages       | Admin interactive dashboards         | `src/pages/`             |
| Hooks (Shopify)  | Logic sharing across Shopify UI      | `src/hooks/`             |
| Helpers          | Utilities (e.g. format dates, price) | `src/helpers/`           |

---

## State Management Patterns (Redux)

| Pattern         | Usage                                | Implementation                              |
| --------------- | ------------------------------------ | ------------------------------------------- |
| Slice Store     | Module-specific actions and reducers | Defined inside `src/redux/` modules         |
| Persistence     | Preserving user states & config      | Handled by `redux-persist`                  |
| Store Selectors | Pulling specific data easily         | Used within `src/pages` or `src/components` |

---

## Setup Steps

1. Install Dependencies:

   ```bash
   npm install
   ```

2. Generate API Types (If needed updates):

   ```bash
   npm run gen:types
   ```

3. Start Development Server:
   ```bash
   npm run dev
   ```

---

## Deployment

| Platform  | Method           | Important Notes                                                           |
| --------- | ---------------- | ------------------------------------------------------------------------- |
| GitLab CI | Pipeline via Git | Uses K8s / `.gitlab-ci.yml` to automatically build Docker and ship to K8s |
| Docker    | Image Build      | Read via `Dockerfile` for serving the application securely.               |

---

## Best Practices (Shopify App)

- **Polaris UI**: Use `@shopify/polaris` components everywhere over custom-styled inputs. This maintains consistency with the Shopify Admin.
- **App Bridge Integration**: Use `@shopify/app-bridge-react` when necessary for routing, Toast notifications, or deep admin actions.
- **Redux Usage**: Avoid deeply nested structured states. Use standard slices for UI vs. Database mapping data.
- **TypeScript Strict**: Enable strict TypeScript typings everywhere, mainly via `src/types` auto-generations.
