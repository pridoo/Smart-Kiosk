<template>
  <div class="min-h-screen bg-[#080a0f] text-white font-sans p-4 md:p-8 overflow-x-hidden relative">
    
    <div class="absolute -top-24 -left-24 w-80 h-80 bg-emerald-500/10 rounded-full blur-[100px]"></div>
    <div class="absolute top-1/2 -right-24 w-80 h-80 bg-blue-500/10 rounded-full blur-[100px]"></div>

    <div class="max-w-md mx-auto relative z-10">
      <div class="flex justify-between items-center mb-8">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-tr from-emerald-500 to-teal-400 p-[1px] shadow-lg shadow-emerald-500/20">
            <div class="w-full h-full rounded-[15px] bg-[#080a0f] flex items-center justify-center font-black text-sm text-emerald-400">
              JD
            </div>
          </div>
          <div>
            <p class="text-[10px] text-slate-500 font-black uppercase tracking-widest leading-none mb-1">Welcome back,</p>
            <h2 class="font-black tracking-tighter text-xl">Alfred Cabato</h2>
          </div>
        </div>
        <button 
          @click="$router.push('/')" 
          class="text-slate-500 hover:text-rose-400 p-2 rounded-xl bg-white/5 border border-white/5 transition-all"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
          </svg>
        </button>
      </div>

      <div class="relative group mb-10">
        <div class="absolute -inset-1 bg-gradient-to-r from-emerald-500 to-cyan-500 rounded-[2.5rem] blur opacity-20 group-hover:opacity-40 transition duration-1000"></div>
        <div class="relative bg-[#11141b] border border-white/10 rounded-[2.5rem] p-8 shadow-2xl overflow-hidden">
          
          <div class="absolute top-0 right-0 p-4 opacity-10">
            <svg width="100" height="100" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="50" cy="50" r="40" stroke="white" stroke-width="2" stroke-dasharray="10 10"/>
            </svg>
          </div>

          <div class="flex justify-between items-start mb-10">
            <div>
              <p class="text-slate-500 text-[10px] font-black uppercase tracking-[0.2em] mb-2">Available Balance</p>
              <div class="flex items-baseline gap-1">
                <span class="text-emerald-500 text-2xl font-light">₱</span>
                <span class="text-6xl font-black tracking-tighter">1,250.00</span>
              </div>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-4">
            <button 
              @click="$router.push('/history')"
              class="bg-white/5 hover:bg-white/10 py-4 rounded-2xl border border-white/5 text-[10px] font-black uppercase tracking-[0.2em] transition-all"
            >
              History
            </button>
            <button 
              @click="$router.push('/pay')"
              class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 py-4 rounded-2xl font-black text-[10px] uppercase tracking-[0.2em] transition-all shadow-xl shadow-emerald-500/20"
            >
              Pay Now
            </button>
          </div>
        </div>
      </div>

      <div class="mt-10 px-2">
        <div class="flex justify-between items-end mb-6">
          <div>
            <h3 class="text-sm font-black uppercase tracking-widest text-white">Recent Activity</h3>
            <p class="text-[10px] text-slate-500 font-bold uppercase tracking-widest mt-1">Latest updates</p>
          </div>
          <span 
            @click="$router.push('/history')"
            class="text-[10px] text-emerald-500 font-black uppercase tracking-widest cursor-pointer hover:underline decoration-2 underline-offset-4"
          >
            View All
          </span>
        </div>

        <div class="space-y-3">
          <div class="bg-white/[0.02] border border-white/5 p-4 rounded-[2rem] flex items-center justify-between hover:bg-white/[0.05] transition-all group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 bg-slate-800 rounded-2xl flex items-center justify-center text-xl group-hover:scale-110 transition-transform">🍔</div>
              <div>
                <p class="font-black text-sm tracking-tight">Canteen Lunch</p>
                <p class="text-[10px] text-slate-500 font-bold uppercase tracking-widest">Today, 12:45 PM</p>
              </div>
            </div>
            <span class="text-rose-500 font-black text-sm">-₱75.00</span>
          </div>

          <div class="bg-white/[0.02] border border-white/5 p-4 rounded-[2rem] flex items-center justify-between hover:bg-white/[0.05] transition-all group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 bg-slate-800 rounded-2xl flex items-center justify-center text-xl group-hover:scale-110 transition-transform">🏦</div>
              <div>
                <p class="font-black text-sm tracking-tight">Top-up Wallet</p>
                <p class="text-[10px] text-slate-500 font-bold uppercase tracking-widest">Yesterday, 09:00 AM</p>
              </div>
            </div>
            <span class="text-emerald-500 font-black text-sm">+₱500.00</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>