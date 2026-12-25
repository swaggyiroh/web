<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = withDefaults(defineProps<{
  /** Three #rrggbb colours, farthest to nearest */
  colors?: [string, string, string]
  speed?: number
  density?: number
  /** How high the fog reaches, 0 to 1 */
  height?: number
  /** Thin the fog around the pointer */
  interactive?: boolean
}>(), {
  colors: () => ['#bfcce0', '#8ea4c2', '#5f789f'],
  speed: 1,
  density: 1,
  height: 0.65,
  interactive: true,
})

const canvas = ref<HTMLCanvasElement>()

const vert = `#version 300 es
void main() {
  vec2 p = vec2((gl_VertexID << 1) & 2, gl_VertexID & 2);
  gl_Position = vec4(p * 2.0 - 1.0, 0.0, 1.0);
}`

const frag = `#version 300 es
precision highp float;
uniform vec2 uRes, uMouse;
uniform float uTime, uDensity, uHeight, uHover;
uniform vec3 uColors[3];
out vec4 outColor;

float hash(vec2 p) {
  vec3 q = fract(vec3(p.xyx) * 0.1031);
  q += dot(q, q.yzx + 33.33);
  return fract((q.x + q.y) * q.z);
}
float noise(vec2 p) {
  vec2 i = floor(p), f = fract(p);
  f = f * f * (3.0 - 2.0 * f);
  return mix(mix(hash(i), hash(i + vec2(1, 0)), f.x),
             mix(hash(i + vec2(0, 1)), hash(i + vec2(1, 1)), f.x), f.y);
}
float fbm(vec2 p) {
  float v = 0.0, a = 0.5;
  for (int i = 0; i < 5; i++) {
    v += a * noise(p);
    p = mat2(1.6, 1.2, -1.2, 1.6) * p;
    a *= 0.5;
  }
  return v;
}

void main() {
  vec2 uv = gl_FragCoord.xy / uRes;
  vec2 p = gl_FragCoord.xy / uRes.y;
  float d = length(p - uMouse * uRes / uRes.y);
  float clearing = 1.0 - 0.7 * uHover * exp(-d * d * 18.0);

  vec3 col = vec3(0.0);
  float alpha = 0.0;
  for (int i = 0; i < 3; i++) {
    float k = float(i);
    vec2 q = p * (2.2 - k * 0.35) + vec2(k * 7.3, k * 3.1);
    q.x -= uTime * (0.025 + k * 0.025);
    // warp the noise with itself so it billows as it moves
    float w = fbm(q + uTime * 0.03);
    float n = fbm(q + vec2(w, -w) * 1.4);
    float top = uHeight * (1.0 - k * 0.22) + (n - 0.5) * 0.55;
    float a = smoothstep(top + 0.18, top - 0.3, uv.y);
    a *= smoothstep(0.2, 0.75, n) * (0.65 + k * 0.12);
    a = clamp(a * uDensity * clearing, 0.0, 1.0);
    col = uColors[i] * a + col * (1.0 - a);
    alpha = a + alpha * (1.0 - a);
  }
  // tiny dither to avoid banding
  col += (hash(gl_FragCoord.xy) - 0.5) / 255.0 * alpha;
  outColor = vec4(col, alpha);
}`

const rgb = (hex: string) =>
  [1, 3, 5].map(i => parseInt(hex.slice(i, i + 2), 16) / 255)

let cleanup = () => {}
let redraw = () => {}

onMounted(() => {
  const el = canvas.value!
  const gl = el.getContext('webgl2')
  if (!gl) return

  const program = gl.createProgram()!
  for (const [type, src] of [[gl.VERTEX_SHADER, vert], [gl.FRAGMENT_SHADER, frag]] as const) {
    const shader = gl.createShader(type)!
    gl.shaderSource(shader, src)
    gl.compileShader(shader)
    gl.attachShader(program, shader)
  }
  gl.linkProgram(program)
  if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
    console.error(gl.getProgramInfoLog(program))
    return
  }
  gl.useProgram(program)
  const u = (name: string) => gl.getUniformLocation(program, name)
  const loc = {
    res: u('uRes'), mouse: u('uMouse'), time: u('uTime'), density: u('uDensity'),
    height: u('uHeight'), hover: u('uHover'), colors: u('uColors'),
  }

  const still = matchMedia('(prefers-reduced-motion: reduce)').matches
  const mouse = { x: 0.5, y: 0.5, target: 0, hover: 0 }
  let time = 20, last = performance.now(), frame = 0, visible = true

  const draw = () => {
    gl.uniform2f(loc.res, el.width, el.height)
    gl.uniform2f(loc.mouse, mouse.x, mouse.y)
    gl.uniform1f(loc.time, time)
    gl.uniform1f(loc.density, props.density)
    gl.uniform1f(loc.height, props.height)
    gl.uniform1f(loc.hover, mouse.hover)
    gl.uniform3fv(loc.colors, props.colors.flatMap(rgb))
    gl.drawArrays(gl.TRIANGLES, 0, 3)
  }
  const tick = (now: number) => {
    time += Math.min(now - last, 50) / 1000 * props.speed
    last = now
    mouse.hover += (mouse.target - mouse.hover) * 0.05
    draw()
    frame = requestAnimationFrame(tick)
  }
  const sync = () => {
    cancelAnimationFrame(frame)
    last = performance.now()
    if (visible && !still) frame = requestAnimationFrame(tick)
  }

  // fog is soft, so half resolution looks the same and costs far less
  const resize = new ResizeObserver(() => {
    el.width = Math.max(1, el.clientWidth / 2)
    el.height = Math.max(1, el.clientHeight / 2)
    gl.viewport(0, 0, el.width, el.height)
    draw()
  })
  resize.observe(el)

  const seen = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
    sync()
  })
  seen.observe(el)

  // listen on window so content above the fog does not block the pointer
  const move = (e: PointerEvent) => {
    const r = el.getBoundingClientRect()
    mouse.x = (e.clientX - r.left) / r.width
    mouse.y = 1 - (e.clientY - r.top) / r.height
    const inside = mouse.x >= 0 && mouse.x <= 1 && mouse.y >= 0 && mouse.y <= 1
    mouse.target = props.interactive && inside ? 1 : 0
  }
  window.addEventListener('pointermove', move)

  redraw = draw
  cleanup = () => {
    cancelAnimationFrame(frame)
    resize.disconnect()
    seen.disconnect()
    window.removeEventListener('pointermove', move)
  }
})

watch(() => [props.colors, props.density, props.height], () => redraw(), { deep: true })
onBeforeUnmount(() => cleanup())
</script>

<template>
  <canvas ref="canvas" class="fog" aria-hidden="true" />
</template>

<style scoped>
.fog {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}
</style>