<template>
  <div class="app">
    <Starfield />
    
    <Header />
    
    <HeroBanner />
    
    <main class="main-container">
      <StatsRow :stats="stats" />
      
      <FilterBar 
        :searchQuery="searchQuery"
        :roles="HERO_ROLES"
        @search="handleSearch"
        @random="handleRandom"
        @showAll="handleShowAll"
        @filterRole="handleFilterRole"
      />
      
      <div class="section-title">选择选手 · 查看高光解说</div>
      <div class="player-grid">
        <PlayerCard 
          v-for="player in filteredPlayers" 
          :key="player.id"
          :player="player"
          :isActive="currentPlayer?.id === player.id"
          @select="handleSelectPlayer"
        />
      </div>
      
      <CommentaryPanel :currentData="currentPlayer" />
      
      <div class="action-row">
        <button class="btn btn-primary" @click="toggleAutoPlay">
          {{ isAutoPlaying ? '⏹ 停止轮播' : '▶ 自动轮播解说' }}
        </button>
        <button class="btn btn-gold" @click="showAbout">💡 关于本作品</button>
      </div>
      
      <Toolchain />
    </main>
    
    <footer>
      <p>© 2026 KPL 赛事高光解说助手 v2.0 · 服务外包创新创意大赛 D04 赛道参赛作品</p>
      <p>王者荣耀 / KPL 相关内容版权归腾讯公司所有 · 本作品仅用于比赛创意展示</p>
    </footer>
    
    <div class="modal-overlay" :class="{ show: showModal }" @click="closeModal">
      <div class="modal-box" @click.stop>
        <span class="modal-close" @click="closeModal">✕</span>
        <h3>🏆 关于本作品</h3>
        <p><strong>项目名称：</strong>KPL 赛事高光解说助手 v2.0</p>
        <p><strong>赛题：</strong>服务外包创新创意大赛 D04 赛道 · 腾讯开悟：电竞多模态内容创作</p>
        <p><strong>创意核心：</strong>利用腾讯系 AI 工具，将 KPL 职业联赛的精彩名场面转化为生动的 AI 解说词，让每位玩家都能重温那些热血瞬间。</p>
        <p><strong>技术工具链：</strong></p>
        <p>• 腾讯元宝 —— 解说词内容策划与文案生成<br/>
           • 腾讯元器（混元模型）—— 多模态素材与创意图像<br/>
           • CodeBuddy —— AI 辅助编程，快速搭建交互界面<br/>
           • 腾讯开悟平台 —— 赛题发布与作品提交</p>
        <p><strong>2.0 版本新增功能：</strong></p>
        <p>• Vue 3 组件化重构<br/>
           • 位置筛选功能<br/>
           • 比赛信息展示（日期、对阵、比分）<br/>
           • 打字机效果逐字显示<br/>
           • 语音播放按钮（预留）</p>
        <p><strong>使用说明：</strong>点击选手卡片 → 查看 KPL 高光解说词 → 支持复制、随机播放、自动轮播。</p>
        <button class="copy-btn" @click="closeModal">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'
import Starfield from './components/Starfield.vue'
import Header from './components/Header.vue'
import HeroBanner from './components/HeroBanner.vue'
import StatsRow from './components/StatsRow.vue'
import FilterBar from './components/FilterBar.vue'
import PlayerCard from './components/PlayerCard.vue'
import CommentaryPanel from './components/CommentaryPanel.vue'
import Toolchain from './components/Toolchain.vue'
import { KPL_DATA, HERO_ROLES } from './data/kplData.js'

const searchQuery = ref('')
const selectedRole = ref('')
const currentPlayer = ref(null)
const isAutoPlaying = ref(false)
const showModal = ref(false)
const autoPlayTimer = ref(null)
const autoPlayIndex = ref(0)

const filteredPlayers = computed(() => {
  let result = [...KPL_DATA]
  
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(p => 
      p.player.includes(query) || 
      p.hero.includes(query) || 
      p.role.includes(query) || 
      p.scene.includes(query) ||
      p.team.includes(query)
    )
  }
  
  if (selectedRole.value) {
    result = result.filter(p => p.role === selectedRole.value)
  }
  
  return result
})

const stats = computed(() => {
  const heroes = new Set(KPL_DATA.map(p => p.hero)).size
  const teams = new Set(KPL_DATA.map(p => p.team)).size
  
  return {
    players: KPL_DATA.length,
    commentaries: KPL_DATA.length,
    heroes: heroes,
    teams: teams
  }
})

const handleSearch = (query) => {
  searchQuery.value = query
}

const handleFilterRole = (role) => {
  selectedRole.value = role
}

const handleShowAll = () => {
  searchQuery.value = ''
  selectedRole.value = ''
}

const handleRandom = () => {
  const pool = filteredPlayers.value.length > 0 ? filteredPlayers.value : KPL_DATA
  const pick = pool[Math.floor(Math.random() * pool.length)]
  handleSelectPlayer(pick)
}

const handleSelectPlayer = (player) => {
  currentPlayer.value = player
}

const toggleAutoPlay = () => {
  if (isAutoPlaying.value) {
    clearInterval(autoPlayTimer.value)
    isAutoPlaying.value = false
  } else {
    isAutoPlaying.value = true
    autoPlayTimer.value = setInterval(() => {
      autoPlayIndex.value = (autoPlayIndex.value + 1) % KPL_DATA.length
      handleSelectPlayer(KPL_DATA[autoPlayIndex.value])
    }, 5000)
  }
}

const showAbout = () => {
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
}

onUnmounted(() => {
  if (autoPlayTimer.value) {
    clearInterval(autoPlayTimer.value)
  }
})
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #060d1f;
  color: #e8edf8;
  font-family: 'Microsoft YaHei', 'PingFang SC', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

.app {
  position: relative;
  min-height: 100vh;
}

.main-container {
  position: relative;
  z-index: 5;
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 24px 60px;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 13px;
  letter-spacing: 2px;
  color: #7a9abf;
  text-transform: uppercase;
  margin-bottom: 20px;
}

.section-title::before {
  content: '';
  width: 3px;
  height: 16px;
  background: #00d4ff;
  border-radius: 2px;
}

.player-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 14px;
  margin-bottom: 40px;
}

.action-row {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  margin-bottom: 40px;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 13px 28px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
  letter-spacing: 0.5px;
}

.btn-primary {
  background: linear-gradient(135deg, #1e5fcf, #0a9fd8);
  color: #fff;
  box-shadow: 0 4px 20px rgba(30,95,207,0.5);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(30,95,207,0.7);
}

.btn-gold {
  background: linear-gradient(135deg, #c89820, #f0c040);
  color: #060d1f;
  box-shadow: 0 4px 20px rgba(240,192,64,0.4);
}

.btn-gold:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(240,192,64,0.6);
}

footer {
  position: relative;
  z-index: 5;
  text-align: center;
  padding: 24px;
  border-top: 1px solid #1a3a6e;
  font-size: 12px;
  color: #7a9abf;
}

footer a { 
  color: #00d4ff; 
  text-decoration: none; 
}

.modal-overlay {
  display: none;
  position: fixed;
  top: 0; 
  left: 0; 
  right: 0; 
  bottom: 0;
  background: rgba(0,0,0,0.7);
  z-index: 100;
  backdrop-filter: blur(4px);
  align-items: center;
  justify-content: center;
}

.modal-overlay.show { 
  display: flex; 
}

.modal-box {
  background: #0a1830;
  border: 1px solid #1a3a6e;
  border-radius: 16px;
  padding: 32px;
  max-width: 560px;
  width: 90%;
  position: relative;
  max-height: 80vh;
  overflow-y: auto;
}

.modal-box h3 {
  font-size: 18px;
  margin-bottom: 14px;
  color: #f0c040;
}

.modal-box p {
  font-size: 14px;
  line-height: 1.8;
  color: #7a9abf;
  margin-bottom: 12px;
}

.modal-close {
  position: absolute;
  top: 16px; 
  right: 20px;
  font-size: 20px;
  cursor: pointer;
  color: #7a9abf;
  transition: color 0.2s;
}

.modal-close:hover { 
  color: #e8edf8; 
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
  margin-top: 8px;
}

.copy-btn:hover { 
  background: rgba(0,212,255,0.3); 
}

@media (max-width: 600px) {
  .main-container { 
    padding: 0 14px 40px; 
  }
}
</style>