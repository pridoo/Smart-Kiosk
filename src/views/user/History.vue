<script setup>
import { ref, computed } from 'vue'

// Sample Data (Dito manggagaling ang records mo)
const transactions = ref([
  { id: 1, type: 'purchase', title: 'Burger & Fries', amount: 75, date: 'Dec 26', time: '12:45 PM', location: 'Canteen', icon: '🍔', color: 'text-rose-500' },
  { id: 2, type: 'cash-in', title: 'Cash In', amount: 500, date: 'Dec 25', time: '09:30 AM', location: 'Counter 1', icon: '🏦', color: 'text-emerald-500' },
  { id: 3, type: 'withdrawal', title: 'Withdrawal', amount: 200, date: 'Dec 24', time: '03:00 PM', location: 'Main Gate', icon: '💸', color: 'text-slate-400' },
  { id: 4, type: 'purchase', title: 'Coke Float', amount: 25, date: 'Dec 24', time: '10:00 AM', location: 'Canteen', icon: '🥤', color: 'text-rose-500' },
])

const activeTab = ref('all')

// Logic para sa Filtering
const filteredTransactions = computed(() => {
  if (activeTab.value === 'all') return transactions.value
  return transactions.value.filter(t => t.type === activeTab.value)
})
</script>

<template>
  <div class="min-h-screen bg-[#080a0f] text-white p-4 md:p-8">
    <div class="max-w-md mx-auto mb-8 flex items-center gap-4">
      <button @click="$router.back()" class="p-2 hover:bg-white/5 rounded-full transition-all">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
        </svg>
      </button>
      <h1 class="text-2xl font-black tracking-tight uppercase">Transactions</h1>
    </div>

    <div class="max-w-md mx-auto flex gap-2 mb-8 overflow-x-auto pb-2 no-scrollbar">
      <button 
        @click="activeTab = 'all'"
        :class="activeTab === 'all' ? 'bg-emerald-500 text-slate-900' : 'bg-white/5 text-slate-400 border-white/5'"
        class="px-5 py-2 rounded-full font-bold text-xs whitespace-nowrap uppercase tracking-widest border transition-all"
      >
        All
      </button>
      <button 
        @click="activeTab = 'cash-in'"
        :class="activeTab === 'cash-in' ? 'bg-emerald-500 text-slate-900' : 'bg-white/5 text-slate-400 border-white/5'"
        class="px-5 py-2 rounded-full font-bold text-xs whitespace-nowrap uppercase tracking-widest border transition-all"
      >
        Cash In
      </button>
      <button 
        @click="activeTab = 'purchase'"
        :class="activeTab === 'purchase' ? 'bg-emerald-500 text-slate-900' : 'bg-white/5 text-slate-400 border-white/5'"
        class="px-5 py-2 rounded-full font-bold text-xs whitespace-nowrap uppercase tracking-widest border transition-all"
      >
        Purchases
      </button>
    </div>

    <div class="max-w-md mx-auto space-y-4">
      <p class="text-[10px] font-black text-slate-600 uppercase tracking-[0.3em] ml-2">December 2025</p>

      <div v-if="filteredTransactions.length === 0" class="text-center py-20 opacity-30">
        <p class="text-sm italic font-bold">No records found for this category.</p>
      </div>

      <div 
        v-for="item in filteredTransactions" 
        :key="item.id"
        class="bg-white/[0.02] border border-white/5 p-5 rounded-[2rem] flex items-center justify-between group hover:bg-white/[0.04] transition-all animate-in fade-in slide-in-from-bottom-2 duration-300"
      >
        <div class="flex items-center gap-4">
          <div :class="item.type === 'cash-in' ? 'bg-emerald-500/10' : item.type === 'purchase' ? 'bg-rose-500/10' : 'bg-blue-500/10'" 
               class="w-12 h-12 rounded-2xl flex items-center justify-center text-xl">
            {{ item.icon }}
          </div>
          <div>
            <p class="font-bold text-sm">{{ item.title }}</p>
            <p class="text-[10px] text-slate-500 font-medium">{{ item.date }} • {{ item.time }} • {{ item.location }}</p>
          </div>
        </div>
        <span :class="item.color" class="font-black">
          {{ item.type === 'cash-in' ? '+' : '-' }}₱{{ item.amount.toFixed(2) }}
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
</style>