# Monorepo Setup with Shared UI Package

This guide walks you through setting up a **monorepo** with a **shared UI package** built using **React** and **Tailwind CSS**, and then consuming it in an application (e.g., `admin-dashboard`).

---

## Phase 1: Workspace Preparation

Before you begin, ensure your monorepo environment is clean.  
If you encounter issues, perform this **hard reset**:

### Hard Reset Plan
Run these commands from the root of your monorepo:

#### 1. Delete `node_modules` and lockfile
```bash
rm -rf node_modules pnpm-lock.yaml
```

#### 2. Clear PNPM's cache
```bash
pnpm store prune
```

#### 3. Reinstall dependencies
```bash
pnpm install
```

---

## Phase 2: Create the Shared UI Package

### 1. Create the directory structure
```bash
mkdir -p packages/ui
```

### 2. Create and configure `package.json`

📄 **File: `packages/ui/package.json`**
```json
{
  "name": "@restor/ui",
  "version": "0.0.0",
  "private": true,
  "main": "./src/index.js",
  "scripts": {
    "build": "tailwindcss -i ./src/styles.css -o ./dist/styles.css --minify",
    "dev": "tailwindcss -i ./src/styles.css -o ./dist/styles.css --watch"
  },
  "exports": {
    ".": "./src/index.js",
    "./styles.css": "./dist/styles.css"
  },
  "devDependencies": {
    "autoprefixer": "^10.4.19",
    "postcss": "^8.4.38",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tailwindcss": "^3.4.3"
  }
}
```

### 3. Install dependencies
From the project root:
```bash
cd ../..
pnpm install
```

---

## Phase 3: Configure Tailwind CSS for the UI Package

### 1. Initialize Tailwind
```bash
cd packages/ui
pnpm exec tailwindcss init -p
```

### 2. Update Tailwind config

📄 **File: `packages/ui/tailwind.config.js`**
```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

### 3. Create global CSS file

📄 **File: `packages/ui/src/styles.css`**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## Phase 4: Integrate the UI Package into an App

### 1. Navigate to your app
```bash
cd apps/admin-dashboard
```

### 2. Install the shared UI package
```bash
pnpm add @restor/ui@*
```

### 3. Install & initialize Tailwind in the app
```bash
pnpm add -D tailwindcss postcss autoprefixer
pnpm exec tailwindcss init -p
```

### 4. Configure Tailwind to include UI package paths

📄 **File: `apps/admin-dashboard/tailwind.config.js`**
```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx}",
    "./pages/**/*.{js,jsx}",
    "./components/**/*.{js,jsx}",
    "../../packages/ui/src/**/*.{js,jsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

### 5. Import shared CSS

📄 **File: `apps/admin-dashboard/src/index.css`**
```css
/* Import styles from shared UI package */
@import "@restor/ui/styles.css";

/* App-specific styles */
```

---

## Phase 5: Build and Use a Shared Component

### 1. Create a sample component

📄 **File: `packages/ui/src/Button.jsx`**
```jsx
import React from 'react';

export const Button = ({ children }) => {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white font-semibold rounded-lg shadow-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-400 focus:ring-opacity-75">
      {children}
    </button>
  );
};
```

### 2. Export components

📄 **File: `packages/ui/src/index.js`**
```js
export * from './Button';
```

### 3. Build shared CSS
From project root:
```bash
pnpm --filter @restor/ui build
```

### 4. Use the component in your app

📄 **File: `apps/admin-dashboard/src/App.js`**
```jsx
import { Button } from '@restor/ui';

function App() {
  return (
    <div className="p-8">
      <h1 className="text-3xl font-bold text-gray-800">Admin Dashboard</h1>
      <p className="mt-2 text-gray-600">
        Testing the shared UI component library.
      </p>

      <div className="mt-6">
        <Button>Click Me!</Button>
      </div>
    </div>
  );
}

export default App;
```

### 5. Run the app
From the project root:
```bash
pnpm --filter admin-dashboard dev
```

---

✅ Your app should now display the **shared button component** with Tailwind styles applied!
