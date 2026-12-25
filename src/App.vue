<script setup>
import Timer from './components/Timer.vue';
import { VSnowDirective } from 'vsnow';
import { Fireworks } from '@fireworks-js/vue';
import DrawingBackground from './components/DrawingBackground.vue'
import Fog from './components/Fog.vue'

const today = new Date();
const month = today.getMonth() + 1;
const day = today.getDate();

const isSnowSeason = (month === 12 && day >= 20) || (month === 1 && day <= 5);
const isNewYear = true// (month === 12 && day === 31) || (month === 1 && day === 1);

const vSnow = {
  mounted: (el, binding) => {
    if (isSnowSeason) VSnowDirective.inserted(el, binding);
  },
  unmounted: VSnowDirective.unbind,
};

const fireworkOptions = {
  rocketsPoint: { min: 0, max: 100 }, 
  traceSpeed: 10,
  acceleration: 1.02,
  gravity: 1,
  delay: { min: 60, max: 120 },
  decay: { min: 0.012, max: 0.025 },
  brightness: { min: 70, max: 85 },
  lineWidth: { explosion: { min: 2, max: 5 }, trace: { min: 1, max: 3 } },
  opacity: 0.3,
};


const colors = [
  ['#8ff0d0', '#2fb5b0', '#1f5c8a'], 
  ['#dbeeff', '#7fa8d9', '#34508c'],  
  ['#f0a6d8', '#8b6be0', '#2e2a78'], 
];
const fogColors = colors[Math.floor(Math.random() * colors.length)];

const snow = { density: 40, fall_speed: 2, size: 10, zIndex: '0' };
</script>
<template>
  <div v-snow="snow"
    class="relative isolate h-screen w-screen bg-black text-white overflow-hidden special-elite-regular select-none">
    <DrawingBackground background="#000000" :hold-time="5000" :fade-time="1000" :erase-speed="700" />
    <Fireworks v-if="isNewYear" :options="fireworkOptions" class="absolute inset-0 z-0 pointer-events-none" />
    <Fog :colors="fogColors" :speed="1.5" :density="Math.random()" :height="0.8" :interactive="false"/>
    <div class="relative z-10 h-full flex flex-col items-center justify-center gap-0">
      <div class="flex flex-row">
        <span class="pt-3">Hi, I'm&nbsp;</span>
        <h1 class="text-9xl">Dominik</h1>
      </div>
      <h2>Full-Stack Developer from Germany</h2>
    </div>

    <div class="absolute top-5 left-5 m-2 text-lg w-fit z-10">
      <Timer />
    </div>
  </div>
</template>