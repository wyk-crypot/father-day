<template>
  <div class="home-page" @touchstart="onTouchStart" @touchmove="onTouchMove">
    <canvas ref="canvasRef" class="home-canvas"></canvas>
    <div class="home-text">有一些光，始终在。</div>
    <div class="swipe-hint">
      <span class="swipe-arrow">↑</span>
      <span>向上滑动</span>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

const emit = defineEmits(['next'])

const canvasRef = ref(null)
let renderer, scene, camera, ring, centerLight
let animId = null
let touchStartY = 0
let swiped = false

function initScene() {
  const canvas = canvasRef.value
  const w = canvas.clientWidth
  const h = canvas.clientHeight
  const dpr = Math.min(window.devicePixelRatio, 2)

  renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(w, h)
  renderer.setPixelRatio(dpr)

  scene = new THREE.Scene()

  camera = new THREE.PerspectiveCamera(60, w / h, 0.1, 100)
  camera.position.set(0, 0, 6)

  // 粒子星环 - 在 YZ 平面（竖屏看是竖立的圆环）
  const particleCount = 600
  const radius = 2.2
  const geometry = new THREE.BufferGeometry()
  const positions = new Float32Array(particleCount * 3)
  const colors = new Float32Array(particleCount * 3)

  for (let i = 0; i < particleCount; i++) {
    const angle = (i / particleCount) * Math.PI * 2
    const r = radius + (Math.random() - 0.5) * 0.25
    // YZ 平面圆环
    positions[i * 3] = (Math.random() - 0.5) * 0.15     // x 微量偏移
    positions[i * 3 + 1] = Math.cos(angle) * r           // y
    positions[i * 3 + 2] = Math.sin(angle) * r           // z

    // 金色渐变
    const t = i / particleCount
    colors[i * 3] = 0.83 + t * 0.17     // r
    colors[i * 3 + 1] = 0.69 + t * 0.1  // g
    colors[i * 3 + 2] = 0.22 - t * 0.1  // b
  }

  geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))

  const material = new THREE.PointsMaterial({
    size: 0.04,
    vertexColors: true,
    transparent: true,
    opacity: 0.85,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  })

  ring = new THREE.Points(geometry, material)
  scene.add(ring)

  // 中心柔光点
  const glowGeo = new THREE.SphereGeometry(0.15, 16, 16)
  const glowMat = new THREE.MeshBasicMaterial({
    color: 0xd4af37,
    transparent: true,
    opacity: 0.5,
  })
  centerLight = new THREE.Mesh(glowGeo, glowMat)
  scene.add(centerLight)

  animate()
}

function animate() {
  animId = requestAnimationFrame(animate)
  ring.rotation.x += 0.003
  centerLight.material.opacity = 0.4 + Math.sin(Date.now() * 0.002) * 0.15
  renderer.render(scene, camera)
}

function onTouchStart(e) {
  touchStartY = e.touches[0].clientY
}

function onTouchMove(e) {
  if (swiped) return
  const dy = touchStartY - e.touches[0].clientY
  if (dy > 80) {
    swiped = true
    emit('next')
  }
}

function onResize() {
  if (!renderer || !canvasRef.value) return
  const w = canvasRef.value.clientWidth
  const h = canvasRef.value.clientHeight
  camera.aspect = w / h
  camera.updateProjectionMatrix()
  renderer.setSize(w, h)
}

onMounted(() => {
  initScene()
  window.addEventListener('resize', onResize)
})

onUnmounted(() => {
  cancelAnimationFrame(animId)
  renderer?.dispose()
  window.removeEventListener('resize', onResize)
})
</script>

<style scoped>
.home-page {
  width: 100%;
  height: 100dvh;
  position: relative;
  background: radial-gradient(ellipse at center, #0f1a2e 0%, #0a0e1a 60%, #050810 100%);
  overflow: hidden;
  touch-action: none;
}

.home-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.home-text {
  position: absolute;
  bottom: 22%;
  left: 0;
  right: 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.55);
  font-size: clamp(14px, 4vw, 18px);
  letter-spacing: 4px;
  pointer-events: none;
}

.swipe-hint {
  position: absolute;
  bottom: 8%;
  left: 0;
  right: 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.3);
  font-size: 12px;
  letter-spacing: 2px;
  animation: hintPulse 2s ease-in-out infinite;
  pointer-events: none;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.swipe-arrow {
  font-size: 16px;
  animation: arrowFloat 1.5s ease-in-out infinite;
}

@keyframes hintPulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.6; }
}

@keyframes arrowFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-6px); }
}
</style>
