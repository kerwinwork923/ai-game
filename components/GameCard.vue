<template>
  <div class="game-card card" @click="$emit('click')">
    <div class="game-header">
      <div class="game-icon">{{ game.icon }}</div>
      <div class="game-info">
        <h3 class="game-title">{{ game.title }}</h3>
        <div class="game-meta">
          <span class="difficulty" :class="game.difficulty.toLowerCase()">
            {{ game.difficulty }}
          </span>
          <span class="players">{{ game.players }}</span>
          <span class="category">{{ game.category }}</span>
        </div>
      </div>
    </div>
    
    <p class="game-description">{{ game.description }}</p>
    
    <div class="game-footer">
      <button class="play-btn">
        <span>開始遊戲</span>
        <div class="btn-glow"></div>
      </button>
    </div>
    
    <!-- 掃描線效果 -->
    <div class="scan-line"></div>
  </div>
</template>

<script setup>
defineProps({
  game: {
    type: Object,
    required: true
  }
})

defineEmits(['click'])
</script>

<style lang="scss" scoped>
.game-card {
  position: relative;
  cursor: pointer;
  overflow: hidden;
  
  &:hover {
    .scan-line {
      animation: scan 1.5s ease-in-out;
    }
    
    .btn-glow {
      opacity: 1;
    }
  }
}

.game-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}

.game-icon {
  font-size: 2.5rem;
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-tertiary);
  border-radius: 12px;
  border: 1px solid var(--border-color);
}

.game-info {
  flex: 1;
}

.game-title {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.game-meta {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  
  span {
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.8rem;
    font-weight: 500;
  }
  
  .difficulty {
    &.簡單 {
      background: rgba(0, 255, 136, 0.2);
      color: var(--accent-color);
      border: 1px solid var(--accent-color);
    }
    
    &.中等 {
      background: rgba(255, 193, 7, 0.2);
      color: #ffc107;
      border: 1px solid #ffc107;
    }
    
    &.困難 {
      background: rgba(255, 0, 0, 0.2);
      color: #ff4444;
      border: 1px solid #ff4444;
    }
  }
  
  .players {
    background: rgba(0, 212, 255, 0.2);
    color: var(--primary-color);
    border: 1px solid var(--primary-color);
  }
  
  .category {
    background: rgba(255, 0, 255, 0.2);
    color: var(--secondary-color);
    border: 1px solid var(--secondary-color);
  }
}

.game-description {
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
}

.game-footer {
  display: flex;
  justify-content: center;
}

.play-btn {
  position: relative;
  background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  color: var(--text-primary);
  font-weight: bold;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: var(--glow-primary);
  }
  
  .btn-glow {
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
    transition: left 0.5s ease;
    opacity: 0;
  }
  
  &:hover .btn-glow {
    left: 100%;
  }
}

.scan-line {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--primary-color), transparent);
  opacity: 0;
}

@keyframes scan {
  0% {
    opacity: 1;
    transform: translateX(-100%);
  }
  50% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: translateX(100%);
  }
}

// 響應式設計
@media (max-width: 768px) {
  .game-header {
    flex-direction: column;
    text-align: center;
  }
  
  .game-meta {
    justify-content: center;
  }
  
  .game-icon {
    width: 50px;
    height: 50px;
    font-size: 2rem;
  }
}
</style> 