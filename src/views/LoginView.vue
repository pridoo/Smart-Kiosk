<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const showRoleSelector = ref(false)

const roles = [
  { name: 'Admin', path: '/admin', icon: '🔐', desc: 'System Management' },
  { name: 'Canteen', path: '/canteen', icon: '🍱', desc: 'POS Terminal' },
  { name: 'Counter', path: '/counter', icon: '🏦', desc: 'Cashier Hub' },
  { name: 'Student', path: '/user', icon: '👤', desc: 'Personal Wallet' }
]

const selectRole = (path) => {
  showRoleSelector.value = false
  router.push(path)
}
</script>

<template>
  <div class="min-h-screen bg-[#080a0f] flex items-center justify-center p-6 text-white overflow-hidden relative font-sans">
    
    <div class="absolute -top-24 -left-24 w-96 h-96 bg-emerald-500/10 rounded-full blur-[120px]"></div>
    <div class="absolute -bottom-24 -right-24 w-96 h-96 bg-blue-500/10 rounded-full blur-[120px]"></div>

    <div class="glass-card w-full max-w-md rounded-[3rem] p-10 shadow-2xl relative z-10 border border-white/5 bg-white/[0.02] backdrop-blur-xl text-center">
      <div class="mb-12">
        <div class="w-24 h-24 bg-gradient-to-tr from-emerald-500/20 to-teal-500/10 rounded-[2.5rem] mx-auto mb-8 flex items-center justify-center border border-emerald-500/30 shadow-2xl shadow-emerald-500/10">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 text-emerald-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01" />
          </svg>
        </div>
        <h1 class="text-5xl font-black tracking-tighter mb-3 italic">SMART<span class="text-emerald-500">KIOSK</span></h1>
        <p class="text-slate-500 text-[10px] font-black uppercase tracking-[0.4em] leading-none">The Future of Campus Payments</p>
      </div>

      <div class="space-y-4">
        <button @click="router.push('/user')" class="group w-full h-20 bg-emerald-500 hover:bg-emerald-400 text-slate-900 font-black rounded-3xl shadow-[0_20px_40px_rgba(16,185,129,0.2)] uppercase tracking-widest transition-all active:scale-95 flex items-center justify-center gap-3">
          <span class="text-xl">SCAN QR CODE</span>
        </button>
        
        <div class="relative py-6 flex items-center">
            <div class="flex-grow border-t border-white/5"></div>
            <span class="flex-shrink mx-4 text-slate-700 text-[10px] font-black uppercase tracking-widest italic">Authorized Access Only</span>
            <div class="flex-grow border-t border-white/5"></div>
        </div>

        <button @click="showRoleSelector = true" class="w-full h-16 bg-white/5 hover:bg-white/10 text-white font-black rounded-3xl border border-white/10 transition-all uppercase text-xs tracking-[0.2em] shadow-xl">
          Enter Terminal Mode
        </button>
      </div>

      <p class="mt-12 text-[10px] text-slate-600 font-bold uppercase tracking-widest">© 2025 Next-Gen Kiosk Systems</p>
    </div>

    <Transition name="fade">
      <div v-if="showRoleSelector" class="fixed inset-0 z-[100] flex items-center justify-center p-6">
        <div class="absolute inset-0 bg-[#080a0f]/95 backdrop-blur-md" @click="showRoleSelector = false"></div>
        
        <div class="relative w-full max-w-lg animate-in zoom-in duration-300">
          <div class="text-center mb-10">
            <h2 class="text-3xl font-black italic tracking-tight uppercase">Select Terminal Role</h2>
            <p class="text-emerald-500 text-[10px] font-black uppercase tracking-[0.3em] mt-2">Choose your access point</p>
          </div>

          <div class="grid grid-cols-2 gap-4">
            <button 
              v-for="role in roles" 
              :key="role.name"
              @click="selectRole(role.path)"
              class="group bg-white/[0.03] border border-white/10 p-8 rounded-[2.5rem] hover:border-emerald-500/50 hover:bg-emerald-500/5 transition-all text-left relative overflow-hidden active:scale-95"
            >
              <div class="text-4xl mb-4 group-hover:scale-110 transition-transform">{{ role.icon }}</div>
              <h3 class="font-black uppercase tracking-widest text-sm mb-1">{{ role.name }}</h3>
              <p class="text-[9px] text-slate-500 font-bold uppercase tracking-widest group-hover:text-emerald-500/70">{{ role.desc }}</p>
              
              <div class="absolute -right-4 -bottom-4 w-16 h-16 bg-white/5 rounded-full blur-xl group-hover:bg-emerald-500/10 transition-colors"></div>
            </button>
          </div>

          <button @click="showRoleSelector = false" class="mt-10 w-full py-4 text-slate-500 font-black text-[10px] uppercase tracking-[0.3em] hover:text-white transition-colors">
            Go Back
          </button>
        </div>
      </div>
    </Transition>

  </div>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

.no-scrollbar::-webkit-scrollbar { display: none; }
</style>