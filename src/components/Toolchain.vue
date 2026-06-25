<template>
  <div class="toolchain">
    <div class="toolchain-title">✦ 腾讯系AI工具链 · 创作过程 ✦</div>
    <div class="timeline">
      <div class="timeline-item" v-for="(tool, index) in tools" :key="index">
        <div class="tl-dot" :class="`tl-dot-${index + 1}`">{{ tool.icon }}</div>
        <div class="tl-tool">{{ tool.name }}</div>
        <div class="tl-desc">{{ tool.desc }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
const tools = [
  { icon: '🤖', name: '腾讯元宝', desc: '内容策划<br/>解说词文案生成' },
  { icon: '🎨', name: '腾讯元器', desc: '多模态素材<br/>AI图像生成' },
  { icon: '💻', name: 'CodeBuddy', desc: '代码辅助<br/>交互界面搭建' },
  { icon: '🏆', name: '腾讯开悟', desc: '赛题平台<br/>作品提交发布' }
]
</script>

<style scoped>
.toolchain {
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 14px;
  padding: 28px 28px;
  margin-bottom: 40px;
}

.toolchain-title {
  font-size: 14px;
  font-weight: 700;
  color: #f0c040;
  letter-spacing: 2px;
  margin-bottom: 24px;
}

.timeline {
  display: flex;
  gap: 0;
  position: relative;
}

.timeline::before {
  content: '';
  position: absolute;
  top: 22px;
  left: 22px;
  right: 22px;
  height: 2px;
  background: linear-gradient(90deg, #1e5fcf, #00d4ff, #f0c040);
}

.timeline-item {
  flex: 1;
  text-align: center;
  position: relative;
}

.tl-dot {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  margin: 0 auto 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  position: relative;
  z-index: 1;
  border: 2px solid;
}

.tl-dot-1 { background: rgba(30,95,207,0.3); border-color: #1e5fcf; }
.tl-dot-2 { background: rgba(0,212,255,0.2); border-color: #00d4ff; }
.tl-dot-3 { background: rgba(0,150,80,0.2); border-color: #00c864; }
.tl-dot-4 { background: rgba(240,192,64,0.2); border-color: #f0c040; }

.tl-tool {
  font-size: 11px;
  font-weight: 700;
  color: #00d4ff;
  margin-bottom: 4px;
}

.tl-desc {
  font-size: 11px;
  color: #7a9abf;
  line-height: 1.4;
}

@media (max-width: 600px) {
  .timeline {
    flex-direction: column;
    gap: 16px;
  }
  
  .timeline::before {
    display: none;
  }
}
</style>