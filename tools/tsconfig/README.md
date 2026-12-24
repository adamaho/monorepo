# @monorepo/tool-tsconfig

Shared TypeScript configurations for this Turborepo.

## Exports

- `@monorepo/tool-tsconfig/base`: strict baseline compiler defaults.
- `@monorepo/tool-tsconfig/effect`: Effect diagnostics with bundler resolution and no ambient types.
- `@monorepo/tool-tsconfig/effect-node`: the `effect` preset with NodeNext resolution and Node.js types.

The presets extend `@adamaho/nopeus-tsconfig` from the workspace catalog.
The Effect preset disables `unstableApiUsage` diagnostics so packages can
intentionally use Effect's unstable APIs. Installing dependencies patches the
TypeScript compiler with the catalog's `@effect/tsgo` version via this package's
`prepare` script.

## Usage in a workspace package

1. Add this package and the Node.js types to the workspace's `package.json`:

```json
{
  "type": "module",
  "imports": {
    "#src/*": "./src/*"
  },
  "devDependencies": {
    "@monorepo/tool-tsconfig": "workspace:*",
    "@types/node": "catalog:"
  }
}
```

Both `effect` and `effect-node` resolve package-local aliases from `package.json`.
Use imports such as `#src/billing/calculate-total.ts` with explicit TypeScript
extensions. Add `#test/*` only when a `test` folder exists. See the
[package import conventions](../../CONTRIBUTING.md#package-imports) for tests,
workspace boundaries, and build output requirements.

2. Extend the workspace `tsconfig.json`:

```json
{
  "extends": "@monorepo/tool-tsconfig/effect-node",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Browser packages can extend `effect-node` and add `DOM` and `DOM.Iterable` to
`lib`.
