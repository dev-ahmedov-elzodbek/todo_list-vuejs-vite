<template>
  <!-- Timer FAB Button -->
  <button
    @click="open = true"
    :class="[
      'fixed bottom-8 right-8 w-14 h-14 rounded-full flex items-center justify-center',
      'text-2xl shadow-lg transition-all z-40',
      timerRunning
        ? 'bg-brand text-black timer-active-pulse'
        : 'bg-s800 border border-s600 text-zinc-300 hover:border-brand hover:text-brand'
    ]"
    title="Taymer"
  >
    <span :class="alarmRinging ? 'alarm-ringing' : ''">⏰</span>
  </button>

  <!-- Modal Overlay -->
  <Transition name="fade">
    <div v-if="open" class="fixed inset-0 bg-black/70 z-50 flex items-center justify-center px-4"
         @click.self="closeModal">

      <div class="bg-s800 border border-s600 rounded-3xl p-6 w-full max-w-sm shadow-2xl">

        <!-- Header -->
        <div class="flex items-center justify-between mb-6">
          <h2 class="font-display font-bold text-2xl gradient-text">⏱️ Taymer</h2>
          <button @click="closeModal"
            class="w-8 h-8 bg-s700 border border-s500 rounded-lg flex items-center justify-center
                   text-zinc-400 hover:text-zinc-100 hover:border-zinc-400 transition-all text-sm">
            ✕
          </button>
        </div>

        <!-- ALARM RINGING BANNER -->
        <Transition name="slide-up">
          <div v-if="alarmRinging"
            class="mb-4 bg-brand/20 border border-brand rounded-2xl p-4 text-center">
            <div class="text-3xl alarm-ringing mb-2">🔔</div>
            <p class="text-brand font-semibold text-sm">Vaqt tugadi! Taymer yakunlandi</p>
            <button @click="stopAlarm"
              class="mt-3 bg-brand text-black font-semibold text-sm px-5 py-2 rounded-xl
                     hover:bg-brand-light transition-all">
              To'xtatish
            </button>
          </div>
        </Transition>

        <!-- TABS -->
        <div class="flex gap-2 mb-5 bg-s700 p-1 rounded-xl">
          <button v-for="tab in tabs" :key="tab.key"
            @click="activeTab = tab.key"
            :class="activeTab === tab.key
              ? 'bg-brand text-black font-semibold'
              : 'text-zinc-400 hover:text-zinc-200'"
            class="flex-1 text-sm py-2 rounded-lg transition-all">
            {{ tab.label }}
          </button>
        </div>

        <!-- ===== COUNTDOWN TAB ===== -->
        <div v-if="activeTab === 'countdown'">
          <!-- Time display -->
          <div class="text-center mb-6">
            <div :class="[
              'font-display font-bold text-6xl tracking-tight transition-colors',
              timerRunning ? 'text-brand' : 'text-zinc-100',
              countdown <= 10 && timerRunning && countdown > 0 ? 'text-red-400' : ''
            ]">
              {{ formattedCountdown }}
            </div>
            <p class="text-zinc-600 text-xs mt-1">
              {{ timerRunning ? 'Ishlayapti...' : 'Tayyor' }}
            </p>
          </div>

          <!-- Input row (only when not running) -->
          <div v-if="!timerRunning && countdown === 0" class="flex gap-2 mb-5">
            <div class="flex-1 text-center">
              <label class="text-zinc-500 text-xs block mb-1">Soat</label>
              <input type="number" v-model.number="inputHours" min="0" max="23"
                class="w-full bg-s700 border border-s500 rounded-xl text-zinc-100 text-center
                       text-lg font-semibold px-3 py-2 outline-none focus:border-brand transition-colors"/>
            </div>
            <div class="flex-1 text-center">
              <label class="text-zinc-500 text-xs block mb-1">Daqiqa</label>
              <input type="number" v-model.number="inputMinutes" min="0" max="59"
                class="w-full bg-s700 border border-s500 rounded-xl text-zinc-100 text-center
                       text-lg font-semibold px-3 py-2 outline-none focus:border-brand transition-colors"/>
            </div>
            <div class="flex-1 text-center">
              <label class="text-zinc-500 text-xs block mb-1">Soniya</label>
              <input type="number" v-model.number="inputSeconds" min="0" max="59"
                class="w-full bg-s700 border border-s500 rounded-xl text-zinc-100 text-center
                       text-lg font-semibold px-3 py-2 outline-none focus:border-brand transition-colors"/>
            </div>
          </div>

          <!-- Quick presets -->
          <div v-if="!timerRunning && countdown === 0" class="flex gap-2 mb-5 flex-wrap">
            <button v-for="preset in presets" :key="preset.seconds"
              @click="applyPreset(preset.seconds)"
              class="bg-s700 border border-s500 text-zinc-400 text-xs px-3 py-1.5 rounded-lg
                     hover:border-brand hover:text-brand transition-all">
              {{ preset.label }}
            </button>
          </div>

          <!-- Controls -->
          <div class="flex gap-3">
            <button v-if="!timerRunning && countdown === 0" @click="startTimer"
              class="flex-1 bg-brand hover:bg-brand-light text-black font-semibold text-sm
                     py-3 rounded-xl hover:-translate-y-0.5 hover:shadow-[0_6px_20px_rgba(245,158,11,0.35)]
                     transition-all active:scale-95">
              ▶ Boshlash
            </button>
            <button v-if="timerRunning" @click="pauseTimer"
              class="flex-1 bg-s700 border border-brand text-brand font-semibold text-sm
                     py-3 rounded-xl hover:bg-brand/10 transition-all">
              ⏸ Pauza
            </button>
            <button v-if="!timerRunning && countdown > 0" @click="resumeTimer"
              class="flex-1 bg-brand hover:bg-brand-light text-black font-semibold text-sm
                     py-3 rounded-xl transition-all active:scale-95">
              ▶ Davom
            </button>
            <button v-if="countdown > 0" @click="resetTimer"
              class="bg-s700 border border-s500 text-zinc-400 text-sm font-semibold
                     px-5 py-3 rounded-xl hover:border-red-400 hover:text-red-400 transition-all">
              ↺
            </button>
          </div>
        </div>

        <!-- ===== STOPWATCH TAB ===== -->
        <div v-if="activeTab === 'stopwatch'">
          <div class="text-center mb-6">
            <div :class="['font-display font-bold text-6xl tracking-tight',
                          swRunning ? 'text-teal-400' : 'text-zinc-100']">
              {{ formattedStopwatch }}
            </div>
            <p class="text-zinc-600 text-xs mt-1">{{ swRunning ? 'Ishlayapti...' : 'Tayyor' }}</p>
          </div>

          <!-- Laps -->
          <div v-if="laps.length" class="mb-4 max-h-32 overflow-y-auto space-y-1">
            <div v-for="(lap, i) in [...laps].reverse()" :key="i"
              class="flex justify-between text-xs text-zinc-400 bg-s700 rounded-lg px-3 py-1.5">
              <span>Tur {{ laps.length - i }}</span>
              <span class="font-mono">{{ lap }}</span>
            </div>
          </div>

          <div class="flex gap-3">
            <button v-if="!swRunning" @click="startStopwatch"
              class="flex-1 bg-teal-500 hover:bg-teal-400 text-black font-semibold text-sm
                     py-3 rounded-xl transition-all active:scale-95">
              ▶ Boshlash
            </button>
            <button v-if="swRunning" @click="pauseStopwatch"
              class="flex-1 bg-s700 border border-teal-400 text-teal-400 font-semibold text-sm
                     py-3 rounded-xl hover:bg-teal-400/10 transition-all">
              ⏸ Pauza
            </button>
            <button v-if="swRunning" @click="lapStopwatch"
              class="bg-s700 border border-s500 text-zinc-300 text-sm font-semibold
                     px-4 py-3 rounded-xl hover:border-teal-400 hover:text-teal-400 transition-all">
              🏁 Tur
            </button>
            <button v-if="swElapsed > 0 && !swRunning" @click="resetStopwatch"
              class="flex-1 bg-s700 border border-s500 text-zinc-400 text-sm font-semibold
                     py-3 rounded-xl hover:border-red-400 hover:text-red-400 transition-all">
              ↺ Reset
            </button>
          </div>
        </div>

        <!-- ===== ALARM TAB ===== -->
        <div v-if="activeTab === 'alarm'">
          <div class="mb-4">
            <label class="text-zinc-400 text-xs mb-2 block">Budilnik vaqtini belgilang</label>
            <input type="time" v-model="alarmTime"
              class="w-full bg-s700 border border-s500 rounded-xl text-zinc-100 text-center
                     text-2xl font-display font-bold px-4 py-3 outline-none focus:border-brand
                     transition-colors cursor-pointer"/>
          </div>

          <div class="mb-4">
            <label class="text-zinc-400 text-xs mb-2 block">Eslatma (ixtiyoriy)</label>
            <input type="text" v-model="alarmLabel" placeholder="Dori ichish, uchrashuv..."
              maxlength="50"
              class="w-full bg-s700 border border-s500 rounded-xl text-zinc-100 text-sm
                     px-4 py-3 outline-none focus:border-brand transition-colors"/>
          </div>

          <button @click="setAlarm"
            :disabled="!alarmTime"
            :class="alarmTime
              ? 'bg-violet-500 hover:bg-violet-400 text-white cursor-pointer hover:-translate-y-0.5 hover:shadow-[0_6px_20px_rgba(139,92,246,0.4)]'
              : 'bg-s700 text-zinc-600 cursor-not-allowed border border-s500'"
            class="w-full font-semibold text-sm py-3 rounded-xl transition-all mb-4">
            🔔 Budilnikni o'rnatish
          </button>

          <!-- Active alarms list -->
          <div v-if="alarms.length" class="space-y-2">
            <p class="text-zinc-500 text-xs mb-2">O'rnatilgan budilniklar</p>
            <div v-for="alarm in alarms" :key="alarm.id"
              :class="['flex items-center justify-between bg-s700 border rounded-xl px-3 py-2.5',
                       alarm.active ? 'border-violet-500/50' : 'border-s500 opacity-50']">
              <div>
                <div class="flex items-center gap-2">
                  <span :class="alarm.active ? 'text-violet-400' : 'text-zinc-500'"
                        class="text-lg font-display font-bold">{{ alarm.time }}</span>
                  <span v-if="alarm.active"
                    class="w-1.5 h-1.5 bg-violet-400 rounded-full animate-pulse"></span>
                </div>
                <p v-if="alarm.label" class="text-zinc-500 text-xs mt-0.5">{{ alarm.label }}</p>
              </div>
              <div class="flex gap-2 items-center">
                <button @click="toggleAlarm(alarm.id)"
                  :class="alarm.active ? 'text-violet-400 border-violet-500/50' : 'text-zinc-500 border-s500'"
                  class="w-7 h-7 border rounded-lg flex items-center justify-center text-xs hover:scale-110 transition-all">
                  {{ alarm.active ? '🔔' : '🔕' }}
                </button>
                <button @click="deleteAlarm(alarm.id)"
                  class="w-7 h-7 bg-s800 border border-s500 rounded-lg flex items-center
                         justify-center text-xs hover:border-red-400 hover:text-red-400 transition-all text-zinc-500">
                  ✕
                </button>
              </div>
            </div>
          </div>

          <p v-else class="text-center text-zinc-600 text-sm py-4">
            Hali budilnik o'rnatilmagan
          </p>
        </div>

      </div>
    </div>
  </Transition>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

// =================== STATE ===================
const open = ref(false)
const activeTab = ref('countdown')
const tabs = [
  { key: 'countdown', label: '⏱ Taymer' },
  { key: 'stopwatch', label: '🏃 Sekunder' },
  { key: 'alarm',     label: '🔔 Budilnik' },
]

// =================== AUDIO ===================
let audioCtx = null

function getAudioCtx() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)()
  return audioCtx
}

function playBeep(freq = 880, duration = 0.3, type = 'sine', volume = 0.6) {
  try {
    const ctx = getAudioCtx()
    const oscillator = ctx.createOscillator()
    const gainNode   = ctx.createGain()
    oscillator.connect(gainNode)
    gainNode.connect(ctx.destination)
    oscillator.type = type
    oscillator.frequency.setValueAtTime(freq, ctx.currentTime)
    gainNode.gain.setValueAtTime(volume, ctx.currentTime)
    gainNode.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration)
    oscillator.start(ctx.currentTime)
    oscillator.stop(ctx.currentTime + duration)
  } catch (e) { /* silent */ }
}

function playAlarmSound() {
  // Multi-tone alarm pattern
  const pattern = [
    { freq: 1047, delay: 0,   dur: 0.2 },
    { freq: 1319, delay: 0.22, dur: 0.2 },
    { freq: 1047, delay: 0.44, dur: 0.2 },
    { freq: 1319, delay: 0.66, dur: 0.2 },
  ]
  pattern.forEach(({ freq, delay, dur }) => {
    setTimeout(() => playBeep(freq, dur, 'square', 0.4), delay * 1000)
  })
}

function playTickSound() {
  playBeep(600, 0.05, 'sine', 0.15)
}

function playStartSound() {
  playBeep(440, 0.1, 'sine', 0.3)
  setTimeout(() => playBeep(880, 0.15, 'sine', 0.3), 120)
}

// =================== COUNTDOWN TIMER ===================
const inputHours   = ref(0)
const inputMinutes = ref(5)
const inputSeconds = ref(0)
const countdown    = ref(0)
const timerRunning = ref(false)
const alarmRinging = ref(false)
let timerInterval  = null
let alarmInterval  = null

const presets = [
  { label: '1 daq', seconds: 60 },
  { label: '5 daq', seconds: 300 },
  { label: '10 daq', seconds: 600 },
  { label: '25 daq', seconds: 1500 },
  { label: '30 daq', seconds: 1800 },
  { label: '1 soat', seconds: 3600 },
]

const formattedCountdown = computed(() => {
  const h = Math.floor(countdown.value / 3600)
  const m = Math.floor((countdown.value % 3600) / 60)
  const s = countdown.value % 60
  if (h > 0) return `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`
  return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`
})

function applyPreset(seconds) {
  inputHours.value   = Math.floor(seconds / 3600)
  inputMinutes.value = Math.floor((seconds % 3600) / 60)
  inputSeconds.value = seconds % 60
}

function startTimer() {
  const total = (inputHours.value * 3600) + (inputMinutes.value * 60) + inputSeconds.value
  if (total <= 0) return
  countdown.value = total
  timerRunning.value = true
  playStartSound()
  timerInterval = setInterval(() => {
    if (countdown.value <= 0) {
      clearInterval(timerInterval)
      timerRunning.value = false
      triggerAlarmRinging()
      return
    }
    countdown.value--
    if (countdown.value <= 5 && countdown.value > 0) playTickSound()
  }, 1000)
}

function pauseTimer() {
  clearInterval(timerInterval)
  timerRunning.value = false
}

function resumeTimer() {
  timerRunning.value = true
  timerInterval = setInterval(() => {
    if (countdown.value <= 0) {
      clearInterval(timerInterval)
      timerRunning.value = false
      triggerAlarmRinging()
      return
    }
    countdown.value--
    if (countdown.value <= 5 && countdown.value > 0) playTickSound()
  }, 1000)
}

function resetTimer() {
  clearInterval(timerInterval)
  timerRunning.value = false
  countdown.value = 0
  stopAlarm()
}

function triggerAlarmRinging() {
  alarmRinging.value = true
  // Loop alarm sound every 1.2s
  playAlarmSound()
  alarmInterval = setInterval(() => {
    playAlarmSound()
  }, 1200)
  // Auto-stop after 30 seconds
  setTimeout(() => stopAlarm(), 30000)
}

function stopAlarm() {
  alarmRinging.value = false
  clearInterval(alarmInterval)
}

// =================== STOPWATCH ===================
const swElapsed = ref(0)
const swRunning = ref(false)
const laps      = ref([])
let swInterval  = null

const formattedStopwatch = computed(() => {
  const ms  = swElapsed.value % 100
  const s   = Math.floor(swElapsed.value / 100) % 60
  const m   = Math.floor(swElapsed.value / 6000) % 60
  const h   = Math.floor(swElapsed.value / 360000)
  if (h > 0) return `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}.${String(ms).padStart(2,'0')}`
  return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}.${String(ms).padStart(2,'0')}`
})

function startStopwatch() {
  swRunning.value = true
  playStartSound()
  swInterval = setInterval(() => { swElapsed.value++ }, 10)
}

function pauseStopwatch() {
  clearInterval(swInterval)
  swRunning.value = false
}

function lapStopwatch() {
  laps.value.push(formattedStopwatch.value)
  playBeep(660, 0.1, 'sine', 0.2)
}

function resetStopwatch() {
  clearInterval(swInterval)
  swRunning.value = false
  swElapsed.value = 0
  laps.value = []
}

// =================== ALARM CLOCK ===================
const alarmTime  = ref('')
const alarmLabel = ref('')
const alarms     = ref(JSON.parse(localStorage.getItem('vt_alarms') || '[]'))
let clockInterval = null

function saveAlarms() {
  localStorage.setItem('vt_alarms', JSON.stringify(alarms.value))
}

function setAlarm() {
  if (!alarmTime.value) return
  alarms.value.push({
    id: Date.now(),
    time: alarmTime.value,
    label: alarmLabel.value.trim(),
    active: true,
  })
  saveAlarms()
  alarmTime.value  = ''
  alarmLabel.value = ''
  playBeep(660, 0.2, 'sine', 0.3)
}

function toggleAlarm(id) {
  const a = alarms.value.find(a => a.id === id)
  if (a) { a.active = !a.active; saveAlarms() }
}

function deleteAlarm(id) {
  alarms.value = alarms.value.filter(a => a.id !== id)
  saveAlarms()
}

// Check alarms every 10 seconds
clockInterval = setInterval(() => {
  const now = new Date()
  const hh  = String(now.getHours()).padStart(2,'0')
  const mm  = String(now.getMinutes()).padStart(2,'0')
  const current = `${hh}:${mm}`
  alarms.value.forEach(alarm => {
    if (alarm.active && alarm.time === current && now.getSeconds() < 10) {
      alarmRinging.value = true
      open.value = true
      activeTab.value = 'alarm'
      playAlarmSound()
      alarmInterval = setInterval(() => playAlarmSound(), 1200)
      setTimeout(() => stopAlarm(), 30000)
    }
  })
}, 10000)

// =================== MISC ===================
function closeModal() {
  open.value = false
}

onUnmounted(() => {
  clearInterval(timerInterval)
  clearInterval(swInterval)
  clearInterval(alarmInterval)
  clearInterval(clockInterval)
})
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active { transition: opacity 0.2s ease; }
.fade-enter-from,
.fade-leave-to { opacity: 0; }

.slide-up-enter-active { animation: slide-up 0.3s ease; }
.slide-up-leave-active { transition: all 0.2s ease; }
.slide-up-leave-to { opacity: 0; transform: translateY(-8px); }
</style>
