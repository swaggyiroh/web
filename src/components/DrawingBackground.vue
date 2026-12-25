<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  background: { type: String, default: '#0b0b0f' }, 
  color: { type: String, default: '#ffffff' },
  lineWidth: { type: Number, default: 6 },
  holdTime: { type: Number, default: 500 },   
  fadeTime: { type: Number, default: 500 },   
  eraseSpeed: { type: Number, default: 700 }, 
})

const canvas = ref(null)

let ctx = null
let strokes = []      
let current = null    
let frame = 0
let width = 0
let height = 0

function resize() {
  const dpr = window.devicePixelRatio || 1
  width = canvas.value.clientWidth
  height = canvas.value.clientHeight
  canvas.value.width = Math.round(width * dpr)
  canvas.value.height = Math.round(height * dpr)
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  render()
}

function life(point, now) {
  const p = Math.min(Math.max((now - point.fadeAt) / props.fadeTime, 0), 1)
  return 1 - p * p * (3 - 2 * p)
}

const mid = (a, b) => ({ x: (a.x + b.x) / 2, y: (a.y + b.y) / 2 })

function segment(from, control, to, alpha) {
  if (alpha <= 0) return
  const v = Math.round(alpha * 255)
  ctx.strokeStyle = `rgb(${v}, ${v}, ${v})`
  ctx.lineWidth = props.lineWidth * (0.35 + 0.65 * alpha) // thins as it fades
  ctx.beginPath()
  ctx.moveTo(from.x, from.y)
  ctx.quadraticCurveTo(control.x, control.y, to.x, to.y)
  ctx.stroke()
}

const layer = document.createElement('canvas')

function render(now = performance.now()) {
  const main = canvas.value.getContext('2d')
  if (layer.width !== canvas.value.width || layer.height !== canvas.value.height) {
    layer.width = canvas.value.width
    layer.height = canvas.value.height
  }
  const dpr = canvas.value.width / (width || 1)
  ctx = layer.getContext('2d')
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

  ctx.globalCompositeOperation = 'source-over'
  ctx.globalAlpha = 1
  ctx.fillStyle = '#000'
  ctx.fillRect(0, 0, width, height)

  ctx.globalCompositeOperation = 'lighten'
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'

  for (const pts of strokes) {
    const last = pts.length - 1
    if (last === 0) {
      segment(pts[0], pts[0], pts[0], life(pts[0], now))
      continue
    }
    const first = mid(pts[0], pts[1])
    segment(pts[0], pts[0], first, life(pts[0], now))
    for (let i = 1; i < last; i++) {
      segment(mid(pts[i - 1], pts[i]), pts[i], mid(pts[i], pts[i + 1]), life(pts[i], now))
    }
    const end = mid(pts[last - 1], pts[last])
    segment(end, end, pts[last], life(pts[last], now))
  }

  ctx.globalCompositeOperation = 'multiply'
  ctx.globalAlpha = 1
  ctx.fillStyle = props.color
  ctx.fillRect(0, 0, width, height)

  main.setTransform(1, 0, 0, 1, 0, 0)
  main.globalCompositeOperation = 'source-over'
  main.fillStyle = props.background
  main.fillRect(0, 0, canvas.value.width, canvas.value.height)
  main.globalCompositeOperation = 'screen'
  main.drawImage(layer, 0, 0)
}

function tick() {
  const now = performance.now()
  for (const pts of strokes) {
    const keep = pts === current ? 1 : 0
    while (pts.length > keep && now - pts[0].fadeAt >= props.fadeTime) pts.shift()
  }
  strokes = strokes.filter((pts) => pts.length)

  render(now)
  frame = strokes.length ? requestAnimationFrame(tick) : 0
}

function start() {
  if (!frame) frame = requestAnimationFrame(tick)
}

function toPoint(e) {
  const rect = canvas.value.getBoundingClientRect()
  return { x: e.clientX - rect.left, y: e.clientY - rect.top, fadeAt: performance.now() + props.holdTime }
}

function onDown(e) {
  if (e.button !== 0 || e.pointerType === 'touch') return
  if (e.target.closest?.('a, button, input, textarea, select, label, [contenteditable], [data-no-draw]')) return
  e.preventDefault()
  document.body.style.userSelect = 'none'
  current = [toPoint(e)]
  strokes.push(current)
  start()
}

function onMove(e) {
  if (!current) return
  if (!(e.buttons & 1)) return onUp() 

  const samples = e.getCoalescedEvents?.()
  for (const ev of samples?.length ? samples : [e]) {
    const point = toPoint(ev)
    const prev = current[current.length - 1]
    const distance = Math.hypot(point.x - prev.x, point.y - prev.y)
    if (distance < 1.5) continue
    point.fadeAt = Math.max(point.fadeAt, prev.fadeAt + (distance / props.eraseSpeed) * 1000)
    current.push(point)
  }
  start()
}

function onUp() {
  if (!current) return
  current = null
  document.body.style.userSelect = ''
}

const listeners = {
  pointerdown: onDown,
  pointermove: onMove,
  pointerup: onUp,
  pointercancel: onUp,
  blur: onUp,
  resize: () => resize(),
}

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  resize()
  for (const [name, fn] of Object.entries(listeners)) window.addEventListener(name, fn)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(frame)
  onUp()
  for (const [name, fn] of Object.entries(listeners)) window.removeEventListener(name, fn)
})
</script>

<template>
  <canvas ref="canvas" class="drawing-background" aria-hidden="true" />
</template>

<style scoped>
.drawing-background {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  pointer-events: none;
}
</style>