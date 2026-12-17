---
name: frontend-design
description: Build polished, accessible, responsive frontend interfaces with maintainable component architecture.
---

# Frontend Design

## Process
1. Inspect the existing stack, routing, components, styles and package scripts before changing code.
2. Reuse the project's conventions and dependencies; do not replace the framework without a reason.
3. Translate the design into semantic components with clear ownership and minimal duplication.
4. Implement responsive layouts mobile-first, including safe areas and touch interactions.
5. Add loading, empty, error, success and disabled states.
6. Check accessibility: semantic HTML, labels, keyboard navigation, focus visibility and contrast.
7. Run available lint, typecheck, tests and build commands; report exact results.

## Rules
- Do not fabricate API responses or hide failing states.
- Avoid unnecessary dependencies and global CSS overrides.
- Keep secrets out of client bundles and repository files.
- Do not mark work complete without checking the actual diff and build output.
