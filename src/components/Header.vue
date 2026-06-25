<template>
  <header>
    <div class="logo-area">
      <div class="logo-icon">⚔️</div>
      <span class="logo-text">KPL 高光解说助手</span>
    </div>
    <div class="header-badges">
      <span class="header-badge">AI POWERED</span>
      <span class="header-badge gold">王者荣耀职业联赛</span>
      <span class="header-badge version">v2.0</span>
    </div>
  </header>
</template>

<script setup>
</script>

<style scoped>
header {
  position: relative;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 40px;
  background: linear-gradient(180deg, rgba(6,13,31,0.98) 0%, rgba(6,13,31,0.7) 100%);
  border-bottom: 1px solid #1a3a6e;
  backdrop-filter: blur(10px);
}

.logo-area {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  width: 38px;
  height: 38px;
  background: linear-gradient(135deg, #1e5fcf, #00d4ff);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  box-shadow: 0 0 14px rgba(0,212,255,0.5);
}

.logo-text {
  font-size: 18px;
  font-weight: 700;
  background: linear-gradient(90deg, #00d4ff, #f0c040);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 1px;
}

.header-badges {
  display: flex;
  gap: 10px;
  align-items: center;
  flex-wrap: wrap;
}

.header-badge {
  font-size: 12px;
  padding: 3px 10px;
  border: 1px solid #1e5fcf;
  border-radius: 20px;
  color: #00d4ff;
  background: rgba(30,95,207,0.15);
}

.header-badge.gold {
  color: #f0c040;
  border-color: rgba(240,192,64,0.5);
}

.header-badge.version {
  color: #00c864;
  border-color: rgba(0,200,100,0.5);
  background: rgba(0,200,100,0.1);
}

@media (max-width: 600px) {
  header {
    padding: 12px 16px;
  }
  
  .logo-text {
    font-size: 14px;
  }
  
  .header-badges {
    gap: 6px;
  }
  
  .header-badge {
    font-size: 10px;
    padding: 2px 8px;
  }
}
</style>