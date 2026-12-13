# Task RSS-AQ-1-2-1: Configure TypeScript Strict Mode (10 points)

## Description

Configure TypeScript and Angular compiler options in strict mode to enforce strong typing and catch template and runtime errors at compile time.

## Acceptance Criteria

- `tsconfig.json` enables `"strict": true`, `"noImplicitAny": true`, `"noImplicitReturns": true`, and `"noFallthroughCasesInSwitch": true`.
- `angularCompilerOptions` enables `"strictTemplates": true`, `"strictInjectionParameters": true`, and `"strictInputAccessModifiers": true`.
- Explicit `any` is not used anywhere in the codebase.
- The project compiles cleanly with `ng build` under strict settings.

## Useful Links

- [Angular — Strict Mode](https://angular.dev/reference/configs/file-structure#tsconfigjson)
- [TypeScript — Compiler Options](https://www.typescriptlang.org/tsconfig)
