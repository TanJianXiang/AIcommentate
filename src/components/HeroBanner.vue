<template>
  <section class="hero-banner">
    <div class="hero-tag">✦ KPL · ESPORTS · AI COMMENTARY ✦</div>
    <h1 class="hero-title">
      <span class="line1">王者荣耀职业联赛</span>
      <span class="line2">高光解说智能生成系统</span>
    </h1>
    <p class="hero-desc">精选 KPL 顶级赛事名场面 · 由 AI 生成热血解说词 · 致敬每一位职业选手</p>
    <div class="ai-badge">
      由腾讯系AI工具驱动：
      <span class="badge-cb">CodeBuddy</span>
      <span class="badge-ty">腾讯元宝</span>
      <span class="badge-yq">腾讯元器</span>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero-banner {
  position: relative;
  z-index: 5;
  text-align: center;
  padding: 60px 20px 40px;
  background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(30,95,207,0.22) 0%, transparent 70%);
}

.hero-banner::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 0;
  transform: translateX(-50%);
  width: 300px;
  height: 2px;
  background: linear-gradient(90deg, transparent, #00d4ff, transparent);
}

.hero-tag {
  display: inline-block;
  font-size: 11px;
  letter-spacing: 3px;
  color: #00d4ff;
  background: rgba(0,212,255,0.1);
  border: 1px solid rgba(0,212,255,0.3);
  padding: 4px 16px;
  border-radius: 20px;
  margin-bottom: 18px;
  text-transform: uppercase;
}

.hero-title {
  font-size: clamp(28px, 5vw, 52px);
  font-weight: 900;
  line-height: 1.15;
  margin-bottom: 12px;
}

.hero-title .line1 {
  display: block;
  color: #e8edf8;
  text-shadow: 0 0 30px rgba(255,255,255,0.2);
}

.hero-title .line2 {
  display: block;
  background: linear-gradient(90deg, #f0c040, #00d4ff, #f0c040);
  background-size: 200% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shimmer 3s linear infinite;
}

@keyframes shimmer {
  0% { background-position: 0% center; }
  100% { background-position: 200% center; }
}

.hero-desc {
  color: #7a9abf;
  font-size: 15px;
  margin-bottom: 10px;
}

.ai-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-top: 14px;
  font-size: 12px;
  color: #7a9abf;
  flex-wrap: wrap;
  justify-content: center;
}

.ai-badge span {
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-weight: 700;
}

.badge-cb { 
  background: rgba(0,212,255,0.15); 
  color: #00d4ff; 
  border: 1px solid #00a8cc; 
}

.badge-ty { 
  background: rgba(240,192,64,0.15); 
  color: #f0c040; 
  border: 1px solid rgba(240,192,64,0.4); 
}

.badge-yq { 
  background: rgba(0,200,100,0.1); 
  color: #00c864; 
  border: 1px solid #00c864; 
}

@media (max-width: 600px) {
  .hero-banner {
    padding: 40px 16px 30px;
  }
  
  .hero-title {
    font-size: clamp(22px, 5vw, 36px);
  }
  
  .hero-desc {
    font-size: 13px;
  }
}
</style>