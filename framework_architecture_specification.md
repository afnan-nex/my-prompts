# FRAMEWORK.md — Cross-Platform Rust Application Architecture

> **AI AGENT DIRECTIVE:** Read this document before generating code, scaffolding directories, or adding dependencies. All applications built in this workspace follow the **ArtCraft Dual-Target Rust Architecture**: heavy compute, state management, file I/O, and persistence live strictly in **Rust**, while the presentation layer targets either **Pure Rust (`egui` + WASM)** or **Tauri 2.x + TypeScript/React** depending on the app profile.

---

## 1. Core Architectural Philosophy

1. **Rust-First Core (`core` crate):** Business logic, data models, cryptography, media processing, and network clients must be written in pure, UI-agnostic Rust so they can be shared across desktop, mobile, and WebAssembly targets.
2. **Zero-Electron Footprint:** Never introduce Node.js runtimes or Electron wrappers for desktop builds. Rely on OS-native webviews (Tauri 2.x) or direct GPU rendering (`wgpu` / `glow` via `egui`).
3. **Strict Boundary Separation:** The UI layer is a thin reactive view. It dispatches typed commands/intents to the Rust core and renders state snapshots. Never put business logic, SQL queries, or heavy file parsing inside UI components.
4. **Local-First & Offline-Capable:** Default to local SQLite persistence and local filesystem storage with deterministic state synchronization.

---

## 2. Technology Stack & Crate Standards

### Track A: Pure Native & WebAssembly (`native-egui` profile)
*Use this track for high-framerate tools, creative editors, utilities, and apps requiring identical native + browser WASM builds.*
* **UI Framework:** `eframe` + `egui` (Immediate-mode GUI)
* **Graphics Backend:** `wgpu` (preferred) or `glow`
* **Web Target:** `wasm-bindgen`, `web-sys`, `trunk` (for WASM bundling)
* **Async Runtime:** `tokio` (native) / `wasm-bindgen-futures` (web)

### Track B: Rich Document & Web-Ecosystem Apps (`tauri-hybrid` profile)
*Use this track when complex DOM layouts, rich text editors, or 3D web ecosystems (Three.js/Konva) are required.*
* **Shell & IPC:** `tauri` (v2.x)
* **Frontend:** React 19+, TypeScript (strict mode), Vite, Tailwind CSS
* **Type Synchronization:** `tauri-specta` or `ts-rs` (Auto-generate TypeScript bindings from Rust structs—never manually duplicate types).

### Shared Backend & Core Crates (Both Tracks)
* **Serialization:** `serde`, `serde_json`, `bincode` (for binary IPC/state)
* **Database:** `sqlx` (compile-time checked async SQLite) or `rusqlite`
* **Error Handling:** `thiserror` (for library/core errors), `anyhow` (for top-level application errors)
* **Logging & Telemetry:** `tracing`, `tracing-subscriber`
* **HTTP / Streaming:** `reqwest` (with `rustls-tls`, never OpenSSL)

---

## 3. Standard Workspace Directory Structure

Every project must be initialized as a **Cargo Workspace** to enforce modularity and fast incremental compilation:

```text
project-root/
├── Cargo.toml                  # Workspace definition & shared dependency versions
├── FRAMEWORK.md                # This architectural specification
├── crates/
│   ├── app-core/               # Pure Rust domain logic, models, services (UI-agnostic)
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── models/         # Serde-serializable domain structs & enums
│   │   │   ├── db/             # SQLite migrations & repository queries
│   │   │   ├── services/       # API clients, file processors, background workers
│   │   │   └── error.rs        # Typed errors via `thiserror`
│   │   └── Cargo.toml
│   ├── app-native/             # Track A: Pure Rust eframe/egui entry point (Desktop + WASM)
│   │   ├── src/
│   │   │   ├── main.rs         # Native window & WASM bootstrap
│   │   │   ├── app.rs          # Main eframe::App state & update loop
│   │   │   └── ui/             # Modular egui panels, widgets, and viewports
│   │   └── Cargo.toml
│   └── src-tauri/              # Track B: Tauri 2.x shell & IPC command handlers
│       ├── src/
│       │   ├── main.rs
│       │   ├── lib.rs          # Tauri builder, plugins, and state injection
│       │   └── commands.rs     # Thin #[tauri::command] wrappers calling `app-core`
│       ├── tauri.conf.json
│       └── Cargo.toml
└── ui-web/                     # Track B Frontend (Only present if using Tauri)
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── bindings/           # Auto-generated TS types from Rust
        ├── components/
        └── stores/
```

---

## 4. Coding Rules & AI Agent Guardrails

### Rust Rules
1. **No Unwrap in Production Paths:** Never use `.unwrap()` or `.expect()` in `app-core` or command handlers. Propagate errors using `?` and `thiserror`.
2. **Non-Blocking UI Thread:**
   * In `egui`, `App::update()` runs on every frame (~60–120 FPS). Never perform blocking I/O, network requests, or heavy computation inside `update()`. Spawn background tasks via `tokio::spawn` and communicate back via `std::sync::mpsc` or `tokio::sync::watch` channels, calling `ctx.request_repaint()` when new data arrives.
   * In `Tauri`, all I/O-bound `#[tauri::command]` functions must be `async` so they execute on Tauri's async thread pool rather than blocking the main thread.
3. **Cross-Platform Paths:** Always resolve config, cache, and database directories using the `directories` crate (`ProjectDirs`) or Tauri's `app.path().app_data_dir()`. Never hardcode `/` or `\` path separators; use `std::path::PathBuf`.
4. **TLS & Native Dependencies:** Always enable `rustls-tls` and disable default OpenSSL features on crates like `reqwest` to guarantee painless cross-compilation across Windows, macOS, Linux, and mobile.

### Frontend / IPC Rules (When using Track B: Tauri)
1. **Typed IPC Only:** Every Tauri command must accept and return strongly typed `Serialize`/`Deserialize` structs. Avoid passing raw untyped `serde_json::Value`.
2. **Binary Payloads for Media:** When transferring large buffers (images, audio, canvas frames, 3D meshes) between Rust and the WebView, use Tauri v2's raw `tauri::ipc::Response` (`Vec<u8>`) instead of Base64-encoded JSON strings.

### UI & WASM Rules (When using Track A: `egui`)
1. **WASM Compatibility Check:** Ensure `app-core` compiles cleanly for `wasm32-unknown-unknown` by gating native-only dependencies (like local filesystem paths or native SQLite) behind `#[cfg(not(target_arch = "wasm32"))]`.
2. **Stateful Widgets:** Keep transient UI state (hover animations, text input buffers, open modals) inside dedicated UI state structs, separate from persisted domain models in `app-core`.

---

## 5. Agent Workflow When Starting a New Feature

When asked to implement a new feature or scaffold a new app, follow this sequence:
1. **Clarify Target Track:** Confirm whether the app uses **Track A (`native-egui`)** or **Track B (`tauri-hybrid`)** (default to `native-egui` if cross-platform native + WASM performance is prioritized, or `tauri-hybrid` if rich web UI/canvas is requested).
2. **Define Domain Models First:** Write the Rust structs, enums, and error types in `crates/app-core/src/models/`.
3. **Implement Core Logic & Persistence:** Build the service logic and SQLite queries in `app-core` with unit tests (`cargo test`).
4. **Wire Presentation Layer:** Expose the functionality via `egui` panels (`app-native`) or `#[tauri::command]` endpoints + React bindings (`src-tauri` + `ui-web`).