# Browser Compatibility Setup

This guide helps you configure your React application to use `@minimaltech/ra-infra` in browser environments.

## The Issue

`@minimaltech/ra-infra` uses LoopBack 4 packages (`@loopback/context`, `@loopback/filter`) for dependency injection and data filtering. The `@loopback/metadata` package (a dependency of `@loopback/context`) uses Node.js's `Buffer` API, which doesn't exist in browsers.

## Solution

We provide two approaches to fix this:

### Option 1: Import Polyfills (Simplest)

Import the polyfills at the **very top** of your application entry point, **before** any other imports from `@minimaltech/ra-infra`.

```typescript
// src/main.tsx or src/index.tsx
import '@minimaltech/ra-infra/polyfills';

// Now import your app
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### Option 2: Vite Configuration (Recommended)

If you're using Vite, use our Vite configuration helper:

#### Step 1: Update vite.config.ts

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { getRaInfraViteConfig } from '@minimaltech/ra-infra/config';

export default defineConfig({
  plugins: [react()],
  ...getRaInfraViteConfig(),
  // Your other config here
});
```

**Or use the plugin approach:**

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { raInfraVitePlugin } from '@minimaltech/ra-infra/config';

export default defineConfig({
  plugins: [
    react(),
    raInfraVitePlugin(),
  ],
});
```

#### Step 2: Import polyfills in your entry file

```typescript
// src/main.tsx
import '@minimaltech/ra-infra/polyfills';
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## Manual Configuration

If you prefer manual configuration or use a different bundler:

### Webpack

```javascript
// webpack.config.js
module.exports = {
  resolve: {
    fallback: {
      buffer: require.resolve('buffer/'),
    },
  },
  plugins: [
    new webpack.ProvidePlugin({
      Buffer: ['buffer', 'Buffer'],
      process: 'process/browser',
    }),
  ],
};
```

### Vite (Manual)

```typescript
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  define: {
    global: 'globalThis',
  },
  resolve: {
    alias: {
      buffer: 'buffer/',
    },
  },
  optimizeDeps: {
    include: ['buffer'],
    esbuildOptions: {
      define: {
        global: 'globalThis',
      },
    },
  },
});
```

## Verifying the Setup

After configuration, your application should:
1. ✅ Build without errors
2. ✅ Run in the browser without `Buffer is not defined` errors
3. ✅ Successfully use `@minimaltech/ra-infra` components and services

## Troubleshooting

### Error: "Buffer is not defined"

**Solution:** Ensure you've imported polyfills **before** importing any `@minimaltech/ra-infra` modules.

```typescript
// ❌ Wrong
import { RaApplication } from '@minimaltech/ra-infra';
import '@minimaltech/ra-infra/polyfills';

// ✅ Correct
import '@minimaltech/ra-infra/polyfills';
import { RaApplication } from '@minimaltech/ra-infra';
```

### Error: "global is not defined"

**Solution:** Update your Vite/Webpack config to define `global`:

```typescript
// vite.config.ts
export default defineConfig({
  define: {
    global: 'globalThis',
  },
});
```

### TypeScript errors with imports

**Solution:** Ensure you have the latest TypeScript version and proper module resolution:

```json
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "bundler",
    "module": "ESNext"
  }
}
```

## What Gets Polyfilled?

- **Buffer**: Node.js Buffer API (used by `@loopback/metadata`)
- **global**: Node.js global object (mapped to `globalThis`)

All other LoopBack 4 dependencies are browser-compatible:
- ✅ `@loopback/filter` - Pure TypeScript
- ✅ `@loopback/context` - All dependencies have browser support
- ✅ `debug` - Has browser variant
- ✅ `uuid`, `tslib`, `hyperid`, `p-event` - Browser compatible

## Need Help?

- Check the [Project Wiki](https://github.com/phatnt199/ra-infra/wiki)
- Report issues at [GitHub Issues](https://github.com/phatnt199/ra-infra/issues)
