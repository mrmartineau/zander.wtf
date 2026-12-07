---
title: Solid for React developers
tags:
  - solid
  - react
  - cheatsheet
date: git Last Modified
emoji: 🔷
---

A guide to [Solid](https://www.solidjs.com/) (1.x) for developers coming from React. The JSX looks almost the same. The way it runs does not.

## Key differences from React

| Concept | React | Solid |
|---------|-------|-------|
| Rendering | Component function re-runs on every update | Component function runs **once**; only the DOM that reads a signal updates |
| Virtual DOM | Yes | No: JSX compiles to real DOM nodes |
| State | `useState` returns a value | `createSignal` returns a **getter function** |
| Dependency arrays | You list them by hand | Tracked for you |
| Rules of hooks | Yes | No: call primitives anywhere |
| Props | Plain object, destructure freely | Reactive object: **don't destructure** |
| Conditionals and lists | `&&`, ternaries, `.map` | `<Show>`, `<For>`, `<Switch>` (plain JS works but is slower) |
| `className` | `className` | `class` |

The one idea to hold on to: **the component body is setup code, not render code.** Anything that should update must read a signal inside JSX, an effect or a memo.

## Components

### React

```tsx
type Props = { name: string }

export function Greeting({ name }: Props) {
  return <h1 className="title">Hello, {name}!</h1>
}
```

### Solid

```tsx
import type { Component } from 'solid-js'

type Props = { name: string }

export const Greeting: Component<Props> = (props) => {
  return <h1 class="title">Hello, {props.name}!</h1>
}
```

## State

### React

```tsx
const [count, setCount] = useState(0)

return <button onClick={() => setCount(count + 1)}>{count}</button>
```

### Solid

```tsx
import { createSignal } from 'solid-js'

const [count, setCount] = createSignal(0)

return <button onClick={() => setCount(count() + 1)}>{count()}</button>
```

- `count` is a function. Call it: `count()`.
- The setter works the same, and takes a function too: `setCount((c) => c + 1)`.
- Like React, set a new object or array: `setTodos([...todos(), todo])`. For nested data, use a store (below).

### Why this works

```tsx
function Counter() {
  const [count, setCount] = createSignal(0)
  console.log('runs once') // Never logs again

  return <p>{count()}</p> // Only this text node updates
}
```

## Props: don't destructure

Props are a reactive object. Destructuring reads each value once, at setup, and the component never sees a change.

```tsx
// ❌ name is frozen at its first value
const Greeting = ({ name }: Props) => <h1>{name}</h1>

// ✅ read through props
const Greeting = (props: Props) => <h1>{props.name}</h1>
```

### Default props

```tsx
import { mergeProps } from 'solid-js'

const Button = (rawProps: { size?: 's' | 'm' }) => {
  const props = mergeProps({ size: 'm' }, rawProps)
  return <button class={props.size}>…</button>
}
```

### Rest props

```tsx
// React
const Button = ({ variant, ...rest }) => <button className={variant} {...rest} />
```

```tsx
// Solid
import { splitProps, type JSX } from 'solid-js'

type Props = JSX.ButtonHTMLAttributes<HTMLButtonElement> & { variant: string }

const Button = (props: Props) => {
  const [local, rest] = splitProps(props, ['variant'])
  return <button class={local.variant} {...rest} />
}
```

## Derived values

A plain function is already reactive, because it reads signals when it is called.

```tsx
const [first, setFirst] = createSignal('Ada')
const [last, setLast] = createSignal('Lovelace')

// Fine for cheap values
const fullName = () => `${first()} ${last()}`
```

Use `createMemo` when the work is expensive or many places read it. It caches until a dependency changes. No dependency array.

```tsx
// React
const total = useMemo(() => items.reduce((sum, i) => sum + i.price, 0), [items])
```

```tsx
// Solid
import { createMemo } from 'solid-js'

const total = createMemo(() => items().reduce((sum, i) => sum + i.price, 0))
// total() to read it
```

## Effects

`createEffect` tracks every signal it reads. No dependency array.

```tsx
// React
useEffect(() => {
  document.title = `${count} clicks`
}, [count])
```

```tsx
// Solid
import { createEffect } from 'solid-js'

createEffect(() => {
  document.title = `${count()} clicks`
})
```

Track only some signals with `on`, or read one without tracking it with `untrack`:

```tsx
import { on, untrack } from 'solid-js'

// Runs only when userId changes, even though it reads other signals
createEffect(on(userId, (id) => log(id, filters())))

createEffect(() => {
  console.log(count(), untrack(name)) // name changes don't re-run this
})
```

Don't use effects to sync one signal into another. Use a derived function or `createMemo`.

## Lifecycle

| React | Solid |
|-------|-------|
| `useEffect(() => {}, [])` | `onMount(() => {})` |
| `useEffect` cleanup | `onCleanup(() => {})` |
| `useLayoutEffect` | `onMount` (the DOM exists by then) |
| Render body | Component body (runs once) |

```tsx
import { onCleanup, onMount } from 'solid-js'

onMount(() => window.addEventListener('resize', onResize))
onCleanup(() => window.removeEventListener('resize', onResize))
```

`onCleanup` works inside effects too, and runs before each re-run:

```tsx
createEffect(() => {
  const id = setInterval(tick, delay())
  onCleanup(() => clearInterval(id))
})
```

## Control flow

Plain JS in JSX works, but it re-creates DOM more often. Use the built-in components.

### Conditionals

```tsx
// React
{user ? <Profile user={user} /> : <Login />}
{error && <p>{error}</p>}
```

```tsx
// Solid
import { Match, Show, Switch } from 'solid-js'

<Show when={user()} fallback={<Login />}>
  {(u) => <Profile user={u()} />}
</Show>

<Show when={error()}>
  <p>{error()}</p>
</Show>

<Switch fallback={<p>Not found</p>}>
  <Match when={status() === 'loading'}><Spinner /></Match>
  <Match when={status() === 'error'}><Error /></Match>
</Switch>
```

The `(u) => …` child gets a non-null accessor, so TypeScript knows `u()` is defined.

### Lists

```tsx
// React
{todos.map((todo) => <li key={todo.id}>{todo.text}</li>)}
```

```tsx
// Solid: no key prop. For tracks items by reference.
import { For, Index } from 'solid-js'

<For each={todos()} fallback={<li>No todos</li>}>
  {(todo, index) => <li>{index()}: {todo.text}</li>}
</For>
```

- In `<For>`, the item is a value and the index is a signal.
- `<Index>` is the reverse: the item is a signal and the index is a number. Use it for lists of primitives, or when the position matters more than the item.

### Other built-ins

| React | Solid |
|-------|-------|
| `createPortal(el, document.body)` | `<Portal>…</Portal>` (from `solid-js/web`) |
| `<Suspense>` | `<Suspense>` |
| Error boundary class | `<ErrorBoundary fallback={(err, reset) => …}>` |
| `React.lazy` | `lazy(() => import('./Page'))` |
| `<Component />` from a variable | `<Dynamic component={tag()} />` (from `solid-js/web`) |

## JSX differences

```tsx
// class, not className. classList toggles classes.
<div class="card" classList={{ active: isActive(), disabled: !enabled() }} />

// style takes CSS property names in kebab-case
<div style={{ 'font-size': '12px', 'background-color': bg() }} />

// innerHTML, not dangerouslySetInnerHTML
<div innerHTML={html()} />

// for works as well as htmlFor
<label for="email">Email</label>
```

### Events

```tsx
// onClick: delegated to the document, like React
<button onClick={() => setOpen(true)}>Open</button>

// on:click: a native listener on the element itself
<div on:scroll={onScroll} />

// Pass data without a new closure: [handler, data]
<button onClick={[remove, todo.id]}>Delete</button>
```

`onChange` is the native `change` event. It fires on blur, not on every key press. Use `onInput` for that.

```tsx
<input value={name()} onInput={(e) => setName(e.currentTarget.value)} />
```

## Refs

```tsx
// React
const inputRef = useRef<HTMLInputElement>(null)
useEffect(() => inputRef.current?.focus(), [])
<input ref={inputRef} />
```

```tsx
// Solid: a plain variable. The compiler assigns it.
let input!: HTMLInputElement
onMount(() => input.focus())
<input ref={input} />

// Or a callback
<input ref={(el) => observer.observe(el)} />
```

`useRef` for a mutable value that is not state is just a `let`. The body only runs once.

## Context

```tsx
import { createContext, useContext, type ParentComponent } from 'solid-js'

const ThemeContext = createContext<{ theme: () => string; toggle: () => void }>()

export const ThemeProvider: ParentComponent = (props) => {
  const [theme, setTheme] = createSignal('light')
  const toggle = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'))

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {props.children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const ctx = useContext(ThemeContext)
  if (!ctx) throw new Error('useTheme must be used inside ThemeProvider')
  return ctx
}
```

Pass signals in the value, not their current values. The value object itself never changes, so there is no re-render cascade and no need to memoise it.

## Stores for nested state

`createStore` is the answer to "I'd use `useReducer` or Immer here".

```tsx
import { createStore, produce } from 'solid-js/store'

const [state, setState] = createStore({
  user: { name: 'Ada' },
  todos: [] as Todo[],
})

// Read like a plain object. No call needed.
state.user.name

// Path syntax
setState('user', 'name', 'Grace')
setState('todos', (todos) => [...todos, newTodo])
setState('todos', (t) => t.id === id, 'done', true) // Update matching items

// Or mutate with produce, like Immer
setState(produce((s) => { s.todos.push(newTodo) }))
```

Only the fields that change notify their readers. Same rule as props: don't destructure a store.

## Data fetching

`createResource` is a built-in, small `useQuery`.

```tsx
import { createResource } from 'solid-js'

const [userId, setUserId] = createSignal(1)

// Refetches whenever userId changes
const [user, { refetch, mutate }] = createResource(userId, (id) =>
  fetch(`/api/users/${id}`).then((r) => r.json()),
)

<Suspense fallback={<p>Loading…</p>}>
  <Show when={user()}>{(u) => <h1>{u().name}</h1>}</Show>
</Suspense>

// Also: user.loading, user.error, user.state
```

For caching, retries and mutations, use `@tanstack/solid-query`.

## Custom hooks are just functions

No rules of hooks, no `use` prefix needed (though it still reads well). Return getters, not values.

```tsx
export function useMouse() {
  const [pos, setPos] = createSignal({ x: 0, y: 0 })
  const update = (e: MouseEvent) => setPos({ x: e.pageX, y: e.pageY })

  window.addEventListener('mousemove', update)
  onCleanup(() => window.removeEventListener('mousemove', update))

  return pos
}

const pos = useMouse()
<p>{pos().x}, {pos().y}</p>
```

[Solid Primitives](https://primitives.solidjs.community/) is the VueUse/usehooks equivalent.

## Children

`props.children` can be a getter that creates DOM each time it is read. If you read it more than once, or need to inspect it, wrap it in `children`:

```tsx
import { children, type ParentComponent } from 'solid-js'

const List: ParentComponent = (props) => {
  const resolved = children(() => props.children)
  return <ul>{resolved()}</ul>
}
```

## Ecosystem

| React | Solid |
|-------|-------|
| Next.js | [SolidStart](https://start.solidjs.com/) |
| React Router | [`@solidjs/router`](https://docs.solidjs.com/solid-router) |
| Redux / Zustand | Built-in `createStore` / signals in a module |
| TanStack Query | `@tanstack/solid-query` |
| usehooks | [Solid Primitives](https://primitives.solidjs.community/) |
| Testing Library | `@solidjs/testing-library` |
| `memo`, `useCallback` | Not needed |

## Common gotchas for React developers

1. **Destructuring props** freezes them. Use `props.x`, `splitProps` and `mergeProps`.
2. **Forgetting `()`.** `{count}` renders the function, not the number. `{count()}` is right.
3. **Reading a signal in the component body** reads it once. Move the read into JSX, a memo or an effect.
4. **Early returns** run once. `if (!user()) return <Login />` never updates. Use `<Show>`.
5. **`onChange` on inputs** fires on blur. Use `onInput`.
6. **`.map` in JSX** works, but re-creates every row. Use `<For>`.
7. **No `key` prop.** `<For>` uses the item reference.
8. **Async breaks tracking.** Signals read after an `await` are not tracked by the effect.

## Resources

- [Solid docs](https://docs.solidjs.com/)
- [Solid tutorial](https://www.solidjs.com/tutorial/introduction_basics)
- [Solid Playground](https://playground.solidjs.com/)
- [Solid Primitives](https://primitives.solidjs.community/)
- [SolidStart docs](https://docs.solidjs.com/solid-start)
