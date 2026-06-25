<template>
  <div class="commentary-panel">
    <div class="panel-header">
      <div class="panel-title">
        <div class="dot"></div>
        实时高光解说
      </div>
      <div class="panel-actions">
        <span class="live-tag">LIVE</span>
        <button 
          class="copy-btn" 
          :class="{ copied: copied }"
          @click="copyCommentary"
          v-if="currentData"
        >
          {{ copied ? '✅ 已复制' : '📋 复制解说词' }}
        </button>
        <button class="play-btn" @click="toggleAudio" v-if="currentData">
          {{ isPlaying ? '⏹' : '🔊' }}
        </button>
      </div>
    </div>
    <div class="panel-body">
      <div v-if="currentData" class="commentary-content">
        <div class="commentary-meta">
          <span class="meta-tag meta-player">👤 {{ currentData.player }}</span>
          <span class="meta-tag meta-hero">⚔️ {{ currentData.hero }}</span>
          <span class="meta-tag meta-scene">🎯 {{ currentData.scene }}</span>
          <span class="meta-tag meta-team">🏟️ {{ currentData.team }}</span>
        </div>
        <div class="commentary-text">
          <span 
            v-for="(char, index) in displayedText" 
            :key="index"
            :class="{ highlight: isHighlightWord(char, index) }"
          >{{ char }}</span>
        </div>
        <div class="commentary-info">
          <span>{{ currentData.match }}</span>
          <span>{{ currentData.score }}</span>
          <span>{{ currentData.date }}</span>
        </div>
      </div>
      <div v-else class="placeholder-text">
        <div class="icon">🎮</div>
        <p>点击上方选手卡片，查看 KPL 高光名场面解说</p>
        <p class="hint">或点击「随机高光」按钮，随机播放精彩时刻</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onUnmounted } from 'vue'

const props = defineProps({
  currentData: {
    type: Object,
    default: null
  }
})

const displayedText = ref('')
const copied = ref(false)
const isPlaying = ref(false)
const typingInterval = ref(null)

const highlightWords = ['Triple Kill', 'Quadra Kill', 'Penta Kill', '完美', '极限', '绝境', '高光', 'AI', 'KPL']

const isHighlightWord = (char, index) => {
  const text = props.currentData?.commentary || ''
  for (const word of highlightWords) {
    const startIndex = text.indexOf(word)
    if (startIndex !== -1 && index >= startIndex && index < startIndex + word.length) {
      return true
    }
  }
  return false
}

const typeText = () => {
  if (!props.currentData) return
  
  displayedText.value = ''
  const text = props.currentData.commentary
  let index = 0
  
  if (typingInterval.value) {
    clearInterval(typingInterval.value)
  }
  
  typingInterval.value = setInterval(() => {
    if (index < text.length) {
      displayedText.value += text[index]
      index++
    } else {
      clearInterval(typingInterval.value)
    }
  }, 30)
}

const copyCommentary = async () => {
  if (!props.currentData) return
  
  const text = `【KPL高光解说】选手：${props.currentData.player} | 英雄：${props.currentData.hero} | 名场面：${props.currentData.scene}\n\n${props.currentData.commentary}`
  
  try {
    await navigator.clipboard.writeText(text)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2000)
  } catch (err) {
    console.error('复制失败:', err)
  }
}

const toggleAudio = () => {
  isPlaying.value = !isPlaying.value
}

watch(() => props.currentData, () => {
  typeText()
}, { immediate: true })

onUnmounted(() => {
  if (typingInterval.value) {
    clearInterval(typingInterval.value)
  }
})
</script>

<style scoped>
.commentary-panel {
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 14px;
  overflow: hidden;
  margin-bottom: 40px;
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 24px;
  border-bottom: 1px solid #1a3a6e;
  background: rgba(0,0,0,0.2);
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 15px;
  font-weight: 700;
  color: #e8edf8;
}

.panel-title .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #00d4ff;
  box-shadow: 0 0 8px #00d4ff;
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.8); }
}

.panel-actions {
  display: flex;
  gap: 10px;
  align-items: center;
}

.live-tag {
  font-size: 11px;
  padding: 2px 10px;
  background: #e03040;
  color: #fff;
  border-radius: 4px;
  font-weight: 700;
  letter-spacing: 1px;
}

.copy-btn {
  padding: 6px 16px;
  background: rgba(0,212,255,0.15);
  border: 1px solid #00d4ff;
  border-radius: 6px;
  color: #00d4ff;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
}

.copy-btn:hover {
  background: rgba(0,212,255,0.3);
}

.copy-btn.copied {
  background: rgba(0,200,100,0.2);
  border-color: #00c864;
  color: #00c864;
}

.play-btn {
  padding: 6px 12px;
  background: rgba(240,192,64,0.15);
  border: 1px solid #f0c040;
  border-radius: 6px;
  color: #f0c040;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.play-btn:hover {
  background: rgba(240,192,64,0.3);
}

.panel-body {
  padding: 28px 24px;
  min-height: 260px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.commentary-meta {
  display: flex;
  gap: 10px;
  margin-bottom: 18px;
  flex-wrap: wrap;
}

.meta-tag {
  font-size: 12px;
  padding: 4px 12px;
  border-radius: 20px;
  font-weight: 600;
}

.meta-player { 
  background: rgba(240,192,64,0.15); 
  color: #f0c040; 
  border: 1px solid rgba(240,192,64,0.3); 
}

.meta-hero { 
  background: rgba(0,212,255,0.1); 
  color: #00d4ff; 
  border: 1px solid rgba(0,212,255,0.3); 
}

.meta-scene { 
  background: rgba(200,100,200,0.1); 
  color: #c080e0; 
  border: 1px solid rgba(200,100,200,0.3); 
}

.meta-team { 
  background: rgba(100,200,100,0.1); 
  color: #80d080; 
  border: 1px solid rgba(100,200,100,0.3); 
}

.commentary-text {
  font-size: 17px;
  line-height: 2;
  color: #e8edf8;
  position: relative;
  padding-left: 20px;
  min-height: 120px;
}

.commentary-text::before {
  content: '"';
  position: absolute;
  left: 0;
  top: -8px;
  font-size: 48px;
  color: #00d4ff;
  opacity: 0.3;
  font-family: Georgia, serif;
  line-height: 1;
}

.commentary-text .highlight {
  color: #f0c040;
  font-weight: 700;
}

.commentary-info {
  display: flex;
  gap: 16px;
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #1a3a6e;
  font-size: 12px;
  color: #7a9abf;
}

.placeholder-text {
  text-align: center;
  color: #7a9abf;
}

.placeholder-text .icon {
  font-size: 48px;
  margin-bottom: 14px;
  opacity: 0.4;
}

.placeholder-text p {
  font-size: 15px;
}

.placeholder-text .hint {
  font-size: 13px;
  margin-top: 8px;
  opacity: 0.6;
}
</style>