<template>
  <main class="app">
    <header class="app__header">
      <h1>Vue Newbie Starter</h1>
      <p class="muted">
        Learn core Vue concepts by interacting with this page:
        reactivity, templates, directives, components, props, emits, computed, watch, and lifecycle.
      </p>
    </header>

     1) Reactivity (ref) + Event Handling 
    <section class="card">
      <h2>1) Reactivity #43; Events</h2>
      <p>
        Count is:
        <strong>{{ count }}</strong>
      </p>
      <div class="row">
        <button @click="increment()">+1</button>
        <button @click="decrement()">-1</button>
        <button @click="reset()">Reset</button>
      </div>
      <p class="muted">Tip: Updating a ref automatically updates the DOM.</p>
    </section>

     2) v-model (Two-way binding) 
    <section class="card">
      <h2>2) v-model (Two-way binding)</h2>
      <label class="stack">
        <span>Your name</span>
        <input
          v-model.trim="name"
          type="text"
          placeholder="Type your name"
        />
      </label>
      <p v-if="name" class="success">
        Hello, {{ name }}!
      </p>
      <p v-else class="muted">Start typing your name above…</p>
    </section>

     3) Components, Props #43; Emits 
    <section class="card">
      <h2>3) Components, Props #43; Emits</h2>
      <p class="muted">
        The child component receives a name via a prop and can request changes via emits.
      </p>
      <GreetingCard :name="name" @update:name="val => (name = val)" />
    </section>

     4) Lists, v-for, keys, class binding 
    <section class="card">
      <h2>4) Lists, v-for, class binding</h2>

      <form class="row" @submit.prevent="addTodo">
        <input
          v-model.trim="newTodoText"
          type="text"
          placeholder="Add a todo"
        />
        <button :disabled="!newTodoText">Add</button>
      </form>

      <ul class="todo-list">
        <TodoItem
          v-for="t in todos"
          :key="t.id"
          :todo="t"
          @toggle="toggleTodo"
          @remove="removeTodo"
        />
      </ul>

      <p class="muted">
        Remaining: {{ remainingCount }} / {{ todos.length }}
      </p>
      <div class="row">
        <button @click="clearCompleted" :disabled="!hasCompleted">
          Clear completed
        </button>
        <button @click="seedTodos">Seed Examples</button>
      </div>
    </section>

     5) Computed, Watch, Lifecycle 
    <section class="card">
      <h2>5) Computed, Watch, Lifecycle</h2>
      <p>
        Last mounted at: <strong>{{ mountedAt }}</strong>
      </p>
      <p>
        Todo summary (computed):
        <strong>{{ summary }}</strong>
      </p>
      <details>
        <summary>Open to see last watch message</summary>
        <pre class="log">{{ lastWatchMessage || "No changes yet…" }}</pre>
      </details>
    </section>

    <footer class="app__footer muted">
      Built with Vue Single-File Components and the Composition API.
    </footer>
  </main>
</template>

<script setup>
// Composition API with <script setup> is the recommended SFC style.
// You'll see: ref/reactive state, computed, watch, lifecycle hooks, and child components.

import { computed, onMounted, ref, watch } from "vue"

// 1) Reactive State (ref)
const count = ref(0)
function increment() {
  count.value++
}
function decrement() {
  count.value--
}
function reset() {
  count.value = 0
}

// 2) v-model example
let name = ref("")

// 4) Todos list with v-for and class binding
let nextId = 1
const newTodoText = ref("")
const todos = ref([])
/**
 * Adds a todo with a unique id.
 */
function addTodo() {
  if (!newTodoText.value) return
  todos.value.push({
    id: nextId++,
    text: newTodoText.value,
    done: false,
  })
  newTodoText.value = ""
}
function toggleTodo(id) {
  const t = todos.value.find((x) => x.id === id)
  if (t) t.done = !t.done
}
function removeTodo(id) {
  todos.value = todos.value.filter((x) => x.id !== id)
}
const remainingCount = computed(() => todos.value.filter((t) => !t.done).length)
const hasCompleted = computed(() => todos.value.some((t) => t.done))
function clearCompleted() {
  todos.value = todos.value.filter((t) => !t.done)
}
function seedTodos() {
  todos.value = [
    { id: (nextId += 1), text: "Learn reactivity", done: true },
    { id: (nextId += 1), text: "Build a small feature", done: false },
    { id: (nextId += 1), text: "Ship something!", done: false },
  ]
}

// 5) Computed, Watch, Lifecycle
const mountedAt = ref("—")
onMounted(() => {
  mountedAt.value = new Date().toLocaleString()
})

const summary = computed(() => {
  const done = todos.value.filter((t) => t.done).length
  const total = todos.value.length
  return `${done} done / ${total} total`
})

const lastWatchMessage = ref("")
watch(
  todos,
  (newVal, oldVal) => {
    const n = newVal.length
    const o = oldVal?.length ?? 0
    lastWatchMessage.value = `Todos changed: ${o} → ${n} (time: ${new Date().toLocaleTimeString()})`
  },
  { deep: true }
)

// 3) Child Components (Props + Emits)
// GreetingCard demonstrates passing data down (props) and sending events up (emits).
const propsDef = {
  name: { type: String, default: "" },
}
const GreetingCard = {
  name: "GreetingCard",
  props: propsDef,
  emits: ["update:name"],
  setup(props, { emit }) {
    const local = ref(props.name)
    // Keep local state in sync if parent prop changes.
    watch(
      () => props.name,
      (val) => (local.value = val)
    )

    function randomize() {
      const samples = ["Vue Fan", "Explorer", "Coder", "Friend"]
      const next = samples[Math.floor(Math.random() * samples.length)]
      emit("update:name", next)
    }

    function apply() {
      emit("update:name", local.value)
    }

    return { local, randomize, apply }
  },
  template: `
    <div class="greet">
      <p>Hello, <strong>{{ name || "Stranger" }}</strong> 👋</p>
      <div class="row">
        <input v-model="local" type="text" placeholder="Set name from child" />
        <button @click="apply">Apply</button>
        <button @click="randomize">Randomize</button>
      </div>
      <p class="muted">This child uses props for input and emits events to update the parent.</p>
    </div>
  `,
}

// TodoItem component for list items
const TodoItem = {
  name: "TodoItem",
  props: {
    todo: {
      type: Object,
      required: true,
    },
  },
  emits: ["toggle", "remove"],
  setup(props, { emit }) {
    function toggle() {
      emit("toggle", props.todo.id)
    }
    function remove() {
      emit("remove", props.todo.id)
    }
    return { toggle, remove }
  },
  template: `
    <li class="todo" :class="{ done: todo.done }">
      <label class="row">
        <input type="checkbox" :checked="todo.done" @change="toggle" />
        <span class="todo__text">{{ todo.text }}</span>
      </label>
      <button class="ghost" @click="remove" aria-label="Remove">✕</button>
    </li>
  `,
}
</script>

<style>
:root {
  --bg: #0f0f11;
  --panel: #17181b;
  --text: #e6e6e6;
  --muted: #9aa0aa;
  --accent: #16a34a;
  --accent-2: #f59e0b;
  --border: #23252a;
  --danger: #ef4444;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial,
    Apple Color Emoji, Segoe UI Emoji, Noto Color Emoji;
}

.app {
  max-width: 880px;
  margin: 0 auto;
  padding: 24px;
}

.app__header {
  margin-bottom: 12px;
}
.app__header h1 {
  margin: 0 0 6px;
  font-size: 28px;
}
.app__footer {
  margin-top: 24px;
  font-size: 13px;
}

.card {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 16px;
  margin: 16px 0;
}

h2 {
  margin: 0 0 10px;
  font-size: 18px;
}

.row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.stack {
  display: grid;
  gap: 6px;
}

input[type="text"] {
  background: #101114;
  border: 1px solid var(--border);
  color: var(--text);
  padding: 8px 12px;
  border-radius: 8px;
  outline: none;
}
input[type="text"]:focus {
  border-color: #2b2f36;
}

button {
  background: var(--accent);
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
}
button:hover {
  filter: brightness(1.05);
}
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
button.ghost {
  background: transparent;
  color: var(--muted);
  border: 1px solid var(--border);
}
button.ghost:hover {
  border-color: #2b2f36;
}

.success {
  color: var(--accent);
}
.muted {
  color: var(--muted);
  font-size: 14px;
}

.greet {
  display: grid;
  gap: 8px;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 12px 0;
  display: grid;
  gap: 8px;
}
.todo {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 8px;
  background: #121318;
  border: 1px solid var(--border);
  padding: 8px 12px;
  border-radius: 8px;
}
.todo__text {
  line-height: 1.4;
}
.todo.done .todo__text {
  text-decoration: line-through;
  color: var(--muted);
}

.log {
  background: #0d0e11;
  border: 1px solid var(--border);
  border-radius: 8px;
  color: var(--muted);
  padding: 10px;
  overflow: auto;
  max-height: 180px;
  white-space: pre-wrap;
}

/* Responsive */
@media (max-width: 520px) {
  .row {
    flex-wrap: wrap;
  }
}
</style>