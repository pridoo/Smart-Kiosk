<script setup>
import { ref, computed, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { Html5QrcodeScanner } from 'html5-qrcode'

const router = useRouter()
const isScanning = ref(false)
const showAllHistory = ref(false)
const scannerInstance = ref(null)

// State para sa Filters
const activeTab = ref('cash-in')
const selectedDate = ref(new Date().toISOString().substr(0, 10))
const amount = ref('')
const scannedUser = ref(null)

// Transaction Data
const transactions = ref([
  { id: 1, type: 'cash-in', user: 'Juan Dela Cruz', amount: 500, date: '2025-12-26', time: '02:30 PM' },
  { id: 2, type: 'cash-out', user: 'Maria Clara', amount: 200, date: '2025-12-26', time: '01:15 PM' },
  { id: 3, type: 'cash-in', user: 'Crisostomo Ibarra', amount: 1000, date: '2025-12-25', time: '11:00 AM' },
])

const handleLogout = () => router.push('/')

// Recent Activity (Top 3 newest)
const recentActivity = computed(() => {
  return [...transactions.value].sort((a, b) => b.id - a.id).slice(0, 3)
})

// Full History with Date Filter
const filteredFullHistory = computed(() => {
  return transactions.value
    .filter(t => t.date === selectedDate.value)
    .sort((a, b) => b.id - a.id)
})

// Scanner Controls
const startScanner = () => {
  isScanning.value = true
  setTimeout(() => {
    scannerInstance.value = new Html5QrcodeScanner("counter-reader", { 
      fps: 10, qrbox: { width: 250, height: 250 } 
    })
    scannerInstance.value.render((decodedText) => {
      scannedUser.value = decodedText
      stopScanner()
    })
  }, 100)
}

const stopScanner = () => {
  if (scannerInstance.value) scannerInstance.value.clear()
  isScanning.value = false
}

const processTransaction = () => {
  if(!scannedUser.value || !amount.value) return alert("Complete the scan and amount!")
  transactions.value.unshift({
    id: Date.now(),
    type: activeTab.value,
    user: scannedUser.value,
    amount: parseFloat(amount.value),
    date: new Date().toISOString().substr(0, 10),
    time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
  })
  alert(`Success! ${activeTab.value} processed.`)
  amount.value = ''; scannedUser.value = null;
}

onUnmounted(() => stopScanner())
</script>

<template>
  <div class="min-h-screen bg-[#080a0f] text-white p-4 md:p-10 font-sans overflow-x-hidden relative">
    
    <div class="max-w-xl mx-auto">
      <div class="flex justify-between items-center mb-10">
        <div>
          <h1 class="text-3xl sm:text-4xl font-black italic text-white leading-none">
            <span class="text-emerald-500">COUNTER</span> HUB
          </h1>
          <p class="text-[10px] text-slate-500 font-black uppercase tracking-[0.3em] mt-1">Terminal #01</p>
        </div>
        <button @click="handleLogout" class="p-3 bg-white/5 border border-white/10 rounded-2xl hover:bg-rose-500/10 transition-all group">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-slate-500 group-hover:text-rose-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
          </svg>
        </button>
      </div>

      <div class="bg-white/[0.02] border border-white/10 rounded-[2.5rem] p-6 md:p-10 backdrop-blur-3xl mb-10 shadow-2xl shadow-black">
        <div class="flex bg-black/40 p-1.5 rounded-2xl gap-1 mb-10 border border-white/5">
          <button v-for="tab in ['cash-in', 'cash-out']" :key="tab" 
            @click="activeTab = tab"
            :class="activeTab === tab ? 'bg-emerald-500 text-slate-900' : 'text-slate-500 hover:text-white'"
            class="flex-grow py-4 rounded-xl text-[10px] font-black uppercase tracking-widest transition-all">
            {{ tab.replace('-', ' ') }}
          </button>
        </div>

        <div class="space-y-6 text-center lg:text-left">
          <div @click="startScanner" class="h-24 bg-white/5 border-2 border-dashed border-white/10 rounded-3xl flex items-center justify-center cursor-pointer hover:border-emerald-500 hover:bg-emerald-500/5 transition-all group">
            <div v-if="!scannedUser" class="flex flex-col items-center">
                <span class="text-emerald-500 font-black text-xs uppercase tracking-widest group-hover:scale-110 transition-transform">Tap to Scan QR</span>
                <p class="text-[10px] text-slate-600 font-bold mt-1 uppercase italic">User validation required</p>
            </div>
            <span v-else class="text-emerald-400 font-black text-sm flex items-center gap-2 tracking-tight">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" /></svg>
                ID: {{ scannedUser }} (Verified)
            </span>
          </div>

          <div class="space-y-2">
            <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest ml-1 italic">Enter Cash Amount</label>
            <input type="number" v-model="amount" placeholder="₱ 0.00" class="w-full bg-white/5 border border-white/10 h-20 px-8 rounded-3xl text-3xl font-black outline-none focus:border-emerald-500 focus:bg-white/10 transition-all text-center">
          </div>

          <button @click="processTransaction" class="w-full h-20 bg-emerald-500 text-slate-900 font-black rounded-3xl shadow-xl shadow-emerald-500/20 uppercase tracking-[0.2em] hover:bg-emerald-400 active:scale-95 transition-all">
            Confirm {{ activeTab.replace('-', ' ') }}
          </button>
        </div>
      </div>

      <div class="bg-white/[0.02] border border-white/5 rounded-[2.5rem] p-6 md:p-8">
        <div class="flex justify-between items-end mb-8 px-2">
          <div>
            <h3 class="text-sm font-black uppercase tracking-widest text-white italic">Recent Activity</h3>
            <p class="text-[10px] text-slate-500 font-bold mt-1 uppercase">Today's logs</p>
          </div>
          <button @click="showAllHistory = true" class="text-[10px] font-black text-emerald-500 uppercase tracking-widest hover:underline decoration-2 underline-offset-4">See All Records</button>
        </div>

        <div class="space-y-3">
          <div v-for="log in recentActivity" :key="log.id" class="flex items-center justify-between p-5 bg-white/[0.03] border border-white/5 rounded-3xl hover:bg-white/5 transition-all">
            <div class="flex items-center gap-5">
              <div :class="log.type === 'cash-in' ? 'bg-emerald-500/10 text-emerald-500' : 'bg-rose-500/10 text-rose-500'" class="w-12 h-12 rounded-2xl flex items-center justify-center text-[10px] font-black uppercase shadow-inner">
                {{ log.type === 'cash-in' ? 'IN' : 'OUT' }}
              </div>
              <div>
                <p class="font-black text-sm tracking-tight">{{ log.user }}</p>
                <p class="text-[10px] text-slate-600 font-bold uppercase tracking-widest">{{ log.time }} • {{ log.type }}</p>
              </div>
            </div>
            <p class="font-black text-base" :class="log.type === 'cash-in' ? 'text-emerald-400' : 'text-white'">₱{{ log.amount.toFixed(2) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div v-if="isScanning" class="fixed inset-0 z-[60] bg-[#080a0f] flex flex-col items-center justify-center p-6 animate-in fade-in duration-300">
      <div class="w-full max-w-sm text-center">
        <h2 class="text-2xl font-black italic mb-2">SCANNER ACTIVE</h2>
        <p class="text-[10px] text-emerald-500 font-bold uppercase tracking-[0.3em] mb-12">Point camera at User QR</p>
        
        <div id="counter-reader" class="w-full aspect-square rounded-[3.5rem] overflow-hidden border-4 border-emerald-500/20 shadow-2xl shadow-emerald-500/10"></div>
        
        <button @click="stopScanner" class="w-full mt-10 py-5 bg-white/5 border border-white/10 rounded-2xl font-black text-xs uppercase tracking-widest hover:text-rose-500 transition-all active:scale-95">Cancel Operation</button>
      </div>
    </div>

    <div v-if="showAllHistory" class="fixed inset-0 z-[70] bg-[#080a0f] p-4 sm:p-8 flex flex-col animate-in slide-in-from-bottom duration-500">
      <div class="max-w-2xl mx-auto w-full flex flex-col h-full bg-[#11141b] rounded-[3rem] border border-white/5 p-6 sm:p-10 shadow-2xl">
        <div class="flex justify-between items-center mb-10">
          <div class="flex items-center gap-5">
            <button @click="showAllHistory = false" class="p-3 bg-white/5 rounded-2xl border border-white/10 hover:bg-white/10 transition-all">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" /></svg>
            </button>
            <div>
                <h2 class="text-2xl font-black tracking-tighter uppercase italic">Full History</h2>
                <p class="text-[10px] text-slate-500 font-black uppercase tracking-widest mt-1">Transaction Log</p>
            </div>
          </div>
          <input type="date" v-model="selectedDate" class="bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-xs font-black text-emerald-400 outline-none focus:border-emerald-500 transition-all">
        </div>

        <div class="flex-grow overflow-y-auto space-y-4 no-scrollbar pb-6">
          <div v-if="filteredFullHistory.length === 0" class="text-center py-20 opacity-20 italic font-bold">No records for this date</div>
          <div v-for="log in filteredFullHistory" :key="log.id" class="flex items-center justify-between p-6 bg-white/[0.02] border border-white/5 rounded-[2.5rem] hover:bg-white/[0.05] transition-all">
            <div class="flex items-center gap-5">
              <div :class="log.type === 'cash-in' ? 'bg-emerald-500/10 text-emerald-500' : 'bg-rose-500/10 text-rose-500'" class="w-12 h-12 rounded-2xl flex items-center justify-center text-xs font-black uppercase italic">
                {{ log.type === 'cash-in' ? 'IN' : 'OUT' }}
              </div>
              <div>
                <p class="font-black text-lg leading-tight tracking-tight">{{ log.user }}</p>
                <p class="text-[10px] text-slate-500 font-bold uppercase tracking-widest mt-1">{{ log.time }} • {{ log.type }}</p>
              </div>
            </div>
            <p class="font-black text-xl tracking-tighter" :class="log.type === 'cash-in' ? 'text-emerald-400' : 'text-white'">₱{{ log.amount.toFixed(2) }}</p>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar { display: none; }
#counter-reader video { border-radius: 3.5rem !important; }
</style>