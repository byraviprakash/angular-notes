# 01. Introduction to Angular

> ⏱️ Video timestamp: [0:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=0s)

## What is Angular?

- **Angular** is a front-end framework by Google for building **single-page applications (SPAs)** with **TypeScript**.
- An Angular app is a **tree of components**. Each component = a TypeScript class + an HTML template + CSS styles.
- Angular gives you everything in one package: components, routing, forms, HTTP client, dependency injection, testing tools and a CLI.
- **Angular vs. AngularJS**: AngularJS (1.x) was the old JavaScript framework. "Angular" (2+) is a complete rewrite in TypeScript. This course uses the modern version.

## What's new in modern Angular (v17 → v21) that this course uses

| Feature | What it means |
|---|---|
| **Standalone components** | No `NgModule` needed. Components import what they use directly via `imports: []`. |
| **Signals** | New reactive state primitive: `signal()`, `computed()`, `effect()`. |
| **Built-in control flow** | `@if`, `@for`, `@switch` in templates instead of `*ngIf` / `*ngFor`. |
| **Zoneless by default (v21)** | New apps no longer need `zone.js`; change detection is driven by signals and events. |
| **Signal Forms (v21, experimental)** | A new forms API built on signals (`form()`, `[field]`). |
| **Vitest** | New projects use Vitest as the unit-test runner. |

## Who this course is for
Beginners, students, working developers, and anyone preparing for Angular interviews. You should know basic **HTML, CSS and JavaScript**; TypeScript basics help.

## Course roadmap
Setup → first app → templates & binding → signals → control flow → directives → component communication → pipes → routing → forms → services & APIs (CRUD with JSON Server) → Tailwind / Angular Material → production build & deployment.

_No code in this section._

## 🧑‍🏫 Senior engineer notes


- **Angular 21 in one line**: standalone components, signals for state, built-in control flow, and **zoneless** change detection by default. Keeping UI state in **signals** (as this course does) is the habit that makes all of this work well.
- Signal Forms are **experimental** in Angular 21: great to learn, but check the docs of your exact version because the API can still change.
- Learn in this order of importance for real jobs: **components & templates → signals → routing → services/DI → HttpClient → forms**. Styling libraries come last.
- Interview tip: be able to explain *why* signals exist (fine-grained reactivity, zoneless change detection) and the difference between `signal`, `computed` and `effect`.

---
[🏠 Index](README.md) · [Next ➡️](02-angular-setup-in-macos.md)
