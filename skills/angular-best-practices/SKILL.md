---
name: angular-best-practices
description: >
  Build, review and refactor modern Angular applications following
  the official Angular documentation and recommended best practices.
---

# Angular Best Practices

Use this skill when:

- creating Angular components
- reviewing Angular code
- refactoring Angular applications
- working with Signals
- designing Angular architecture
- working with dependency injection
- designing templates
- creating services

## Source of truth

Always prefer the official Angular documentation:

https://angular.dev

Before recommending an Angular API whose behavior or recommendation
may have changed, verify it against the current Angular documentation.

## Angular rules

### Components

Prefer small and focused components.

Components should primarily handle:

- presentation
- user interaction
- coordination with application services

Avoid placing complex business logic directly inside components.

### Dependency Injection

Prefer:

```ts
private readonly productService = inject(ProductService);
```
