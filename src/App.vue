<template>
  <div class="app-root" @touchstart="onTouchStart" @touchend="onTouchEnd" @touchmove="onTouchMoveGlobal">
    <transition name="page-fade" mode="out-in">
      <HomePage v-if="currentPage === 'home'" @next="goTo('timeline')" />
      <TimelinePage v-else-if="currentPage === 'timeline'" @next="goTo('scene3d')" />
      <Scene3DPage v-else-if="currentPage === 'scene3d'" @next="goTo('message')" />
      <MessagePage v-else-if="currentPage === 'message'" @next="goTo('home')" />
    </transition>

    <!-- 长按彩蛋遮罩 -->
    <transition name="overlay-fade">
      <div v-if="showOverlay" class="easter-overlay" @click.self="showOverlay = false">
        <div class="easter-card">
          <input
            v-model="starText"
            class="easter-input"
            placeholder="想说些什么…"
            maxlength="120"
          />
          <button class="easter-btn" @click="sendStar">放飞</button>
          <div class="flying-texts">
            <span
              v-for="(msg, i) in flyingMessages"
              :key="msg.id"
              class="flying-text"
              :style="{ animationDelay: i * 0.1 + 's' }"
            >{{ msg.text }}</span>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import HomePage from './components/HomePage.vue'
import TimelinePage from './components/TimelinePage.vue'
import Scene3DPage from './components/Scene3DPage.vue'
import MessagePage from './components/MessagePage.vue'

const currentPage = ref('home')
const showOverlay = ref(false)
const starText = ref('')
const flyingMessages = ref([])

let longPressTimer = null
let touchStartY = 0
let flyingId = 0

function goTo(page) {
  currentPage.value = page
}

function onTouchStart(e) {
  touchStartY = e.touches[0].clientY
  longPressTimer = setTimeout(() => {
    showOverlay.value = true
  }, 3000)
}

function onTouchEnd() {
  clearTimeout(longPressTimer)
}

function onTouchMoveGlobal(e) {
  clearTimeout(longPressTimer)
}

function sendStar() {
  const text = starText.value.trim()
  if (!text) return

  const msg = { id: ++flyingId, text }
  flyingMessages.value.push(msg)

  // 保存至 localStorage
  const saved = JSON.parse(localStorage.getItem('starMessages') || '[]')
  saved.push({ text, time: Date.now() })
  localStorage.setItem('starMessages', JSON.stringify(saved))

  starText.value = ''

  // 动画结束后清理
  setTimeout(() => {
    flyingMessages.value = flyingMessages.value.filter(m => m.id !== msg.id)
  }, 2500)
}

// 阻止全局默认滚动
function preventScroll(e) {
  if (currentPage.value === 'home') {
    // HomePage 自己处理
    return
  }
}

onMounted(() => {
  document.body.addEventListener('touchmove', preventScroll, { passive: false })
})

onUnmounted(() => {
  document.body.removeEventListener('touchmove', preventScroll)
})
</script>

<style scoped>
.app-root {
  width: 100%;
  height: 100dvh;
  overflow: hidden;
  background: #0a0e1a;
  position: relative;
}

/* 页面切换动画 */
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity 0.8s ease;
}
.page-fade-enter-from,
.page-fade-leave-to {
  opacity: 0;
}

/* 彩蛋遮罩 */
.easter-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(10, 14, 26, 0.7);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.easter-card {
  position: relative;
  width: 80vw;
  max-width: 340px;
  padding: 32px 24px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(212, 175, 55, 0.2);
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  overflow: hidden;
}

.easter-input {
  width: 100%;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 8px;
  color: #e8e0d0;
  font-size: 15px;
  outline: none;
  font-family: inherit;
}
.easter-input::placeholder {
  color: rgba(255, 255, 255, 0.35);
}

.easter-btn {
  padding: 10px 36px;
  background: linear-gradient(135deg, #d4af37, #8b7355);
  border: none;
  border-radius: 20px;
  color: #fff;
  font-size: 15px;
  cursor: pointer;
  letter-spacing: 2px;
  font-family: inherit;
}
.easter-btn:active {
  transform: scale(0.96);
}

.flying-texts {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  pointer-events: none;
}

.flying-text {
  display: block;
  text-align: center;
  color: rgba(212, 175, 55, 0.9);
  font-size: 14px;
  animation: flyUp 2.2s ease-out forwards;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

@keyframes flyUp {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-200%); opacity: 0; }
}

/* 遮罩动画 */
.overlay-fade-enter-active,
.overlay-fade-leave-active {
  transition: opacity 0.4s ease;
}
.overlay-fade-enter-from,
.overlay-fade-leave-to {
  opacity: 0;
}
</style>
