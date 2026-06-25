<template>
  <div 
    class="player-card" 
    :class="{ active: isActive }"
    @click="$emit('select', player)"
  >
    <div class="card-avatar" :style="{ background: avatarGradient }">
      {{ player.avatar }}
    </div>
    <div class="card-player">{{ player.player }}</div>
    <div class="card-hero">⚔️ {{ player.hero }} · {{ player.role }}</div>
    <div class="card-scene">{{ player.scene }}</div>
    <div class="card-team">{{ player.team }}</div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  player: {
    type: Object,
    required: true
  },
  isActive: {
    type: Boolean,
    default: false
  }
})

defineEmits(['select'])

const avatarGradient = computed(() => {
  return `linear-gradient(135deg, ${props.player.color}88, ${props.player.color}44)`
})
</script>

<style scoped>
.player-card {
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 10px;
  padding: 16px 14px;
  cursor: pointer;
  transition: all 0.25s ease;
  position: relative;
  overflow: hidden;
}

.player-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, #1e5fcf, #00d4ff);
  opacity: 0;
  transition: opacity 0.25s;
}

.player-card:hover,
.player-card.active {
  border-color: #00d4ff;
  box-shadow: 0 0 20px rgba(0,212,255,0.2), inset 0 0 20px rgba(0,212,255,0.04);
  transform: translateY(-2px);
}

.player-card:hover::before,
.player-card.active::before {
  opacity: 1;
}

.player-card.active {
  background: linear-gradient(135deg, rgba(0,100,180,0.3), rgba(0,212,255,0.08));
}

.card-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  font-weight: 900;
  color: #fff;
  box-shadow: 0 4px 12px rgba(0,100,200,0.4);
}

.card-player {
  font-size: 16px;
  font-weight: 700;
  color: #e8edf8;
  margin-bottom: 4px;
}

.card-hero {
  font-size: 12px;
  color: #00d4ff;
  margin-bottom: 6px;
}

.card-scene {
  font-size: 11px;
  color: #7a9abf;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-bottom: 8px;
}

.card-team {
  font-size: 10px;
  color: #f0c040;
  background: rgba(240,192,64,0.1);
  padding: 2px 6px;
  border-radius: 4px;
  display: inline-block;
}
</style>