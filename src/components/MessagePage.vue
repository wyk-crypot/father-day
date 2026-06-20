<template>
  <div class="message-page">
    <div class="message-bg"></div>

    <div class="message-scroll">
      <div class="message-inner">
        <!-- 标题区 -->
        <div class="message-header">
          <h2 class="message-title">有些话，写在风里</h2>
          <p class="message-subtitle">一些小事，想对您说</p>
        </div>

        <!-- 信件列表 -->
        <div class="letters-container">
          <div
            v-for="(letter, i) in letters"
            :key="i"
            class="letter-card"
            :style="{ animationDelay: 0.5 + i * 0.35 + 's' }"
          >
            <!-- 顶部装饰点 -->
            <div class="accent-dot"></div>

            <!-- 信件正文 -->
            <div class="letter-body">
              <p class="letter-text">{{ letter.text }}</p>
            </div>
          </div>
        </div>

        <!-- 尾句 -->
        <div class="ending-section">
          <div class="ending-divider"></div>
          <p class="ending-text">请你说到做到。</p>
        </div>

        <!-- 底部导航 -->
        <div class="message-footer">
          <button class="nav-btn" @click="emit('next')">回到开始</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['next'])

const letters = [
  { text: '少喝酒，注意身体。' },
  { text: '给您买了个水杯，多喝点茶。' },
  { text: '感谢您对家庭的奉献。' },
]
</script>

<style scoped>
.message-page {
  width: 100%;
  height: 100dvh;
  position: relative;
  overflow: hidden;
}

.message-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, #0a0e1a 0%, #0f1520 40%, #131a12 100%);
  z-index: 0;
}

.message-scroll {
  position: relative;
  z-index: 1;
  width: 100%;
  height: 100%;
  overflow-y: auto;
  overflow-x: hidden;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.message-scroll::-webkit-scrollbar { display: none; }

.message-inner {
  padding: 40px 24px 56px;
  max-width: 420px;
  margin: 0 auto;
  width: 100%;
  min-height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

/* ===== 标题 ===== */
.message-header {
  text-align: center;
  margin-bottom: 40px;
  animation: fadeIn 0.8s ease both;
}

.message-title {
  color: #d4af37;
  font-size: clamp(22px, 5.5vw, 26px);
  font-weight: 400;
  letter-spacing: 4px;
  margin-bottom: 10px;
}

.message-subtitle {
  color: rgba(232, 224, 208, 0.35);
  font-size: clamp(13px, 3.2vw, 15px);
  letter-spacing: 2px;
}

/* ===== 信件卡片 ===== */
.letters-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.letter-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid rgba(212, 175, 55, 0.08);
  border-radius: 14px;
  padding: 36px 28px 32px;
  opacity: 0;
  transform: translateY(20px);
  animation: cardIn 0.7s ease forwards;
  overflow: hidden;
}

/* 顶部装饰点 */
.accent-dot {
  position: absolute;
  top: -3px;
  left: 50%;
  transform: translateX(-50%);
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #d4af37;
  box-shadow: 0 0 10px rgba(212, 175, 55, 0.4);
}

/* 正文 */
.letter-body {
  flex: 1;
  min-width: 0;
}

.letter-text {
  color: rgba(232, 224, 208, 0.88);
  font-size: clamp(16px, 4.2vw, 18px);
  line-height: 1.9;
  letter-spacing: 1px;
}

/* ===== 尾句 ===== */
.ending-section {
  margin-top: 48px;
  text-align: center;
  opacity: 0;
  animation: fadeIn 0.8s ease 1.8s forwards;
}

.ending-divider {
  width: 40px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.4), transparent);
  margin: 0 auto 24px;
}

.ending-text {
  color: rgba(232, 224, 208, 0.45);
  font-size: clamp(14px, 3.5vw, 16px);
  letter-spacing: 2px;
  line-height: 1.6;
}

/* ===== 底部导航 ===== */
.message-footer {
  text-align: center;
  margin-top: 40px;
  opacity: 0;
  animation: fadeIn 0.6s ease 2.2s forwards;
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

/* ===== 动画 ===== */
@keyframes cardIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}

/* ===== 横屏适配 ===== */
@media (min-width: 768px) and (orientation: landscape) {
  .message-inner {
    max-width: 520px;
    padding: 36px 40px 60px;
  }

  .letters-container {
    flex-direction: row;
    gap: 16px;
  }

  .letter-card {
    flex: 1;
    padding: 32px 20px 28px;
  }

  .letter-text {
    font-size: 15px;
  }
}
</style>
