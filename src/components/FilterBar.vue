<template>
  <div class="filter-bar">
    <input 
      class="search-input" 
      type="text" 
      :value="searchQuery"
      @input="$emit('search', $event.target.value)"
      placeholder="🔍 搜索选手、英雄、位置..."
    />
    <button class="btn btn-gold" @click="$emit('random')">🎲 随机高光</button>
    <button class="btn btn-outline" @click="$emit('showAll')">📋 全部选手</button>
    <select class="role-select" @change="$emit('filterRole', $event.target.value)">
      <option value="">全部位置</option>
      <option v-for="role in roles" :key="role" :value="role">{{ role }}</option>
    </select>
  </div>
</template>

<script setup>
defineProps({
  searchQuery: {
    type: String,
    default: ''
  },
  roles: {
    type: Array,
    default: () => []
  }
})

defineEmits(['search', 'random', 'showAll', 'filterRole'])
</script>

<style scoped>
.filter-bar {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
  padding: 10px 16px;
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 8px;
  color: #e8edf8;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

.search-input:focus {
  border-color: #00d4ff;
  box-shadow: 0 0 10px rgba(0,212,255,0.15);
}

.search-input::placeholder { 
  color: #7a9abf; 
}

.role-select {
  padding: 10px 16px;
  background: #0d2040;
  border: 1px solid #1a3a6e;
  border-radius: 8px;
  color: #e8edf8;
  font-size: 14px;
  outline: none;
  cursor: pointer;
  transition: border-color 0.2s;
}

.role-select:focus {
  border-color: #00d4ff;
}

.role-select option {
  background: #0d2040;
  color: #e8edf8;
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

.btn-outline {
  background: transparent;
  color: #00d4ff;
  border: 1px solid #00d4ff;
}

.btn-outline:hover {
  background: rgba(0,212,255,0.1);
  transform: translateY(-2px);
}
</style>