<template>
  <div class="min-h-screen bg-[#080a0f] text-white flex flex-col p-8">
    <div class="max-w-md mx-auto w-full flex-grow flex flex-col">
      <div class="flex justify-between items-center mb-12">
        <button @click="$router.back()" class="p-2 bg-white/5 rounded-xl border border-white/10">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" /></svg>
        </button>
        <span class="text-[10px] font-black uppercase tracking-[0.3em] text-slate-500">My Payment QR</span>
        <div class="w-10"></div> </div>

      <div class="bg-[#11141b] border border-white/10 rounded-[3rem] p-10 shadow-2xl text-center relative overflow-hidden">
        <div class="absolute -top-20 -left-20 w-40 h-40 bg-emerald-500/20 rounded-full blur-[80px]"></div>

        <h2 class="text-2xl font-black tracking-tighter mb-2">QR-PAY CODE</h2>
        <p class="text-slate-500 text-xs mb-10 uppercase tracking-widest font-bold">Show this to the vendor</p>

        <div class="bg-white p-6 rounded-[2.5rem] aspect-square flex items-center justify-center mb-10 shadow-[0_0_50px_rgba(255,255,255,0.05)]">
          <div class="w-full h-full bg-slate-100 rounded-3xl border-8 border-slate-100 flex items-center justify-center relative overflow-hidden">
             <img src="https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=USER-12345" alt="QR Code" class="w-full h-full grayscale opacity-90" />
             <div class="absolute top-0 left-0 w-full h-1 bg-emerald-500 shadow-[0_0_15px_#10b981] animate-bounce translate-y-40"></div>
          </div>
        </div>

        <div class="space-y-2">
          <p class="text-slate-400 text-xs font-bold uppercase tracking-widest">Juan Dela Cruz</p>
          <p class="text-[10px] text-slate-600 font-mono italic">Valid for 5 minutes only</p>
        </div>
      </div>

      <div class="mt-10 text-center">
        <p class="text-slate-500 text-xs font-medium px-10 leading-relaxed">Ensure your screen brightness is at maximum for faster scanning.</p>
      </div>
    </div>
  </div>
</template>