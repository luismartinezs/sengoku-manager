# AGENTS.md

> **Instruction:** Read this file before planning or executing tasks.

## 1. Stack
* **Frontend:** Astro + Vue 3.
* **Backend:** Express + Drizzle ORM (Postgres).
* **State:** Pinia (Vue) / TanStack Query.
* **Testing:** Vitest.

## 2. Architecture: Vertical Slices
* **`modules/`**: Code organized by domain (e.g., `modules/auth`, `modules/gallery`).
* **`shared/`**: Generic utilities only.
* **No Barrel Files:** Import directly from the source file.

## 3. Coding Standards
* **Paradigm:** Functional programming over classes.
* **Naming:** kebab-case files, PascalCase components.
* **Testing:** Mock external APIs. Test behavior, not implementation.

## 4. Specifics
* **Vue:** <script setup lang="ts"> first.
* **APIs:** Use Drizzle for DB, native fetch for requests.