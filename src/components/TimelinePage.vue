<template>
  <div class="timeline-page">
    <!-- 标题 -->
    <div class="map-header">
      <h2 class="map-title">沿着旧地图，找到您的足迹</h2>
    </div>

    <!-- 横向滚动地图容器 -->
    <div ref="scrollContainer" class="map-scroll" @scroll="onScroll">
      <div class="map-world">
        <!-- 背景地图 SVG -->
        <svg class="map-bg" viewBox="0 0 2400 600" preserveAspectRatio="xMidYMid slice">
          <!-- 山脉 -->
          <path d="M100,480 L220,320 L340,460 L400,350 L520,480" fill="none" stroke="rgba(90,75,55,0.15)" stroke-width="2"/>
          <path d="M600,500 L750,340 L850,420 L950,300 L1100,490" fill="none" stroke="rgba(90,75,55,0.12)" stroke-width="1.5"/>
          <path d="M1300,470 L1420,350 L1540,430 L1620,310 L1750,480" fill="none" stroke="rgba(90,75,55,0.13)" stroke-width="1.5"/>
          <path d="M1900,500 L2020,370 L2140,450 L2250,330 L2380,490" fill="none" stroke="rgba(90,75,55,0.1)" stroke-width="1.5"/>
          <!-- 河流 -->
          <path d="M0,400 Q300,380 600,420 T1200,390 T1800,410 T2400,380" fill="none" stroke="rgba(70,100,140,0.12)" stroke-width="2.5"/>
          <path d="M0,450 Q400,430 800,460 T1600,440 T2400,450" fill="none" stroke="rgba(70,100,140,0.08)" stroke-width="1.5"/>
          <!-- 网格 -->
          <g stroke="rgba(212,175,55,0.04)" stroke-width="0.5">
            <line x1="0" y1="150" x2="2400" y2="150"/>
            <line x1="0" y1="300" x2="2400" y2="300"/>
            <line x1="0" y1="450" x2="2400" y2="450"/>
            <line x1="400" y1="0" x2="400" y2="600"/>
            <line x1="800" y1="0" x2="800" y2="600"/>
            <line x1="1200" y1="0" x2="1200" y2="600"/>
            <line x1="1600" y1="0" x2="1600" y2="600"/>
            <line x1="2000" y1="0" x2="2000" y2="600"/>
          </g>
          <!-- 罗盘装饰 -->
          <g transform="translate(2280,80)" opacity="0.12">
            <circle cx="0" cy="0" r="30" fill="none" stroke="#d4af37" stroke-width="1"/>
            <line x1="0" y1="-35" x2="0" y2="35" stroke="#d4af37" stroke-width="0.8"/>
            <line x1="-35" y1="0" x2="35" y2="0" stroke="#d4af37" stroke-width="0.8"/>
            <text x="0" y="-40" text-anchor="middle" fill="#d4af37" font-size="10">N</text>
          </g>
        </svg>

        <!-- 路线 SVG -->
        <svg class="route-svg" viewBox="0 0 2400 600" preserveAspectRatio="xMidYMid slice">
          <defs>
            <linearGradient id="routeGrad" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#8b7355"/>
              <stop offset="50%" stop-color="#d4af37"/>
              <stop offset="100%" stop-color="#8b7355"/>
            </linearGradient>
          </defs>
          <path
            ref="routePath"
            :d="routeD"
            fill="none"
            stroke="url(#routeGrad)"
            stroke-width="2.5"
            stroke-dasharray="10,6"
            stroke-linecap="round"
            class="route-line"
            :class="{ 'route-animated': routeAnimated }"
          />
        </svg>

        <!-- 节点层 -->
        <div class="nodes-layer">
          <div
            v-for="(node, i) in timelineData"
            :key="i"
            class="node-group"
            :style="{ left: nodePositions[i].x + 'px', top: nodePositions[i].y + 'px' }"
            :class="{ 'node-visible': visibleNodes.has(i) }"
          >
            <!-- 连接线 -->
            <div class="node-connector connector-up"></div>
            <div class="node-connector connector-down"></div>

            <!-- 父亲节点（上方） -->
            <div
              class="node-marker node-father marker-top"
              @click="onNodeClick(i, $event)"
            >
              <div class="node-bubble bubble-father" v-if="visibleNodes.has(i)">
                <p class="bubble-text">{{ node.father }}</p>
              </div>
              <span class="marker-year year-top">{{ node.year }}</span>
              <div class="marker-circle">
                <span class="marker-icon">{{ node.fatherIcon }}</span>
              </div>
            </div>

            <!-- 我的节点（下方） -->
            <div
              class="node-marker node-me marker-bottom"
              @click="onNodeClick(i, $event)"
            >
              <div class="marker-triangle">
                <span class="marker-icon">{{ node.meIcon }}</span>
              </div>
              <span class="marker-year year-bottom">{{ node.year }}</span>
              <div class="node-bubble bubble-me" v-if="visibleNodes.has(i)">
                <p class="bubble-text">{{ node.me }}</p>
              </div>
            </div>

            <!-- 粒子容器 -->
            <div class="particles-container" :ref="el => setParticleRef(i, el)"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- 滚动提示 -->
    <div class="scroll-hint" v-if="showScrollHint">
      <span class="hint-arrow">→</span>
      <span>横向滑动</span>
    </div>

    <!-- 底部导航 -->
    <div class="timeline-footer">
      <button class="nav-btn" @click="emit('next')">继续</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'

const emit = defineEmits(['next'])

const scrollContainer = ref(null)
const routePath = ref(null)
const routeAnimated = ref(false)
const showScrollHint = ref(true)
const visibleNodes = ref(new Set())
const particleRefs = ref({})

const timelineData = [
  { year: '2007', father: '辛勤养家', fatherIcon: '💼', me: '出生', meIcon: '👣' },
  { year: '2019', father: '家中脊梁', fatherIcon: '⚒', me: '初次离家', meIcon: '✏' },
  { year: '2020', father: '重担在肩', fatherIcon: '⏰', me: '学会坚强', meIcon: '🛡' },
  { year: '2025', father: '鬓发初雪', fatherIcon: '❄', me: '离家求学', meIcon: '🧳' },

]

// 世界尺寸
const worldW = 2400
const worldH = 600
const nodeSpacing = worldW / (timelineData.length + 1)

// 路线 SVG 路径（蜿蜒曲线）
const routeD = computed(() => {
  const pts = timelineData.map((_, i) => ({
    x: nodeSpacing * (i + 1),
    y: worldH / 2 + Math.sin(i * 1.2) * 30,
  }))

  let d = `M 60,${worldH / 2 + 40}`
  for (let i = 0; i < pts.length; i++) {
    const prev = i === 0 ? { x: 60, y: worldH / 2 + 40 } : pts[i - 1]
    const curr = pts[i]
    const cpx1 = prev.x + (curr.x - prev.x) * 0.35
    const cpx2 = prev.x + (curr.x - prev.x) * 0.65
    d += ` C ${cpx1},${prev.y} ${cpx2},${curr.y} ${curr.x},${curr.y}`
  }
  d += ` Q ${worldW - 120},${pts[pts.length - 1].y - 20} ${worldW - 60},${worldH / 2 - 30}`
  return d
})

// 节点位置
const nodePositions = computed(() =>
  timelineData.map((_, i) => ({
    x: nodeSpacing * (i + 1),
    y: worldH / 2 + Math.sin(i * 1.2) * 30,
  }))
)

function setParticleRef(index, el) {
  if (el) particleRefs.value[index] = el
}

// 点击节点 - 金色粒子飘散
function onNodeClick(index) {
  const container = particleRefs.value[index]
  if (!container) return

  for (let i = 0; i < 10; i++) {
    const particle = document.createElement('span')
    particle.className = 'particle'
    const angle = (Math.PI * 2 / 10) * i + Math.random() * 0.4
    const dist = 25 + Math.random() * 35
    particle.style.setProperty('--dx', Math.cos(angle) * dist + 'px')
    particle.style.setProperty('--dy', Math.sin(angle) * dist + 'px')
    particle.style.setProperty('--delay', Math.random() * 0.15 + 's')
    particle.style.setProperty('--size', 3 + Math.random() * 4 + 'px')
    container.appendChild(particle)
    setTimeout(() => particle.remove(), 1000)
  }
}

function onScroll() {
  if (showScrollHint.value) showScrollHint.value = false
}

// IntersectionObserver - 节点进入视口时浮现文字
let observer = null

function initObserver() {
  const container = scrollContainer.value
  if (!container) return

  const nodeEls = container.querySelectorAll('.node-group')
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        const idx = Array.from(nodeEls).indexOf(entry.target)
        if (idx >= 0 && entry.isIntersecting) {
          visibleNodes.value = new Set([...visibleNodes.value, idx])
        }
      })
    },
    { root: container, threshold: 0.2 }
  )
  nodeEls.forEach((el) => observer.observe(el))
}

onMounted(async () => {
  await nextTick()
  requestAnimationFrame(() => {
    routeAnimated.value = true
  })
  initObserver()
  // 首个节点立即可见
  setTimeout(() => {
    visibleNodes.value = new Set([0])
  }, 500)
})

onUnmounted(() => {
  observer?.disconnect()
})
</script>

<style scoped>
.timeline-page {
  width: 100%;
  height: 100dvh;
  background: linear-gradient(135deg, #0c1220 0%, #14100a 50%, #0a1510 100%);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
}

/* ===== 标题 ===== */
.map-header {
  flex-shrink: 0;
  text-align: center;
  padding: 20px 16px 10px;
}
.map-title {
  color: rgba(212, 175, 55, 0.75);
  font-size: clamp(17px, 4.5vw, 20px);
  font-weight: 400;
  letter-spacing: 3px;
}

/* ===== 横向滚动容器 ===== */
.map-scroll {
  flex: 1;
  overflow-x: auto;
  overflow-y: hidden;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
  scroll-snap-type: x proximity;
  position: relative;
  
  
}
.map-scroll::-webkit-scrollbar { display: none; }

.map-world {
  position: relative;
  width: 2400px;
  height: 100%;
  min-height: 380px;
}

/* ===== 背景地图 SVG ===== */
.map-bg,
.route-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

/* ===== 路线动画 ===== */
.route-line {
  stroke-dasharray: 10, 6;
  stroke-dashoffset: 6000;
  transition: stroke-dashoffset 3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.route-line.route-animated {
  stroke-dashoffset: 0;
}

/* ===== 节点层 ===== */
.nodes-layer {
  position: absolute;
  inset: 0;
}

.node-group {
  position: absolute;
  transform: translate(-50%, -50%);
  scroll-snap-align: center;
  z-index: 2;
}

/* 连接线 */
.node-connector {
  position: absolute;
  left: 50%;
  width: 1px;
  transform: translateX(-50%);
}
.connector-up {
  bottom: 50%;
  height: 70px;
  background: linear-gradient(0deg, rgba(212,175,55,0.35), rgba(212,175,55,0.05));
}
.connector-down {
  top: 50%;
  height: 70px;
  background: linear-gradient(180deg, rgba(212,175,55,0.35), rgba(212,175,55,0.05));
}

/* ===== 节点标记 ===== */
.node-marker {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  z-index: 3;
  opacity: 0;
  transition: opacity 0.6s ease;
}
.node-visible .node-marker {
  opacity: 1;
}

.marker-top {
  bottom: calc(50% + 35px);
  flex-direction: column;
}
.marker-bottom {
  top: calc(50% + 35px);
  flex-direction: column;
}

/* 父亲 - 深褐圆形 */
.marker-circle {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(55, 40, 25, 0.9);
  border: 2px solid rgba(139, 115, 85, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 0 14px rgba(139, 115, 85, 0.25);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}
.marker-circle:active {
  transform: scale(0.9);
  box-shadow: 0 0 22px rgba(139, 115, 85, 0.5);
}

/* 我的 - 金色三角 */
.marker-triangle {
  width: 0;
  height: 0;
  border-left: 26px solid transparent;
  border-right: 26px solid transparent;
  border-bottom: 46px solid rgba(212, 175, 55, 0.8);
  position: relative;
  filter: drop-shadow(0 0 8px rgba(212, 175, 55, 0.25));
  transition: filter 0.25s ease;
}
.marker-triangle:active {
  filter: drop-shadow(0 0 16px rgba(212, 175, 55, 0.5));
}
.marker-triangle .marker-icon {
  position: absolute;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 16px;
}

.marker-icon {
  font-size: 20px;
  line-height: 1;
}

/* 年份 */
.marker-year {
  color: #d4af37;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 1px;
  opacity: 0.75;
}
.year-top {
  order: -1; /* 年份在圆形上方 */
}
.year-bottom {
  order: 2; /* 年份在三角形下方 */
}

/* ===== 事件气泡 ===== */
.node-bubble {
  position: absolute;
  white-space: nowrap;
  padding: 8px 16px;
  background: rgba(10, 14, 26, 0.82);
  border: 1px solid rgba(212, 175, 55, 0.15);
  border-radius: 8px;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  pointer-events: none;
  animation: bubbleIn 0.5s ease both;
}

.bubble-father {
  bottom: calc(100% + 6px);
  left: 50%;
  transform: translateX(-50%);
}
.bubble-me {
  top: calc(100% + 6px);
  left: 50%;
  transform: translateX(-50%);
}

.bubble-text {
  color: rgba(232, 224, 208, 0.9);
  font-size: clamp(13px, 3.2vw, 14px);
  letter-spacing: 1px;
  margin: 0;
}

@keyframes bubbleIn {
  from { opacity: 0; transform: translateX(-50%) translateY(6px); }
  to   { opacity: 1; transform: translateX(-50%) translateY(0); }
}

/* ===== 粒子效果 ===== */
.particles-container {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 0;
  height: 0;
  pointer-events: none;
  z-index: 10;
}

.particle {
  position: absolute;
  width: var(--size, 4px);
  height: var(--size, 4px);
  border-radius: 50%;
  background: #d4af37;
  box-shadow: 0 0 6px rgba(212, 175, 55, 0.8);
  animation: particleFly 0.85s ease-out forwards;
  animation-delay: var(--delay, 0s);
}

@keyframes particleFly {
  0%   { transform: translate(0, 0) scale(1); opacity: 1; }
  100% { transform: translate(var(--dx), var(--dy)) scale(0); opacity: 0; }
}

/* ===== 滚动提示 ===== */
.scroll-hint {
  position: absolute;
  bottom: 68px;
  left: 0;
  right: 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.3);
  font-size: 12px;
  letter-spacing: 2px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  pointer-events: none;
  animation: hintPulse 2s ease-in-out infinite;
}
.hint-arrow {
  font-size: 16px;
  animation: arrowSlide 1.5s ease-in-out infinite;
}

@keyframes hintPulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.6; }
}
@keyframes arrowSlide {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(6px); }
}

/* ===== 底部导航 ===== */
.timeline-footer {
  flex-shrink: 0;
  text-align: center;
  padding: 10px 0 18px;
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

/* ===== 横屏适配 ===== */
@media (min-width: 768px) and (orientation: landscape) {
  .map-header { padding: 14px 16px 6px; }
  .map-world  { min-height: 440px; }
  .marker-circle { width: 58px; height: 58px; }
  .marker-icon { font-size: 24px; }
  .marker-triangle {
    border-left-width: 30px;
    border-right-width: 30px;
    border-bottom-width: 52px;
  }
  .marker-triangle .marker-icon { font-size: 18px; top: 14px; }
  .node-bubble { padding: 10px 20px; }
  .bubble-text { font-size: 15px; }
  .connector-up,
  .connector-down { height: 90px; }
}
</style>
