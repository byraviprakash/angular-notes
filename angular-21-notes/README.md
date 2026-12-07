# Angular Full Course: Notes

Section-by-section notes for the YouTube course **[Angular Full Course for Beginners in Hindi](https://www.youtube.com/watch?v=t7oFCUmBJO0)** by *Code Step By Step* (about 10h 49m, 65 sections). One file per section.

## How these notes were made

- **Section names and timestamps** come from the video's chapter list. Each file links to the exact time in the video.
- **All code is copied as-is from the course's official source code** ([github.com/anil-sidhu/angular-21](https://github.com/anil-sidhu/angular-21), one branch per lesson). Each code block links to its branch or commit. The code is not retyped from the screen, so it is exact.
- Explanations are written in English from a senior engineer / tutor point of view. Each section ends with **🧑‍🏫 Senior engineer notes**: best practices, pitfalls, and corrections.
- **❗ Correction** marks a place where the video's code has a bug or a better practice exists. The original code stays unchanged in the code block, and the fix is shown in the notes.
- **⚠️ Reconstructed** marks the only code that is *not* from the repo, because the repo has no branch for it: the `ngSwitch` example (section 28) and `db.json` for JSON Server (section 56). Code marked *suggested* is my own improvement, not from the video.
- **Repo extras**: a few lessons are in the repo but not in the chapter list (counter app, lifecycle hooks, dynamic component loading). They're included in the closest section and marked *Extra in the repo*.

## Contents

### Getting started

| # | Section | Video |
|---|---|---|
| 01 | [Introduction to Angular](01-introduction-to-angular.md) | [0:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=0s) |
| 02 | [Angular Setup in macOS](02-angular-setup-in-macos.md) | [4:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=240s) |
| 03 | [Angular Setup in Windows OS](03-angular-setup-in-windows-os.md) | [15:50](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=950s) |
| 04 | [First Code or Hello World in Angular](04-first-code-or-hello-world-in-angular.md) | [24:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=1455s) |
| 05 | [File and Folder Structure in Angular App](05-file-and-folder-structure-in-angular-app.md) | [34:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=2055s) |
| 06 | [Angular Interpolation](06-angular-interpolation.md) | [52:25](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=3145s) |
| 07 | [Angular Command Line Interface](07-angular-command-line-interface.md) | [1:02:47](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=3767s) |

### Components, templates & binding

| # | Section | Video |
|---|---|---|
| 08 | [Angular Components](08-angular-components.md) | [1:11:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=4294s) |
| 09 | [Events and Click Event in Angular](09-events-and-click-event-in-angular.md) | [1:22:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=4965s) |
| 10 | [Data Types in Angular](10-data-types-in-angular.md) | [1:39:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=5959s) |
| 11 | [Angular Property Binding](11-angular-property-binding.md) | [1:55:04](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=6904s) |

### Signals

| # | Section | Video |
|---|---|---|
| 12 | [Angular Signals](12-angular-signals.md) | [2:03:28](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=7408s) |
| 13 | [Types of Angular Signals](13-types-of-angular-signals.md) | [2:12:33](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=7953s) |
| 14 | [Computed Signals in Angular](14-computed-signals-in-angular.md) | [2:15:40](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=8140s) |
| 15 | [Effect in Angular](15-effect-in-angular.md) | [2:24:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=8678s) |
| 16 | [Angular Signals Data Types](16-angular-signals-data-types.md) | [2:36:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=9377s) |
| 17 | [Get and Set Values with Input Fields](17-get-and-set-values-with-input-fields.md) | [2:43:52](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=9832s) |

### Styling & control flow

| # | Section | Video |
|---|---|---|
| 18 | [Style Options and Rules in Angular 22](18-style-options-and-rules-in-angular-22.md) | [2:48:31](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=10111s) |
| 19 | [Angular 22 Control Flow Statements](19-angular-22-control-flow-statements.md) | [3:04:24](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=11064s) |
| 20 | [@for and For Loop in Angular](20-for-and-for-loop-in-angular.md) | [3:16:47](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=11807s) |
| 21 | [@switch and Switch Statement in Angular](21-switch-and-switch-statement-in-angular.md) | [3:29:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=12578s) |

### Two-way binding & To-Do

| # | Section | Video |
|---|---|---|
| 22 | [Two-Way Data Binding](22-two-way-data-binding.md) | [3:37:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=13065s) |
| 23 | [Angular Signals Getter and Setter](23-angular-signals-getter-and-setter.md) | [3:51:20](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=13880s) |
| 24 | [To-Do List with Signals](24-to-do-list-with-signals.md) | [3:58:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=14318s) |

### Directives

| # | Section | Video |
|---|---|---|
| 25 | [Directives in Angular 22](25-directives-in-angular-22.md) | [4:11:20](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=15080s) |
| 26 | [ngFor Directive in Angular](26-ngfor-directive-in-angular.md) | [4:18:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=15495s) |
| 27 | [ngIf Directive in Angular](27-ngif-directive-in-angular.md) | [4:25:22](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=15922s) |
| 28 | [ngSwitch Directive in Angular](28-ngswitch-directive-in-angular.md) | [4:32:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=16335s) |

### Component communication & state

| # | Section | Video |
|---|---|---|
| 29 | [Inline Component](29-inline-component.md) | [4:39:55](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=16795s) |
| 30 | [Pass Data from Parent to Child in Angular](30-pass-data-from-parent-to-child-in-angular.md) | [4:47:27](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=17247s) |
| 31 | [Pass Data from Child to Parent Component](31-pass-data-from-child-to-parent-component.md) | [4:59:11](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=17951s) |
| 32 | [Global State with Signals](32-global-state-with-signals.md) | [5:08:05](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=18485s) |
| 33 | [To-Do App in Angular with Signals](33-to-do-app-in-angular-with-signals.md) | [5:19:22](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19162s) |
| 34 | [Make Angular Component Without CLI](34-make-angular-component-without-cli.md) | [5:25:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19500s) |

### Pipes

| # | Section | Video |
|---|---|---|
| 35 | [Pipes in Angular](35-pipes-in-angular.md) | [5:31:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19879s) |
| 36 | [Custom Pipes in Angular](36-custom-pipes-in-angular.md) | [5:41:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=20494s) |

### Routing

| # | Section | Video |
|---|---|---|
| 37 | [Routing in Angular](37-routing-in-angular.md) | [5:55:10](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=21310s) |
| 38 | [Header Component for Angular Routing](38-header-component-for-angular-routing.md) | [6:04:30](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=21870s) |
| 39 | [404 Page and Redirection in Angular Routing](39-404-page-and-redirection-in-angular-routing.md) | [6:12:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=22337s) |
| 40 | [Query Params in Angular Routing](40-query-params-in-angular-routing.md) | [6:21:42](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=22902s) |
| 41 | [Route Params in Angular Routing](41-route-params-in-angular-routing.md) | [6:31:58](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=23518s) |
| 42 | [Dynamic Routing in Angular](42-dynamic-routing-in-angular.md) | [6:44:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=24257s) |
| 43 | [Nested or Child Routing in Angular 22](43-nested-or-child-routing-in-angular-22.md) | [6:59:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=25159s) |
| 44 | [Lazy Loading with Routing in Angular](44-lazy-loading-with-routing-in-angular.md) | [7:10:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=25800s) |

### Forms

| # | Section | Video |
|---|---|---|
| 45 | [Forms in Angular](45-forms-in-angular.md) | [7:19:08](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=26348s) |
| 46 | [Reactive Forms in Angular](46-reactive-forms-in-angular.md) | [7:22:12](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=26532s) |
| 47 | [Reactive Forms Validation](47-reactive-forms-validation.md) | [7:39:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=27585s) |
| 48 | [Signal Forms in Angular 22](48-signal-forms-in-angular-22.md) | [7:51:08](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=28268s) |
| 49 | [Signal Forms Validation](49-signal-forms-validation.md) | [7:58:32](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=28712s) |
| 50 | [Template-Driven Forms](50-template-driven-forms.md) | [8:08:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=29318s) |

### Services & APIs (CRUD)

| # | Section | Video |
|---|---|---|
| 51 | [Services in Angular](51-services-in-angular.md) | [8:16:18](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=29778s) |
| 52 | [API in Angular 22](52-api-in-angular-22.md) | [8:26:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=30394s) |
| 53 | [Call API in Angular](53-call-api-in-angular.md) | [8:32:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=30720s) |
| 54 | [Interface for API Data in Angular 22](54-interface-for-api-data-in-angular-22.md) | [8:42:52](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=31372s) |
| 55 | [Dynamic Routing with API](55-dynamic-routing-with-api.md) | [8:53:07](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=31987s) |
| 56 | [JSON Server for API in Angular](56-json-server-for-api-in-angular.md) | [9:08:30](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=32910s) |
| 57 | [Integrate JSON Server API in Angular](57-integrate-json-server-api-in-angular.md) | [9:19:54](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=33594s) |
| 58 | [Integrate POST API in Angular](58-integrate-post-api-in-angular.md) | [9:29:06](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=34146s) |
| 59 | [Call Delete API in Angular 22](59-call-delete-api-in-angular-22.md) | [9:43:20](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=35000s) |
| 60 | [Populate Data in Angular Form](60-populate-data-in-angular-form.md) | [9:51:36](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=35496s) |
| 61 | [Call PUT API to Update Data](61-call-put-api-to-update-data.md) | [10:06:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=36360s) |

### UI libraries, build & deploy

| # | Section | Video |
|---|---|---|
| 62 | [Tailwind CSS with Angular](62-tailwind-css-with-angular.md) | [10:14:01](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=36841s) |
| 63 | [Material UI with Angular](63-material-ui-with-angular.md) | [10:30:58](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=37858s) |
| 64 | [Make Angular Production Build](64-make-angular-production-build.md) | [10:38:29](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=38309s) |
| 65 | [Deploy Angular App](65-deploy-angular-app.md) | [10:44:39](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=38679s) |

## How to use these notes

1. Clone the repo and check out a lesson's branch to run its code: `git clone https://github.com/anil-sidhu/angular-21 && cd angular-21 && git checkout signals && npm install && ng serve`.
2. Read the section, run the code, then apply the fixes from **Senior engineer notes** yourself. That's the best practice exercise.
