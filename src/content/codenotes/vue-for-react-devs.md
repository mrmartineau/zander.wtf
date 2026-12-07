---
title: Vue for React developers
tags:
  - vue
  - react
  - cheatsheet
date: git Last Modified
emoji: 💚
---

A guide to Vue 3 for developers coming from React. Everything here uses the Composition API and `<script setup>`, which is the closest Vue gets to function components and hooks.

## Key differences from React

| Concept | React | Vue |
|---------|-------|-----|
| Component format | JSX in a `.tsx` file | Single File Component (`.vue`): `<script>`, `<template>`, `<style>` |
| Rendering | Component function re-runs on every update | `setup` runs once; the template re-renders when its reactive data changes |
| State | `useState` returns a value and a setter | `ref()` returns an object; read and write `.value` |
| Dependency arrays | You list them by hand | Tracked for you |
| Markup | JSX expressions | HTML templates with directives (`v-if`, `v-for`, `v-model`) |
| Children | `children` prop | Slots |
| Two-way binding | Value + `onChange` by hand | `v-model` |
| Styles | Bring your own | `<style scoped>` built in |

## Components

### React

```tsx
type Props = { name: string }

export function Greeting({ name }: Props) {
  return <h1 className="title">Hello, {name}!</h1>
}
```

### Vue

```vue
<script setup lang="ts">
defineProps<{ name: string }>()
</script>

<template>
  <h1 class="title">Hello, {{ name }}!</h1>
</template>

<style scoped>
.title {
  color: rebeccapurple;
}
</style>
```

- Props are available in the template by name. In the script, use the object `defineProps` returns.
- `class`, not `className`.
- `{{ }}` for text, not `{}`.
- `<style scoped>` only applies to this component.

## Props

```vue
<script setup lang="ts">
// Destructuring keeps reactivity (Vue 3.5+). Defaults go in the destructure.
const { name, count = 0 } = defineProps<{
  name: string
  count?: number
}>()
</script>
```

Before Vue 3.5, destructuring props lost reactivity. Use `withDefaults` and `props.name` instead:

```ts
const props = withDefaults(defineProps<{ count?: number }>(), { count: 0 })
```

### Passing props

```vue
<!-- Static string -->
<UserCard name="Alice" />

<!-- Any JS expression needs a `:` (short for v-bind) -->
<UserCard :age="30" :user="currentUser" :active="isActive" />

<!-- Spread an object, like {...props} -->
<UserCard v-bind="user" />
```

## State

### React

```tsx
const [count, setCount] = useState(0)
setCount(count + 1)
setCount((c) => c + 1)
```

### Vue

```vue
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++ // Mutate it. No setter, no functional update.
}
</script>

<template>
  <!-- No .value in the template: refs unwrap themselves -->
  <button @click="increment">{{ count }}</button>
  <button @click="count++">Also fine</button>
</template>
```

### Objects

React wants a new object each time. Vue wants you to mutate it.

```tsx
// React
setUser({ ...user, name: 'Bob' })
setTodos([...todos, newTodo])
```

```ts
// Vue
const user = ref({ name: 'Alice', age: 30 })
user.value.name = 'Bob'

const todos = ref<Todo[]>([])
todos.value.push(newTodo)
```

`reactive()` is the other option. It skips `.value`, but you can't reassign or destructure it without losing reactivity. Most people use `ref` everywhere.

```ts
const state = reactive({ count: 0 })
state.count++

const { count } = state // ❌ count is now a plain number
const { count } = toRefs(state) // ✅ count is a ref
```

## Derived values

`useMemo` becomes `computed`. No dependency array.

```tsx
// React
const total = useMemo(() => items.reduce((sum, i) => sum + i.price, 0), [items])
```

```ts
// Vue
import { computed } from 'vue'

const total = computed(() => items.value.reduce((sum, i) => sum + i.price, 0))
// total.value in the script, {{ total }} in the template
```

Writable computed, for when a derived value also needs a setter:

```ts
const fullName = computed({
  get: () => `${first.value} ${last.value}`,
  set: (value) => {
    ;[first.value, last.value] = value.split(' ')
  },
})
```

## Effects

`useEffect` splits into `watch` (explicit source) and `watchEffect` (tracks whatever it reads).

```tsx
// React
useEffect(() => {
  document.title = `${count} clicks`
}, [count])

useEffect(() => {
  fetchUser(userId)
}, [userId])
```

```ts
// Vue
import { watch, watchEffect } from 'vue'

watchEffect(() => {
  document.title = `${count.value} clicks`
})

// Watch a ref directly
watch(userId, (newId, oldId) => {
  fetchUser(newId)
})

// Watch a prop: pass a getter
watch(
  () => props.userId,
  (id) => fetchUser(id),
  { immediate: true }, // Also run on mount, like useEffect does
)
```

`watch` does not run on mount unless you pass `immediate: true`. `watchEffect` runs at once.

### Cleanup

```ts
watch(query, async (q, _old, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())
  results.value = await search(q, controller.signal)
})
```

## Lifecycle

| React | Vue |
|-------|-----|
| `useEffect(() => {}, [])` | `onMounted(() => {})` |
| `useEffect` cleanup with `[]` | `onUnmounted(() => {})` |
| `useLayoutEffect` | `onBeforeMount` / `onMounted` (DOM is ready in `onMounted`) |
| Render body | `<script setup>` body (runs once) |
| `useEffect` with no deps | `onUpdated(() => {})` (rarely needed) |

```ts
import { onMounted, onUnmounted } from 'vue'

onMounted(() => window.addEventListener('resize', onResize))
onUnmounted(() => window.removeEventListener('resize', onResize))
```

## Template syntax

### Conditionals

```tsx
// React
{isLoggedIn ? <Dashboard /> : <Login />}
{error && <p>{error}</p>}
```

```vue
<!-- Vue -->
<Dashboard v-if="isLoggedIn" />
<Login v-else />

<p v-if="error">{{ error }}</p>

<!-- v-show toggles display: none instead of removing the element -->
<Modal v-show="open" />
```

Use `<template v-if>` to wrap several elements without a wrapper div, like a fragment.

### Lists

```tsx
// React
{todos.map((todo) => <li key={todo.id}>{todo.text}</li>)}
```

```vue
<!-- Vue -->
<li v-for="todo in todos" :key="todo.id">{{ todo.text }}</li>

<!-- With the index -->
<li v-for="(todo, index) in todos" :key="todo.id">{{ index }}: {{ todo.text }}</li>

<!-- Over a range: 1 to 5 -->
<span v-for="n in 5" :key="n">{{ n }}</span>
```

Don't put `v-if` and `v-for` on the same element. Filter in a `computed` instead.

### Events

```tsx
// React
<button onClick={() => setOpen(true)}>Open</button>
<form onSubmit={(e) => { e.preventDefault(); save() }}>
```

```vue
<!-- Vue: @ is short for v-on -->
<button @click="open = true">Open</button>

<!-- Modifiers do the boilerplate -->
<form @submit.prevent="save">
<input @keyup.enter="search" />
<div @click.self="close">
```

### Classes and styles

```tsx
// React
<div className={clsx('card', { active: isActive })} style={{ fontSize: '12px' }} />
```

```vue
<!-- Vue: object and array syntax built in. Static class merges with :class -->
<div class="card" :class="{ active: isActive }" :style="{ fontSize: '12px' }" />
<div :class="['card', size, { active: isActive }]" />
```

### Raw HTML

```tsx
<div dangerouslySetInnerHTML={{ __html: html }} />
```

```vue
<div v-html="html" />
```

## Forms and v-model

```tsx
// React
const [name, setName] = useState('')
<input value={name} onChange={(e) => setName(e.target.value)} />
```

```vue
<!-- Vue -->
<script setup lang="ts">
const name = ref('')
const agreed = ref(false)
const size = ref('m')
</script>

<template>
  <input v-model="name" />
  <input v-model.trim="name" />
  <input v-model.number="age" type="number" />
  <input v-model="agreed" type="checkbox" />
  <select v-model="size">
    <option value="s">Small</option>
    <option value="m">Medium</option>
  </select>
</template>
```

### v-model on your own components

`defineModel` (Vue 3.4+) gives you a ref that writes back to the parent.

```vue
<!-- Child: SearchInput.vue -->
<script setup lang="ts">
const query = defineModel<string>({ required: true })
</script>

<template>
  <input v-model="query" />
</template>
```

```vue
<!-- Parent -->
<SearchInput v-model="search" />
```

## Callbacks and events

React passes functions down as props. Vue components emit events up.

```tsx
// React
<TodoItem todo={todo} onDelete={(id) => remove(id)} />

function TodoItem({ todo, onDelete }) {
  return <button onClick={() => onDelete(todo.id)}>Delete</button>
}
```

```vue
<!-- Parent -->
<TodoItem :todo="todo" @delete="remove" />
```

```vue
<!-- TodoItem.vue -->
<script setup lang="ts">
const props = defineProps<{ todo: Todo }>()
const emit = defineEmits<{
  delete: [id: string]
}>()
</script>

<template>
  <button @click="emit('delete', props.todo.id)">Delete</button>
</template>
```

## Children and slots

```tsx
// React
function Card({ title, children, footer }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      {children}
      <footer>{footer}</footer>
    </div>
  )
}

<Card title="Hi" footer={<button>OK</button>}>
  <p>Body</p>
</Card>
```

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <h2>{{ title }}</h2>
    <slot />
    <footer><slot name="footer" /></footer>
  </div>
</template>
```

```vue
<Card title="Hi">
  <p>Body</p>
  <template #footer>
    <button>OK</button>
  </template>
</Card>
```

### Scoped slots (render props)

```tsx
// React
<List items={users} renderItem={(user) => <b>{user.name}</b>} />
```

```vue
<!-- List.vue -->
<li v-for="item in items" :key="item.id">
  <slot :item="item" />
</li>

<!-- Parent -->
<List :items="users" v-slot="{ item }">
  <b>{{ item.name }}</b>
</List>
```

## Template refs

```tsx
// React
const inputRef = useRef<HTMLInputElement>(null)
useEffect(() => inputRef.current?.focus(), [])
<input ref={inputRef} />
```

```vue
<!-- Vue 3.5+ -->
<script setup lang="ts">
import { onMounted, useTemplateRef } from 'vue'

const input = useTemplateRef<HTMLInputElement>('search')
onMounted(() => input.value?.focus())
</script>

<template>
  <input ref="search" />
</template>
```

`useRef` for a mutable value that is not state has no direct match. Use a plain `let` in `<script setup>`, because the script only runs once.

## Context

`createContext` + `useContext` becomes `provide` + `inject`.

```ts
// keys.ts
import type { InjectionKey, Ref } from 'vue'

export const ThemeKey: InjectionKey<Ref<'light' | 'dark'>> = Symbol('theme')
```

```ts
// Parent
const theme = ref<'light' | 'dark'>('light')
provide(ThemeKey, theme)

// Any descendant
const theme = inject(ThemeKey) // Ref<'light' | 'dark'> | undefined
const theme = inject(ThemeKey, ref('light')) // With a default
```

Provide a ref, not `.value`, or children won't see updates.

## Custom hooks are composables

Same idea, same `use` prefix. The difference: they run once, so no rules of hooks. You can call them in conditions and loops.

```ts
// useMouse.ts
import { onMounted, onUnmounted, ref } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(e: MouseEvent) {
    x.value = e.pageX
    y.value = e.pageY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}
```

```vue
<script setup lang="ts">
const { x, y } = useMouse()
</script>

<template>{{ x }}, {{ y }}</template>
```

Return refs, not values. [VueUse](https://vueuse.org/) is a large library of ready-made composables.

## Ecosystem

| React | Vue |
|-------|-----|
| Next.js | [Nuxt](https://nuxt.com/) |
| React Router | [Vue Router](https://router.vuejs.org/) |
| Redux / Zustand | [Pinia](https://pinia.vuejs.org/) |
| TanStack Query | `@tanstack/vue-query` |
| react-hook-form | [VeeValidate](https://vee-validate.logaretm.com/) / [FormKit](https://formkit.com/) |
| Testing Library | `@testing-library/vue` / [Vue Test Utils](https://test-utils.vuejs.org/) |
| React DevTools | [Vue DevTools](https://devtools.vuejs.org/) |
| `React.lazy` | `defineAsyncComponent` |
| `createPortal` | `<Teleport to="body">` |
| `memo` | Not needed: components only re-render when their own data changes |

## Common gotchas for React developers

1. **Forgetting `.value`** in the script. The template unwraps refs, the script does not.
2. **Replacing instead of mutating.** Spreading into a new object works, but you don't need to.
3. **Destructuring `reactive()`** loses reactivity. Use `toRefs`, or use `ref`.
4. **`watch` doesn't run on mount.** Add `{ immediate: true }`, or use `watchEffect`.
5. **Watching `props.id` directly** watches a plain value once. Pass a getter: `watch(() => props.id, ...)`.
6. **`:` matters.** `count="1"` passes the string `"1"`. `:count="1"` passes the number.
7. **No stale closures.** The script runs once and reads live refs, so no `useCallback` and no dependency arrays.
8. **Events go up with `emit`**, not callback props. Callback props still work, but they aren't idiomatic.

## Resources

- [Vue docs](https://vuejs.org/guide/introduction.html) (pick "Composition API" in the sidebar toggle)
- [Vue SFC Playground](https://play.vuejs.org/)
- [VueUse](https://vueuse.org/)
- [Nuxt docs](https://nuxt.com/docs)
