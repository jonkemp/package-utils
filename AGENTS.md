# Working on package-utils

The public CommonJS entry point is `index.js`. Check both its exports and the helper implementations under `lib/`. Add regression cases in `test/` for changes to shared callback, property or collection behavior.

## Build side effects

`npm run build` and the `prepublishOnly` hook write **outside this checkout**. Rollup produces these files relative to the repository root.

| Source | Destination |
| --- | --- |
| `lib/flatten.js` | `../flat-util/index.js` |
| `lib/for-each.js` | `../for-each-plus/index.js` |
| `lib/map.js` | `../map-plus/index.js` |

For a build check, use a disposable clone under an empty parent directory. For an intentional refresh, inspect each sibling working tree first and review the generated diffs separately.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. Mocha exercises the source directly. The tests do not require regenerating sibling packages.
