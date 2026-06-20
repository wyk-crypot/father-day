<template>
  <div class="scene3d-page">
    <canvas ref="canvasRef" class="scene3d-canvas"></canvas>

    <transition name="text-fade">
      <div v-if="showBlessing" class="blessing-bar">
        <transition name="blessing-swap" mode="out-in">
          <span class="blessing-text" :key="currentBlessingIndex">{{ blessings[currentBlessingIndex] }}</span>
        </transition>
        <div class="blessing-dots">
          <span
            v-for="(_, i) in blessings"
            :key="i"
            class="dot"
            :class="{ active: i === currentBlessingIndex }"
          ></span>
        </div>
      </div>
    </transition>

    <div class="scene3d-hint" v-if="!showBlessing">
      点击灯塔，点亮祝福
    </div>

    <div class="scene3d-footer">
      <button class="nav-btn" @click="emit('next')">继续</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const emit = defineEmits(['next'])

const canvasRef = ref(null)
const showBlessing = ref(false)
const currentBlessingIndex = ref(0)

const blessings = [
  '愿时光慢行，等您看遍山海。',
  '光不言，却始终照路。',
  '您是我见过的，最稳的山脊。',
  '背影如山，岁月有温。',
  '路远，灯在。',
]

let blessingTimer = null

function startBlessingCarousel() {
  if (showBlessing.value) return
  showBlessing.value = true
  currentBlessingIndex.value = 0
  blessingTimer = setInterval(() => {
    currentBlessingIndex.value = (currentBlessingIndex.value + 1) % blessings.length
  }, 3500)
}

let renderer, scene, camera, controls, lighthouseGroup, animId

function initScene() {
  const canvas = canvasRef.value
  const w = canvas.clientWidth
  const h = canvas.clientHeight
  const dpr = Math.min(window.devicePixelRatio, 2)

  renderer = new THREE.WebGLRenderer({ canvas, antialias: true })
  renderer.setSize(w, h)
  renderer.setPixelRatio(dpr)
  renderer.setClearColor(0x0a0e1a)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap

  scene = new THREE.Scene()
  // 雾效
  scene.fog = new THREE.FogExp2(0x0a1a0a, 0.04)

  // 相机
  const fov = w > h ? 45 : 60
  camera = new THREE.PerspectiveCamera(fov, w / h, 0.1, 200)
  camera.position.set(0, 4, 12)
  camera.lookAt(0, 2, 0)

  // 控制器
  controls = new OrbitControls(camera, canvas)
  controls.enableDamping = true
  controls.dampingFactor = 0.08
  controls.minDistance = 6
  controls.maxDistance = 25
  controls.minPolarAngle = Math.PI * 0.15
  controls.maxPolarAngle = Math.PI * 0.48
  controls.target.set(0, 2, 0)
  controls.update()

  // 光照
  const ambientLight = new THREE.AmbientLight(0x2a3a5c, 0.8)
  scene.add(ambientLight)

  const dirLight = new THREE.DirectionalLight(0xffd4a0, 1.2)
  dirLight.position.set(5, 8, 4)
  dirLight.castShadow = true
  dirLight.shadow.mapSize.set(1024, 1024)
  scene.add(dirLight)

  const backLight = new THREE.DirectionalLight(0x4a6fa5, 0.3)
  backLight.position.set(-3, 4, -5)
  scene.add(backLight)

  // 地面
  const groundGeo = new THREE.PlaneGeometry(60, 60)
  const groundMat = new THREE.MeshLambertMaterial({ color: 0x1a2a1a })
  const ground = new THREE.Mesh(groundGeo, groundMat)
  ground.rotation.x = -Math.PI / 2
  ground.receiveShadow = true
  scene.add(ground)

  // 山体 - Low Poly
  const mountainGeo = new THREE.ConeGeometry(3, 6, 8, 1)
  // 扰动顶点制造低多边形效果
  const posAttr = mountainGeo.getAttribute('position')
  for (let i = 0; i < posAttr.count; i++) {
    const x = posAttr.getX(i)
    const y = posAttr.getY(i)
    const z = posAttr.getZ(i)
    if (y > -3 && y < 3) { // 不动底面和顶面中心
      posAttr.setX(i, x + (Math.random() - 0.5) * 0.4)
      posAttr.setZ(i, z + (Math.random() - 0.5) * 0.4)
    }
  }
  mountainGeo.computeVertexNormals()

  const mountainMat = new THREE.MeshLambertMaterial({
    color: 0x1a3a2a,
    flatShading: true,
  })
  const mountain = new THREE.Mesh(mountainGeo, mountainMat)
  mountain.position.y = 3
  mountain.castShadow = true
  mountain.receiveShadow = true
  scene.add(mountain)

  // 副山
  const sub1Geo = new THREE.ConeGeometry(1.8, 3.5, 6, 1)
  const sub1Pos = sub1Geo.getAttribute('position')
  for (let i = 0; i < sub1Pos.count; i++) {
    const y = sub1Pos.getY(i)
    if (y > -1.75 && y < 1.75) {
      sub1Pos.setX(i, sub1Pos.getX(i) + (Math.random() - 0.5) * 0.3)
      sub1Pos.setZ(i, sub1Pos.getZ(i) + (Math.random() - 0.5) * 0.3)
    }
  }
  sub1Geo.computeVertexNormals()
  const sub1 = new THREE.Mesh(sub1Geo, mountainMat.clone())
  sub1.material.color.set(0x1d3328)
  sub1.position.set(-3.5, 1.75, -1)
  sub1.castShadow = true
  scene.add(sub1)

  const sub2Geo = new THREE.ConeGeometry(1.4, 2.8, 5, 1)
  const sub2Pos = sub2Geo.getAttribute('position')
  for (let i = 0; i < sub2Pos.count; i++) {
    const y = sub2Pos.getY(i)
    if (y > -1.4 && y < 1.4) {
      sub2Pos.setX(i, sub2Pos.getX(i) + (Math.random() - 0.5) * 0.25)
      sub2Pos.setZ(i, sub2Pos.getZ(i) + (Math.random() - 0.5) * 0.25)
    }
  }
  sub2Geo.computeVertexNormals()
  const sub2 = new THREE.Mesh(sub2Geo, mountainMat.clone())
  sub2.material.color.set(0x1a3525)
  sub2.position.set(3, 1.4, 1.5)
  sub2.castShadow = true
  scene.add(sub2)

  // 灯塔
  lighthouseGroup = new THREE.Group()
  lighthouseGroup.position.set(0, 6, 0)

  // 灯塔柱体
  const poleGeo = new THREE.CylinderGeometry(0.15, 0.2, 1.5, 8)
  const poleMat = new THREE.MeshLambertMaterial({ color: 0x8b7355 })
  const pole = new THREE.Mesh(poleGeo, poleMat)
  pole.castShadow = true
  lighthouseGroup.add(pole)

  // 灯塔顶部发光球
  const bulbGeo = new THREE.SphereGeometry(0.35, 16, 16)
  const bulbMat = new THREE.MeshBasicMaterial({
    color: 0xffd4a0,
    transparent: true,
    opacity: 0.9,
  })
  const bulb = new THREE.Mesh(bulbGeo, bulbMat)
  bulb.position.y = 1
  lighthouseGroup.add(bulb)

  // 灯塔点光源
  const pointLight = new THREE.PointLight(0xffd4a0, 2, 15)
  pointLight.position.y = 1
  lighthouseGroup.add(pointLight)

  scene.add(lighthouseGroup)

  // 小树木装饰
  for (let i = 0; i < 12; i++) {
    const treeGeo = new THREE.ConeGeometry(0.3 + Math.random() * 0.2, 0.8 + Math.random() * 0.5, 5)
    const treeMat = new THREE.MeshLambertMaterial({
      color: new THREE.Color().setHSL(0.3, 0.3 + Math.random() * 0.2, 0.15 + Math.random() * 0.1),
      flatShading: true,
    })
    const tree = new THREE.Mesh(treeGeo, treeMat)
    const angle = Math.random() * Math.PI * 2
    const dist = 4 + Math.random() * 5
    tree.position.set(Math.cos(angle) * dist, 0.4, Math.sin(angle) * dist)
    tree.castShadow = true
    scene.add(tree)
  }

  // 点击检测
  const raycaster = new THREE.Raycaster()
  const pointer = new THREE.Vector2()

  canvas.addEventListener('click', (e) => {
    const rect = canvas.getBoundingClientRect()
    pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1
    pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1
    raycaster.setFromCamera(pointer, camera)
    const intersects = raycaster.intersectObjects(lighthouseGroup.children, true)
    if (intersects.length > 0) {
      startBlessingCarousel()
    }
  })

  // 触摸点击
  canvas.addEventListener('touchend', (e) => {
    if (e.changedTouches.length === 1 && !controls._moved) {
      const touch = e.changedTouches[0]
      const rect = canvas.getBoundingClientRect()
      pointer.x = ((touch.clientX - rect.left) / rect.width) * 2 - 1
      pointer.y = -((touch.clientY - rect.top) / rect.height) * 2 + 1
      raycaster.setFromCamera(pointer, camera)
      const intersects = raycaster.intersectObjects(lighthouseGroup.children, true)
      if (intersects.length > 0) {
        startBlessingCarousel()
      }
    }
  })

  animate()
}

function animate() {
  animId = requestAnimationFrame(animate)
  controls.update()

  // 灯塔光球呼吸
  if (lighthouseGroup) {
    const bulb = lighthouseGroup.children[1]
    if (bulb) {
      bulb.material.opacity = 0.7 + Math.sin(Date.now() * 0.003) * 0.25
    }
    const pLight = lighthouseGroup.children[2]
    if (pLight) {
      pLight.intensity = 1.5 + Math.sin(Date.now() * 0.003) * 0.8
    }
  }

  renderer.render(scene, camera)
}

function onResize() {
  if (!renderer || !canvasRef.value) return
  const canvas = canvasRef.value
  const w = canvas.clientWidth
  const h = canvas.clientHeight
  camera.aspect = w / h
  camera.fov = w > h ? 45 : 60
  camera.updateProjectionMatrix()
  renderer.setSize(w, h)
}

onMounted(() => {
  initScene()
  window.addEventListener('resize', onResize)
})

onUnmounted(() => {
  cancelAnimationFrame(animId)
  clearInterval(blessingTimer)
  controls?.dispose()
  renderer?.dispose()
  window.removeEventListener('resize', onResize)
})
</script>

<style scoped>
.scene3d-page {
  width: 100%;
  height: 100dvh;
  position: relative;
  background: #0a0e1a;
  overflow: hidden;
}

.scene3d-canvas {
  width: 100%;
  height: 100%;
  display: block;
  touch-action: none;
}

.blessing-bar {
  position: absolute;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%);
  padding: 16px 28px 12px;
  background: rgba(212, 175, 55, 0.15);
  border: 1px solid rgba(212, 175, 55, 0.25);
  border-radius: 12px;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  text-align: center;
  min-width: 240px;
}

.blessing-text {
  display: block;
  color: rgba(232, 224, 208, 0.95);
  font-size: clamp(14px, 3.8vw, 17px);
  letter-spacing: 2px;
  white-space: nowrap;
}

.blessing-dots {
  display: flex;
  justify-content: center;
  gap: 6px;
  margin-top: 10px;
}

.dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: rgba(212, 175, 55, 0.25);
  transition: background 0.3s ease, transform 0.3s ease;
}
.dot.active {
  background: rgba(212, 175, 55, 0.8);
  transform: scale(1.3);
}

.scene3d-hint {
  position: absolute;
  bottom: 80px;
  left: 0;
  right: 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.3);
  font-size: 13px;
  letter-spacing: 2px;
  pointer-events: none;
  animation: hintPulse 2s ease-in-out infinite;
}

@keyframes hintPulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.6; }
}

.scene3d-footer {
  position: absolute;
  bottom: 20px;
  left: 0;
  right: 0;
  text-align: center;
}

.nav-btn {
  padding: 10px 40px;
  background: transparent;
  border: 1px solid rgba(212, 175, 55, 0.4);
  border-radius: 24px;
  color: #d4af37;
  font-size: 14px;
  letter-spacing: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: inherit;
}
.nav-btn:active {
  background: rgba(212, 175, 55, 0.15);
  transform: scale(0.96);
}

/* 祝福文字过渡 */
.text-fade-enter-active {
  transition: opacity 0.8s ease, transform 0.8s ease;
}
.text-fade-leave-active {
  transition: opacity 0.5s ease;
}
.text-fade-enter-from {
  opacity: 0;
  transform: translateX(-50%) translateY(20px);
}
.text-fade-leave-to {
  opacity: 0;
}

/* 轮播切换动画 */
.blessing-swap-enter-active {
  transition: opacity 0.5s ease, transform 0.5s ease;
}
.blessing-swap-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.blessing-swap-enter-from {
  opacity: 0;
  transform: translateY(8px);
}
.blessing-swap-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
