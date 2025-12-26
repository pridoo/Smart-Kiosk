<script setup>
import { ref, computed, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { Html5QrcodeScanner } from 'html5-qrcode'

const router = useRouter()
const isScanning = ref(false)
const selectedDate = ref(new Date().toISOString().substr(0, 10))
const activeFilter = ref('all')
const scannerInstance = ref(null)

const salesHistory = ref([
  { id: 1, user: 'Juan Dela Cruz', amount: 75.00, time: '12:45 PM', date: '2025-12-26', type: 'meal' },
  { id: 2, user: 'Maria Clara', amount: 45.00, time: '12:30 PM', date: '2025-12-26', type: 'drink' },
  { id: 3, user: 'Crisostomo Ibarra', amount: 120.00, time: '11:15 AM', date: '2025-12-25', type: 'meal' },
  { id: 4, user: 'Elias Salvi', amount: 30.00, time: '09:00 AM', date: '2025-12-25', type: 'snack' },
])

const handleLogout = () => router.push('/')

// Camera Scanner Logic
const startScanner = () => {
  isScanning.value = true
  setTimeout(() => {
    scannerInstance.value = new Html5QrcodeScanner("reader", { 
      fps: 10, 
      qrbox: { width: 250, height: 250 },
      aspectRatio: 1.0 
    })
    
    scannerInstance.value.render((decodedText) => {
      alert("Scanned Code: " + decodedText)
      stopScanner()
    }, (error) => {
      // Console error for debugging
    })
  }, 100)
}

const stopScanner = () => {
  if (scannerInstance.value) {
    scannerInstance.value.clear()
  }
  isScanning.value = false
}

onUnmounted(() => stopScanner())

const filteredSales = computed(() => {
  return salesHistory.value.filter(sale => {
    return sale.date === selectedDate.value && (activeFilter.value === 'all' || sale.type === activeFilter.value)
  })
})

const dailyTotal = computed(() => filteredSales.value.reduce((sum, sale) => sum + sale.amount, 0))
</script>

<template>
  <div class="min-h-screen bg-[#080a0f] text-white p-4 md:p-10 font-sans relative overflow-x-hidden">
    
    <div class="max-w-5xl mx-auto">
      <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-8 gap-4">
        <div class="w-full sm:w-auto flex justify-between items-center">
          <div>
            <h1 class="text-3xl sm:text-4xl font-black italic text-white leading-none">
              <span class="text-emerald-500">CANTEEN</span> POS
            </h1>
            <p class="text-[10px] text-slate-500 font-black uppercase tracking-[0.3em] mt-1">Terminal #01</p>
          </div>
          <button @click="handleLogout" class="sm:hidden p-3 bg-white/5 border border-white/10 rounded-2xl">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-rose-500" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" /></svg>
          </button>
        </div>

        <div class="flex items-center gap-3 w-full sm:w-auto">
          <div class="flex-grow flex items-center bg-white/5 p-2 rounded-2xl border border-white/10">
            <span class="text-[10px] font-black uppercase px-2 text-slate-500">Date</span>
            <input type="date" v-model="selectedDate" class="bg-transparent text-emerald-400 font-bold text-sm outline-none w-full" />
          </div>
          <button @click="handleLogout" class="hidden sm:flex items-center gap-2 px-6 py-4 bg-white/5 border border-white/10 rounded-2xl font-black text-[10px] uppercase tracking-widest hover:text-rose-500 transition-all">
            Logout
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 mb-8">
        <div class="bg-white/5 border border-white/10 p-6 rounded-[2rem]">
          <p class="text-[10px] font-black text-slate-500 uppercase tracking-widest mb-1">Total Sales</p>
          <h2 class="text-3xl font-black text-emerald-400 leading-none">₱ {{ dailyTotal.toLocaleString() }}</h2>
        </div>
        <div class="bg-white/5 border border-white/10 p-6 rounded-[2rem]">
          <p class="text-[10px] font-black text-slate-500 uppercase tracking-widest mb-1">Transaction Count</p>
          <h2 class="text-3xl font-black text-white leading-none">{{ filteredSales.length }}</h2>
        </div>
        <button @click="startScanner" class="sm:col-span-2 lg:col-span-1 bg-emerald-500 hover:bg-emerald-400 text-slate-900 rounded-[2rem] p-6 flex flex-col items-center justify-center transition-all active:scale-95 shadow-lg shadow-emerald-500/20">
          <span class="text-[10px] font-black uppercase tracking-widest opacity-70">Process Payment</span>
          <span class="text-xl font-black uppercase">Start Scanner</span>
        </button>
      </div>

      <div class="bg-white/5 border border-white/10 rounded-[2.5rem] p-6 sm:p-8">
        <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center mb-6 gap-4">
          <h3 class="text-sm font-black uppercase tracking-widest">Recent Activity</h3>
          <div class="flex bg-black/20 p-1 rounded-xl w-full lg:w-auto overflow-x-auto no-scrollbar">
            <button v-for="tab in ['all', 'meal', 'drink', 'snack']" :key="tab" @click="activeFilter = tab" :class="activeFilter === tab ? 'bg-emerald-500 text-slate-900' : 'text-slate-400'" class="px-4 py-2 rounded-lg text-[10px] font-black uppercase flex-grow text-center transition-all">{{ tab }}</button>
          </div>
        </div>

        <div class="space-y-3">
          <div v-if="filteredSales.length === 0" class="text-center py-20 opacity-20 italic">No transactions found</div>
          <div v-for="sale in filteredSales" :key="sale.id" class="flex items-center justify-between p-4 bg-white/5 rounded-2xl border border-white/5 group transition-all">
            <div class="flex items-center gap-4">
              <div class="w-10 h-10 bg-slate-900 rounded-xl flex items-center justify-center text-xl">{{ sale.type === 'meal' ? '🍱' : sale.type === 'drink' ? '🧃' : '🍪' }}</div>
              <div>
                <p class="font-bold text-sm leading-tight">{{ sale.user }}</p>
                <p class="text-[10px] text-slate-500">{{ sale.time }} • {{ sale.type }}</p>
              </div>
            </div>
            <p class="font-black text-emerald-400">₱{{ sale.amount.toFixed(2) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div v-if="isScanning" class="fixed inset-0 z-50 bg-[#080a0f] flex flex-col items-center justify-center p-6">
      <div class="w-full max-w-sm">
        <div class="text-center mb-6">
          <h2 class="text-2xl font-black italic">SCANNER ACTIVE</h2>
          <p class="text-emerald-500 text-[10px] font-bold uppercase tracking-widest mt-1">Point camera at student QR</p>
        </div>
        
        <div id="reader" class="rounded-[2.5rem] overflow-hidden border-2 border-emerald-500/20 bg-black shadow-2xl shadow-emerald-500/10"></div>
        
        <button @click="stopScanner" class="w-full mt-8 py-4 bg-rose-500/10 text-rose-500 border border-rose-500/20 rounded-2xl font-black text-xs uppercase tracking-widest transition-all active:scale-95">
          Cancel Operation
        </button>
      </div>
    </div>
  </div>
</template>

<style>
/* Styling for Html5QrcodeScanner internal elements */
#reader__dashboard_section_csr button {
  background: #10b981 !important;
  color: #080a0f !important;
  border-radius: 12px !important;
  padding: 8px 16px !important;
  font-weight: 900 !important;
  text-transform: uppercase !important;
  font-size: 10px !important;
}
#reader video { border-radius: 2rem !important; }
.no-scrollbar::-webkit-scrollbar { display: none; }
</style>