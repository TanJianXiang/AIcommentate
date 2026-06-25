<template>
  <div class="stats-row">
    <div class="stat-card">
      <div class="stat-num">{{ stats.players }}</div>
      <div class="stat-label">KPL 顶级选手</div>
    </div>
    <div class="stat-card">
      <div class="stat-num">{{ stats.commentaries }}</div>
      <div class="stat-label">名场面解说</div>
    </div>
    <div class="stat-card">
      <div class="stat-num">{{ stats.heroes }}</div>
      <div class="stat-label">英雄登场</div>
    </div>
    <div class="stat-card">
      <div class="stat-num">{{ stats.teams }}</div>
      <div class="stat-label">参赛战队</div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  stats: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.stats-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 14px;
  margin-bottom: 40px;
}

.stat-card {
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 10px;
  padding: 18px 20px;
  text-align: center;
  transition: border-color 0.2s;
}

.stat-card:hover { 
  border-color: #1e5fcf; 
}

.stat-num {
  font-size: 32px;
  font-weight: 900;
  background: linear-gradient(90deg, #00d4ff, #f0c040);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  line-height: 1;
  margin-bottom: 6px;
}

.stat-label {
  font-size: 12px;
  color: #7a9abf;
  letter-spacing: 1px;
}
</style>