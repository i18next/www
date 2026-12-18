---
description: "Keys built at run time: which ones the extractor finds by itself, and how to tell it about the rest."
---

# Dynamic keys

Many "dynamic" keys need no configuration: the extractor resolves **finite** dynamic keys
with the TypeScript types and expands every possible variant:

```typescript
// Template literals with unions / ternaries / nullish coalescing:
// -> state.done.title + state.notDone.title
t(`state.${isDone ? 'done' : 'notDone'}.title`)
type Status = 'active' | 'inactive'
declare const status: Status
t(`status.${status}`)                 // -> status.active + status.inactive

// `as const` maps and arrays (also when imported from another file):
const KEYS = ['a', 'b'] as const
KEYS.map((k) => t(`item.${k}`))       // -> item.a + item.b
const MAP = { ok: 'result.ok', err: 'result.err' } as const
t(MAP[someCondition ? 'ok' : 'err'])  // -> result.ok + result.err

// Helper-function return types and `satisfies`-constrained values:
const getStatus = (): Status => fetchStatus()
t(`status.${getStatus()}`)                   // -> status.active + status.inactive
t(`plan.${plan satisfies 'free' | 'pro'}`)   // -> plan.free + plan.pro
```

Resolution is name-based across every scanned file, including through renaming
imports (`import { ResourceStatus as Status } from './types'`). Types declared by
a dependency work too, but only if you let the scan reach them. `node_modules` is
skipped unless an input pattern says otherwise:

```typescript
export default defineConfig({
  extract: {
    input: [
      'src/**/*.{ts,tsx}',
      // declaration file scanned for its types; a `.d.ts` holds no keys to
      // extract
      'node_modules/@acme/api-sdk/dist/*.d.ts',
    ],
  }
});
```

The same applies to a package that ships translatable sources: glob its files and
their keys are extracted like your own.

> **Careful with dependency types:** keys derived from them change when the dependency
> does. If `ResourceStatus` is an enum today and widens to `string` in the next release,
> the keys stop resolving and `removeUnusedKeys` (on by default) deletes them, during an
> `npm update` rather than in a diff you wrote. Consider copying the type into your own
> source instead and guarding it against drift, so a mismatch fails typecheck in CI
> rather than silently emptying a locale file:
>
> ```typescript
> type Equals<A, B> =
>   (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
> type Assert<T extends true> = T;
>
> // drop the `${}` when the upstream type is a string union rather than an enum
> type _driftGuard = Assert<Equals<LocalStatus, `${ResourceStatus}`>>;
> ```
>
> If you do read from `node_modules`, `preservePatterns` keeps the already-translated
> entries alive even when resolution stops producing them.

The extractor reads the types written in your code. It is not the TypeScript
compiler, so it does not infer the type of a value from where the value is used,
with one exception: since 1.97.0, a callback in an object literal with a type
annotation, `satisfies` or `as` gets its parameter types from that type, as in
TypeScript. Generic types are read with the arguments you write, also when an
argument is an object type (since 1.97.0 for an alias like `WithId<T>` below and
for formik's `FormikProps<Values>`):

```typescript
interface Column<TData> { accessorFn?: (row: TData) => unknown }
type Animal = { type: 'DUCK' } | { type: 'DOG' }

const col: Column<Animal> = {
  accessorFn: (row) => t(`animal.${row.type}`), // -> animal.DUCK + animal.DOG
}
// the same with `{ … } satisfies Column<Animal>`, `{ … } as Column<Animal>`
// and arrays, `Column<Animal>[]`

type WithId<T> = T & { id: string }
const label = (item: WithId<Animal>) => t(`animal.${item.type}`) // -> animal.DUCK + animal.DOG
```

The type has to be an interface or a type alias the scan reaches. From a library,
such as `MRT_ColumnDef` from material-react-table, add its declaration file to
`extract.input` (`'node_modules/material-react-table/dist/index.d.ts'`).
Since 1.98.0 the members an interface inherits through `extends` are read too, with
the type arguments of the base, for the type and one level down (`row.original`,
not `cell.row.original`). For material-react-table's
``Cell: ({ row }) => t(`animal.${row.original.type}`)`` that needs TanStack Table's
declarations as well, where `row.original` is declared:
`'node_modules/@tanstack/table-core/build/lib/**/*.d.ts'`.
1.98.0 could hang on a generic interface with `extends` that has the name of a type it
imports under another name from a file the scan does not reach
(`interface TableProps<T> extends BaseProps { variant?: LibTableProps['variant'] }` next to
`import type { TableProps as LibTableProps } from 'some-library'`); 1.99.0 no longer does.

In other cases write the type yourself (`(row: Animal) => …` or
``t(`animal.${(row as Animal).type}`)``):

- callbacks typed through a generic function (`createMRTColumnHelper<Animal>().accessor(...)`),
  declared in a base interface (`extends`), or in an object nested in another
  (`{ columns: [{ accessorFn }] }`);
- callbacks typed by a union or an intersection, such as TanStack Table's `ColumnDef<Animal>`;
- a render prop typed by its component: `<Formik>{(props: FormikProps<Values>) => …}</Formik>`;
- a value whose type TypeScript works out from a generic function's arguments:
  `const item = withId(animal)` needs `const item: WithId<Animal> = withId(animal)`.

Since 1.98.0 the type argument of `useMemo<T>(() => …)` (also `React.useMemo`) and
`useState<T>(…)` types what they return, as an annotation does, so
`useMemo<Column<Animal>[]>(() => [...], [])` works, and so does
`const columns: Column<Animal>[] = useMemo(() => [...], [])`. Before 1.98.0, write
`useMemo(() => [...] satisfies Column<Animal>[], [])`.

Only keys that are **truly runtime-dynamic** (e.g. built from API data) cannot
be statically resolved by any tool. For those, use `preservePatterns` to keep
the existing entries in your translation files:

```typescript
// Code like this:
const key = `user.${role}.permission`; // role comes from the server
t(key);

// With this config:
export default defineConfig({
  extract: {
    preservePatterns: ['user.*.permission']
  }
});

// Will preserve existing keys matching the pattern
```

## Comment-based extraction

Extract keys from comments for documentation or edge cases:

```javascript
// t('welcome.message', 'Welcome to our app!')
// t('user.greeting', { defaultValue: 'Hello!', ns: 'common' })
```

A commented template literal cannot name its keys, so it is not extracted. Instead it keeps the
existing keys it matches, even with `removeUnusedKeys`: `` // t(`QUARTER.${q}`) `` keeps `QUARTER.1`,
`QUARTER.2` and so on, while code can still add new `QUARTER.*` keys. Unlike `preservePatterns`, it
does not stop matching keys from being extracted.
