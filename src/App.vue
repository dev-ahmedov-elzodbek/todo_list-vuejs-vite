<template>
  <div class="bg-s900 text-zinc-100 font-sans min-h-screen flex justify-center items-start py-12 px-4">

    <div class="w-full max-w-2xl">

      <!-- HEADER -->
      <header class="text-center mb-10">
        <span class="inline-block bg-brand text-black text-xs font-bold tracking-widest uppercase px-4 py-1.5 rounded-full mb-5">
          Kuningizni biz  bilan tartiblang
        </span>
        <h1 class="font-display font-black gradient-text text-5xl sm:text-6xl tracking-tight leading-none mb-3">
          Vazifalarim
        </h1>
        <p v-if="todos.length" class="text-zinc-500 text-sm font-light">
          Bugun — {{ todayStr }}
        </p>
        <p v-else class="text-zinc-500 text-sm font-light">
          Birinchi vazifangizni qo'shing 🚀
        </p>
      </header>

      <!-- STATISTIKA -->
      <div class="grid grid-cols-3 gap-3 mb-7">
        <div class="bg-s800 border border-s600 rounded-2xl p-4 text-center hover:-translate-y-0.5 transition-transform">
          <div class="font-display font-bold text-3xl text-brand">{{ todos.length }}</div>
          <div class="text-zinc-500 text-xs uppercase tracking-wider mt-1">Jami</div>
        </div>
        <div class="bg-s800 border border-s600 rounded-2xl p-4 text-center hover:-translate-y-0.5 transition-transform">
          <div class="font-display font-bold text-3xl text-teal-400">{{ completedCount }}</div>
          <div class="text-zinc-500 text-xs uppercase tracking-wider mt-1">Bajarildi</div>
        </div>
        <div class="bg-s800 border border-s600 rounded-2xl p-4 text-center hover:-translate-y-0.5 transition-transform">
          <div class="font-display font-bold text-3xl text-violet-400">{{ activeCount }}</div>
          <div class="text-zinc-500 text-xs uppercase tracking-wider mt-1">Qoldi</div>
        </div>
      </div>

      <!-- QO'SHISH FORMASI -->
      <div class="bg-s800 border border-s600 rounded-2xl p-5 mb-5">
        <div class="flex gap-3 mb-3">
          <input
            type="text"
            v-model="newText"
            @keyup.enter="addTodo"
            placeholder="Yangi vazifa yozing..."
            maxlength="200"
            class="flex-1 bg-s700 border border-s500 rounded-xl text-zinc-100 text-sm
                   px-4 py-3 outline-none focus:border-brand focus:ring-2
                   focus:ring-amber-500/20 transition-all"
          />
          <button
            @click="addTodo"
            class="bg-brand hover:bg-brand-light active:scale-95 text-black font-semibold
                   text-sm px-5 py-3 rounded-xl flex items-center gap-2 whitespace-nowrap
                   hover:-translate-y-0.5 hover:shadow-[0_6px_20px_rgba(245,158,11,0.35)]
                   transition-all"
          >
            <span class="text-base">＋</span> Qo'shish
          </button>
        </div>
        <div class="flex gap-3">
          <select v-model="newPriority"
            class="flex-1 bg-s700 border border-s500 rounded-xl text-zinc-300 text-sm
                   px-4 py-3 outline-none focus:border-brand cursor-pointer transition-colors">
            <option value="high">🔴 Yuqori</option>
            <option value="medium">🟡 O'rta</option>
            <option value="low">🟢 Past</option>
          </select>
          <select v-model="newCategory"
            class="flex-1 bg-s700 border border-s500 rounded-xl text-zinc-300 text-sm
                   px-4 py-3 outline-none focus:border-brand cursor-pointer transition-colors">
            <option value="">📁 Kategoriya</option>
            <option value="Ish">💼 Ish</option>
            <option value="Shaxsiy">👤 Shaxsiy</option>
            <option value="O'qish">📚 O'qish</option>
            <option value="Sport">🏃 Sport</option>
            <option value="Uy">🏠 Uy</option>
          </select>
        </div>
      </div>

      <!-- FILTER + QIDIRUV -->
      <div class="flex gap-3 mb-5 flex-wrap">
        <input type="text" v-model="searchQuery" placeholder="🔍 Qidiring..."
          class="flex-1 min-w-36 bg-s800 border border-s600 rounded-xl text-zinc-100
                 text-sm px-4 py-2.5 outline-none focus:border-brand
                 focus:ring-2 focus:ring-amber-500/20 transition-all"/>
        <div class="flex gap-2">
          <button
            v-for="f in filters" :key="f.key"
            @click="filter = f.key"
            :class="filter === f.key
              ? 'bg-brand text-black font-semibold border-brand'
              : 'bg-s800 text-zinc-400 border-s600 hover:border-brand hover:text-brand'"
            class="border text-sm px-4 py-2.5 rounded-xl transition-all">
            {{ f.label }}
          </button>
        </div>
      </div>

      <!-- VAZIFALAR RO'YXATI -->
      <TransitionGroup name="list" tag="div" class="flex flex-col gap-3">
        <div
          v-for="todo in filteredTodos" :key="todo.id"
          :class="['priority-bar', 'p-'+todo.priority, todo.done ? 'opacity-50' : '']"
          class="bg-s800 border border-s600 rounded-2xl px-5 py-4 flex items-start
                 gap-4 group overflow-hidden hover:border-s500 hover:translate-x-0.5
                 hover:shadow-[0_8px_40px_rgba(0,0,0,0.6)] transition-all"
        >
          <!-- Checkbox -->
          <button @click="toggleDone(todo.id)"
            :class="todo.done ? 'bg-teal-400 border-teal-400 text-black' : 'border-s500 hover:border-teal-400'"
            class="w-5 h-5 flex-shrink-0 border-2 rounded-md mt-0.5 flex items-center
                   justify-center text-xs font-bold transition-all cursor-pointer">
            <span v-if="todo.done">✓</span>
          </button>

          <!-- Kontent -->
          <div class="flex-1 min-w-0">
            <input v-if="todo.editing" type="text" v-model="todo.editText"
              @keyup.enter="saveEdit(todo)" @keyup.escape="cancelEdit(todo)"
              class="w-full bg-s700 border border-brand rounded-lg text-zinc-100 text-sm
                     px-3 py-2 outline-none ring-2 ring-amber-500/20"/>
            <p v-else
              :class="todo.done ? 'line-through text-zinc-500' : 'text-zinc-100'"
              class="text-sm leading-relaxed break-words">
              {{ todo.text }}
            </p>
            <div class="flex items-center gap-2 mt-2 flex-wrap">
              <span :class="{
                'bg-red-500/10 text-red-400':   todo.priority === 'high',
                'bg-amber-500/10 text-amber-400': todo.priority === 'medium',
                'bg-teal-500/10 text-teal-400':  todo.priority === 'low',
              }" class="text-xs font-semibold px-2 py-0.5 rounded-full">
                {{ priorityLabel(todo.priority) }}
              </span>
              <span v-if="todo.category"
                class="bg-violet-500/10 text-violet-400 text-xs font-semibold px-2 py-0.5 rounded-full">
                {{ todo.category }}
              </span>
              <span class="text-zinc-600 text-xs ml-auto">{{ todo.date }}</span>
            </div>
          </div>

          <!-- Tugmalar -->
          <div class="flex gap-1.5 flex-shrink-0 opacity-0 group-hover:opacity-100 transition-opacity">
            <button v-if="!todo.editing" @click="startEdit(todo)"
              class="w-8 h-8 bg-s700 border border-s500 rounded-lg flex items-center
                     justify-center text-sm hover:border-amber-400 hover:bg-amber-400/10 transition-all">✏️</button>
            <button v-else @click="saveEdit(todo)"
              class="w-8 h-8 bg-s700 border border-s500 rounded-lg flex items-center
                     justify-center text-sm hover:border-teal-400 hover:bg-teal-400/10 transition-all">💾</button>
            <button @click="deleteTodo(todo.id)"
              class="w-8 h-8 bg-s700 border border-s500 rounded-lg flex items-center
                     justify-center text-sm hover:border-red-400 hover:bg-red-400/10 transition-all">🗑️</button>
          </div>
        </div>
      </TransitionGroup>

      <!-- BO'SH HOLAT -->
      <div v-if="filteredTodos.length === 0" class="text-center py-20 text-zinc-600">
        <div class="text-5xl mb-4">{{ emptyIcon }}</div>
        <p class="text-base">{{ emptyText }}</p>
        <small v-if="!searchQuery && filter==='all'" class="text-sm mt-2 block">
          Yuqoridagi formadan foydalaning
        </small>
      </div>

      <!-- PASTKI PANEL -->
      <div v-if="todos.length" class="mt-6 flex justify-between items-center flex-wrap gap-3">
        <span class="text-zinc-500 text-sm">{{ activeCount }} ta vazifa qoldi</span>
        <div class="flex gap-2">
          <button v-if="completedCount" @click="clearCompleted"
            class="border border-s600 text-zinc-400 text-xs font-medium px-4 py-2
                   rounded-xl hover:border-zinc-400 hover:text-zinc-200 transition-all">
            Bajarilganlarni tozala ({{ completedCount }})
          </button>
          <button @click="clearAll"
            class="bg-red-500/10 border border-red-500/30 text-red-400 text-xs font-medium
                   px-4 py-2 rounded-xl hover:bg-red-500/20 hover:border-red-400 transition-all">
            🗑️ Hammasini o'chir
          </button>
        </div>
      </div>

    </div>

    <!-- TOAST -->
    <Transition name="toast">
      <div v-if="toastVisible"
        class="fixed bottom-8 left-1/2 -translate-x-1/2 bg-s800 border border-s500
               text-zinc-100 text-sm font-medium px-6 py-3.5 rounded-2xl
               shadow-[0_8px_40px_rgba(0,0,0,0.6)] z-50 whitespace-nowrap animate-pop-in">
        {{ toastMsg }}
      </div>
    </Transition>

    <!-- TIMER COMPONENT (floating button + modal) -->
    <TimerModal />

  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import TimerModal from './components/TimerModal.vue'

// =================== STATE ===================
const todos       = ref([])
const newText     = ref('')
const newPriority = ref('medium')
const newCategory = ref('')
const filter      = ref('all')
const searchQuery = ref('')
const toastVisible = ref(false)
const toastMsg    = ref('')
let toastTimer    = null

const todayStr = new Date().toLocaleDateString('uz-UZ', {
  day: '2-digit', month: 'short', year: 'numeric'
})

const filters = [
  { key: 'all',    label: 'Barchasi' },
  { key: 'active', label: 'Faol' },
  { key: 'done',   label: 'Bajarildi' },
]

// =================== COMPUTED ===================
const completedCount = computed(() => todos.value.filter(t => t.done).length)
const activeCount    = computed(() => todos.value.filter(t => !t.done).length)

const filteredTodos = computed(() => {
  let list = todos.value
  if (filter.value === 'active') list = list.filter(t => !t.done)
  if (filter.value === 'done')   list = list.filter(t =>  t.done)
  const q = searchQuery.value.trim().toLowerCase()
  if (q) list = list.filter(t =>
    t.text.toLowerCase().includes(q) ||
    (t.category && t.category.toLowerCase().includes(q))
  )
  return list
})

const emptyIcon = computed(() => {
  if (searchQuery.value) return '🔍'
  if (filter.value === 'done') return '⏳'
  return '✨'
})

const emptyText = computed(() => {
  if (searchQuery.value) return `"${searchQuery.value}" bo'yicha hech narsa topilmadi`
  if (filter.value === 'done') return "Hali bajarilgan vazifa yo'q"
  return "Vazifa qo'shing, boshlang!"
})

// =================== WATCH ===================
watch(todos, v => {
  localStorage.setItem('vt_tw2', JSON.stringify(v))
}, { deep: true })

// =================== LIFECYCLE ===================
onMounted(() => {
  try {
    const s = localStorage.getItem('vt_tw2')
    if (s) todos.value = JSON.parse(s)
  } catch { todos.value = [] }
})

// =================== METHODS ===================
function priorityLabel(p) {
  return p === 'high' ? '🔴 Yuqori' : p === 'medium' ? "🟡 O'rta" : '🟢 Past'
}

function addTodo() {
  const text = newText.value.trim()
  if (!text) { showToast("⚠️ Matn bo'sh bo'lmasin!"); return }
  todos.value.unshift({
    id: Date.now(), text, done: false,
    priority: newPriority.value,
    category: newCategory.value,
    date: todayStr,
    editing: false, editText: text,
  })
  newText.value = ''
  showToast("✅ Vazifa qo'shildi!")
}

function toggleDone(id) {
  const t = todos.value.find(t => t.id === id)
  if (t) { t.done = !t.done; showToast(t.done ? '🎉 Bajarildi!' : '↩️ Qayta ochildi') }
}

function startEdit(todo) {
  todos.value.forEach(t => t.editing = false)
  todo.editText = todo.text
  todo.editing  = true
  // focus via nextTick
  setTimeout(() => {
    const el = document.querySelector('input.ring-2')
    if (el) el.focus()
  }, 50)
}

function saveEdit(todo) {
  const text = todo.editText.trim()
  if (!text) { showToast("⚠️ Matn bo'sh bo'lmasin!"); return }
  todo.text    = text
  todo.editing = false
  showToast('💾 Saqlandi!')
}

function cancelEdit(todo) { todo.editing = false }

function deleteTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
  showToast("🗑️ O'chirildi!")
}

function clearCompleted() {
  const n = completedCount.value
  todos.value = todos.value.filter(t => !t.done)
  showToast(`🧹 ${n} ta tozalandi`)
}

function clearAll() {
  if (!confirm("Barcha vazifalarni o'chirmoqchimisiz?")) return
  todos.value = []
  localStorage.removeItem('vt_tw2')
  showToast("🗑️ Hammasi o'chirildi!")
}

function showToast(msg) {
  toastMsg.value     = msg
  toastVisible.value = true
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toastVisible.value = false }, 2500)
}
</script>

<style>
.toast-enter-active { animation: pop-in 0.35s cubic-bezier(0.34,1.56,0.64,1); }
.toast-leave-active { transition: all 0.2s ease; }
.toast-leave-to     { opacity: 0; transform: translateX(-50%) translateY(10px); }
</style>
