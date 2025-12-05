# 🚀 Discord Clone Monorepo (Web & Desktop)

> Un ambicioso clon de Discord con una **arquitectura limpia** y un enfoque **Enterprise** utilizando un **Monorepo** para un desarrollo eficiente y escalable.

## 🛠️ Tecnologías Clave

<p align="center">
    <a href="https://nextjs.org/" target="_blank">
        <img src="https://img.shields.io/badge/Next.js-Black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
    </a>
    <a href="https://www.electronjs.org/" target="_blank">
        <img src="https://img.shields.io/badge/Electron-1994B6?style=for-the-badge&logo=Electron&logoColor=white" alt="Electron" />
    </a>
    <a href="https://www.typescriptlang.org/" target="_blank">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    </a>
    <a href="https://tailwindcss.com/" target="_blank">
        <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    </a>
    <a href="https://ui.shadcn.com/" target="_blank">
        <img src="https://img.shields.io/badge/shadcn%2Fui-Black?style=for-the-badge&logo=shadcn%2Fui&logoColor=white" alt="shadcn/ui" />
    </a>
    <a href="https://turbo.build/repo/docs" target="_blank">
        <img src="https://img.shields.io/badge/Turbo-6B7280?style=for-the-badge&logo=turborepo&logoColor=white" alt="Turborepo" />
    </a>
    <a href="https://pnpm.io/" target="_blank">
        <img src="https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white" alt="pnpm" />
    </a>
    <a href="https://orm.drizzle.team/" target="_blank">
        <img src="https://img.shields.io/badge/Drizzle%20ORM-C22378?style=for-the-badge&logo=drizzle&logoColor=white" alt="Drizzle ORM (Próximamente)" />
    </a>
</p>

---

## 🏗️ Arquitectura del Monorepo

Este proyecto utiliza **Turborepo** para la gestión de tareas y **pnpm** como gestor de paquetes. La estructura de monorepo nos permite compartir código (como componentes de UI, configuraciones de ESLint o esquemas de base de datos) entre la aplicación **Web** y la **Desktop**, garantizando la consistencia y reduciendo la duplicación.

### Estructura de Directorios

La configuración en `pnpm-workspace.yaml` define dos carpetas principales para el código:

* **`apps/`**: Contiene las aplicaciones desplegables (la aplicación web y la de escritorio).
* **`packages/`**: Contiene el código compartido (bibliotecas internas).

| Directorio | Descripción |
| :--- | :--- |
| `apps/desktop` | Aplicación de escritorio construida con **Electron**, **Vite** y **React**. |
| `apps/web` | Aplicación web construida con **Next.js** (App Router). |
| `packages/config` | Configuraciones compartidas (ESLint, Prettier, etc.). |
| `packages/core` | Lógica de negocio y modelos de datos (donde residirá Drizzle ORM). |
| `packages/ui` | Biblioteca de componentes de interfaz de usuario (**shadcn/ui** y **Tailwind CSS**). |

El árbol de directorios completo es el siguiente:

```bash
tree -I 'node_modules|dist|build|out|turbo|.turbo|.next|.vercel|.electron-builder|.DS_Store' > structure.txt
```

```
.
├── apps
│   ├── desktop
│   │   ├── dev-app-update.yml
│   │   ├── electron-builder.yml
│   │   ├── electron.vite.config.ts
│   │   ├── eslint.config.mjs
│   │   ├── package.json
│   │   ├── README.md
│   │   ├── resources
│   │   │   └── icon.png
│   │   ├── src
│   │   │   ├── main
│   │   │   │   └── index.ts
│   │   │   ├── preload
│   │   │   │   ├── index.d.ts
│   │   │   │   └── index.ts
│   │   │   └── renderer
│   │   │       ├── index.html
│   │   │       └── src
│   │   │           ├── App.tsx
│   │   │           ├── assets
│   │   │           │   ├── base.css
│   │   │           │   ├── electron.svg
│   │   │           │   ├── main.css
│   │   │           │   └── wavy-lines.svg
│   │   │           ├── components
│   │   │           │   └── Versions.tsx
│   │   │           ├── env.d.ts
│   │   │           └── main.tsx
│   │   ├── tsconfig.json
│   │   ├── tsconfig.node.json
│   │   └── tsconfig.web.json
│   └── web
│       ├── app
│       │   ├── favicon.ico
│       │   ├── globals.css
│       │   ├── layout.tsx
│       │   ├── page.module.css
│       │   └── page.tsx
│       ├── eslint.config.mjs
│       ├── next-env.d.ts
│       ├── next.config.ts
│       ├── package.json
│       ├── pnpm-lock.yaml
│       ├── public
│       │   ├── file.svg
│       │   ├── globe.svg
│       │   ├── next.svg
│       │   ├── vercel.svg
│       │   └── window.svg
│       ├── README.md
│       └── tsconfig.json
├── package-lock.json
├── package.json
├── packages
│   ├── config
│   │   └── package.json
│   ├── core
│   │   └── package.json
│   └── ui
│       └── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── structure.txt
├── tsconfig.json
└── turbo.json

18 directories, 49 files

````

---

## ⚙️ Configuración y Scripts

El proyecto utiliza **pnpm** para la gestión de dependencias y **Turborepo** para gestionar scripts de manera eficiente en el monorepo.

### Instalación

Asegúrate de tener **pnpm** instalado globalmente (`npm install -g pnpm` o sigue las [instrucciones oficiales](https://pnpm.io/installation)).

```bash
pnpm install
````

### Scripts de Desarrollo

Los siguientes scripts se ejecutan desde la raíz del monorepo y utilizan `turbo` para orquestar las tareas en las aplicaciones y paquetes.

| Comando | Descripción |
| :--- | :--- |
| `pnpm dev` | Inicia el desarrollo de **todas** las aplicaciones (`web` y `desktop`) en paralelo. |
| `pnpm dev:web` | Inicia el servidor de desarrollo **solo** para la aplicación web (`apps/web`). |
| `pnpm dev:desktop` | Inicia el desarrollo **solo** para la aplicación de escritorio (`apps/desktop`). |
| `pnpm build` | Compila las aplicaciones (`web` y `desktop`) y paquetes compartidos. |
| `pnpm lint` | Ejecuta el linter en todos los paquetes y aplicaciones. |

**Ejecución:**

```bash
# Iniciar ambos proyectos simultáneamente
pnpm dev

# Iniciar solo la aplicación web
pnpm dev:web
```

### Configuración de Turborepo (`turbo.json`)

Se configura la optimización del cache y las dependencias entre tareas para asegurar un flujo de trabajo rápido.

```json
{
    "tasks": {
        "dev": {
            "cache": false,
            "persistent": true
        },
        "build": {
            "dependsOn": ["^build"],
            "outputs": ["dist/**", ".next/**"]
        },
        "lint": {
            "dependsOn": ["^lint"]
        },
        "typecheck": {
            "dependsOn": ["^typecheck"]
        }
    }
}
```

-----

## 🔮 Próximos Pasos y Roadmap

  * **Integración de Drizzle ORM:** Implementar esquemas de base de datos en `packages/core`.
  * **Autenticación:** Configurar la autenticación de usuarios.
  * **Servidores y Canales:** Desarrollar la lógica principal de creación y unión a servidores.
  * **Comunicación en Tiempo Real:** Integración de WebSockets para chats.
  * **Implementación Completa de UI/UX:** Utilizar **shadcn/ui** y **Tailwind CSS** para replicar la interfaz de Discord.

## 👨🏻‍💻 Autor

Hecho con ❤️ por **Brad Moyetones**.
