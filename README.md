<div align="center">
  <img src="assets/ferritools-icon-512.png" alt="Logo de FerriTools: Ferris el cangrejo de Rust con una llave inglesa y un destornillador sobre un engranaje" width="180" height="180" />

  <h1>FerriTools</h1>

  <p>
    <strong>Herramientas clásicas y modernas reimaginadas en Rust nativo.</strong><br />
    <em>Clones y ports de aplicaciones de escritorio, audio, impresión 3D y desarrollo — creados con ingeniería asistida por IA y dirección de producto humana.</em>
  </p>

  <p>
    <a href="https://github.com/FerriTools"><img src="https://img.shields.io/badge/GitHub-FerriTools-181717?style=for-the-badge&logo=github" alt="GitHub FerriTools" /></a>
    <img src="https://img.shields.io/badge/Made_with-Rust-E44D26?style=for-the-badge&logo=rust&logoColor=white" alt="Hecho en Rust" />
    <img src="https://img.shields.io/badge/Engineering-AI--Assisted-F97316?style=for-the-badge&logo=sparkles&logoColor=white" alt="Ingeniería asistida por IA" />
    <img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-2EA043?style=for-the-badge" alt="Licencia Open Source" />
  </p>

  <p>
    <a href="#-catálogo-de-herramientas">Herramientas</a> •
    <a href="#-filosofía-ia--gestión-de-producto">Filosofía</a> •
    <a href="#-por-qué-rust">Por qué Rust</a> •
    <a href="#-landing-promocional">Landing Web</a>
  </p>
</div>

---

## 🦀 ¿Qué es FerriTools?

**FerriTools** es una organización de código abierto dedicada a **portar, clonar y reimaginar herramientas populares en Rust puro y nativo**.

Nuestro objetivo es ofrecer alternativas **ultrarrápidas, seguras en memoria y sin dependencias pesadas** (sin Electron, sin Node.js, sin JVM, sin Python) que arranquen al instante, consuman una fracción de los recursos habituales y mantengan una experiencia de usuario cuidada al detalle.

---

## 🛠️ Catálogo de Herramientas

| Herramienta | Categoría | Descripción | Stack / Destacados | Licencia |
| :--- | :--- | :--- | :--- | :--- |
| [**FerriSlicer**](https://github.com/FerriTools/FerriSlicer) | Impresión 3D / Maker | Slicer de impresión 3D rápido y seguro en memoria, inspirado en OrcaSlicer/PrusaSlicer. | `egui`, `rayon` · Slicing paralelo, soportes orgánicos en árbol, 114 impresoras, 155 filamentos, G-code para Klipper/Bambu/Marlin y modo CLI. | MIT |
| [**FerriWalk**](https://github.com/FerriTools/FerriWalk) | Audio / Escritorio | Reproductor de MP3 y audio nativo inspirado en los Walkman clásicos, donde cada álbum es una cinta de casete en su caja acrílica. | `egui`, `rodio`, `SQLite` · 6 skins clásicas, modo Mini Walkman transparente, ecualizador gráfico de 5 bandas + MEGA BASS, bandeja de sistema Linux e interfaz ES/EN/CA. | MIT |
| [**FerriLSP**](https://github.com/FerriTools/FerriLSP) | DevTools / Editores | **13 Language Servers (LSP 3.18)** independientes en Rust 100% seguro (`#![forbid(unsafe_code)]`) + **Desktop Studio** interactivo. | Binarios `--stdio` de ~460–570 KB, análisis en ~40 µs, cero Node/JVM/Python. Cubre TS/JS, YAML, Tailwind, SQL, Bash, HTML, CSS, JSON, ESLint, Dockerfile, Markdown, XML y Laravel/Blade. | MIT / Apache-2.0 |

> 💡 **¿Más herramientas en camino?** FerriTools está en crecimiento continuo. Cada nuevo port busca resolver una necesidad real con binarios ligeros, código mantenible y soporte multiplataforma.

---

## 🤖 Filosofía: IA + Gestión de Producto

En **FerriTools** apostamos con total transparencia por un modelo de desarrollo moderno **AI-Assisted, Human-Directed**:

1. **Visión y Gestión de Producto (Humano):** Definición del alcance, elección de herramientas a portar, diseño de la experiencia de usuario (UX), criterios de calidad, pruebas manuales y validación del producto final.
2. **Ingeniería y Portado (IA):** Agentes de IA especializados redactan, refactorizan, optimizan y prueban el código en Rust siguiendo buenas prácticas de seguridad en memoria y rendimiento nativo.
3. **Iteración Rápida y Control de Calidad:** Cada versión se revisa, compila y valida sobre casos de uso reales (archivos STL complejos, bibliotecas musicales grandes, servidores LSP en editores como Openidea, Neovim, Helix, Zed o VS Code).
4. **Open Source desde el primer día:** Todo el código, las pruebas y los binarios se publican abiertos para que cualquiera pueda usarlos, auditarlos o contribuir.

---

## ⚡ ¿Por qué Rust?

- **Rendimiento nativo real:** Compilación directa a código máquina con paralelismo seguro (`rayon`) y latencias de microsegundos.
- **Seguridad en memoria sin recolector de basura:** Adiós a fugas silenciosas, *crashes* inesperados o pausas de GC en pleno uso.
- **Binarios autónomos y diminutos:** Ejecutables portables que no te obligan a instalar gigabytes de runtimes externos.
- **Interfaz fluida a 60 FPS:** Aplicaciones de escritorio ligeras con `egui` / `eframe` e integración nativa en Linux, macOS y Windows.

---

## 🌐 Landing Promocional

Este repositorio incluye una landing page estática y multilingüe (**ES / EN / CA**) con modo claro/oscuro automático, diseñada para promocionar todo el ecosistema FerriTools (lista para abrir localmente o desplegar en **GitHub Pages**):

- Archivo principal: [`landing/index.html`](landing/index.html)
- Icono de la organización: [`assets/ferritools-icon.png`](assets/ferritools-icon.png) (1024×1024, listo para avatar de GitHub)

---

## 🤝 Contribuir y Sugerencias

¿Hay alguna aplicación clásica o herramienta de desarrollo que te gustaría ver portada a Rust nativo?

- Abre un *issue* en cualquiera de nuestros repositorios en [**github.com/FerriTools**](https://github.com/FerriTools).
- Comparte mejoras de UX, reportes de errores o Pull Requests.

---

<div align="center">
  <sub>Hecho con 🦀 Rust, herramientas de ingeniería e IA — gestionado con cariño por <strong>FerriTools</strong>.</sub>
</div>
