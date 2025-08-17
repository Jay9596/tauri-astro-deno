# Tauri + Astro + Deno

This template should help get you started developing with Tauri in Astro with Deno runtime.

![App Screen](./public/App.png)

## Getting Started

```sh
git clone https://github.com/Jay9596/tauri-astro-deno.git
```

Install dependencies
```sh
deno install --allow-scripts
```

To run:
```sh
deno task tauri dev
```

To build:
```
deno task tauri build
```

## Project Structure

```
└── 📁tauri-app
    └── 📁src
        └── 📁assets
            └── 📁images
        └── 📁components
        └── 📁layouts
        └── 📁pages
        └── 📁styles
        ├── env.d.ts
        ├── main.ts
    └── 📁src-tauri
        └── 📁icons
        └── 📁src
        ├── .gitignore
        ├── build.rs
        ├── Cargo.lock
        ├── Cargo.toml
        ├── tauri.conf.json
    ├── .gitignore
    ├── astro.config.mjs
    ├── deno.jsonc
    ├── deno.lock
    ├── package.json
    ├── README.md
    ├── tsconfig.json
    └── vite.config.ts
```

- `src/*` - Your frontend source code [Astro Project Structure](https://docs.astro.build/en/basics/project-structure/)
- `src-tauri/*` - Your Rust backend code [Tauri Project Structure](https://tauri.app/start/project-structure/)
- `deno.jsonc` + `package.json` - to configure Deno and other tasks (run dev, build, test, etc.)

## To learn more
Feel free to check out:
- [Tauri](https://tauri.app/start/)
- [Astro](https://docs.astro.build/en/getting-started/)
- [Deno](https://docs.deno.com/runtime/)


## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [Astro](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode) + [Deno](https://marketplace.visualstudio.com/items?itemName=denoland.vscode-deno) +  [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
