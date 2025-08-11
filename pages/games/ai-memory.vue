<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🧠 AI記憶挑戰</h1>
        <div class="game-stats">
          <span class="stat">等級: {{ level }}</span>
          <span class="stat">分數: {{ score }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🧠 AI記憶挑戰</h2>
            <p>🤖 AI會記住你點擊的順序，你能記住AI的順序嗎？</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>AI會點亮一些格子</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>記住AI點擊的順序</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>按照相同順序點擊</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>挑戰更高難度！</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我的記憶力超強的！你能跟上我的節奏嗎？"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始挑戰</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="status-item">
                <span class="label">等級:</span>
                <span class="value">{{ level }}</span>
              </div>
              <div class="status-item">
                <span class="label">分數:</span>
                <span class="value">{{ score }}</span>
              </div>
              <div class="status-item">
                <span class="label">序列長度:</span>
                <span class="value">{{ sequence.length }}</span>
              </div>
            </div>
            
            <div class="game-phase">
              <div v-if="phase === 'ai'" class="phase-indicator ai-phase">
                <span>🤖 AI正在演示...</span>
              </div>
              <div v-else-if="phase === 'player'" class="phase-indicator player-phase">
                <span>👤 輪到你了！</span>
              </div>
              <div v-else-if="phase === 'result'" class="phase-indicator result-phase">
                <span>{{ gameResult }}</span>
              </div>
            </div>
          </div>

          <!-- 記憶網格 -->
          <div class="memory-grid card">
            <div class="grid-container">
              <div 
                v-for="(cell, index) in gridCells" 
                :key="index"
                class="grid-cell"
                :class="{
                  'active': cell.active,
                  'highlight': cell.highlight,
                  'correct': cell.correct,
                  'wrong': cell.wrong
                }"
                @click="handleCellClick(index)"
              >
                <span class="cell-number">{{ index + 1 }}</span>
              </div>
            </div>
          </div>

          <!-- 控制按鈕 -->
          <div class="game-controls card">
            <button 
              class="btn restart-btn" 
              @click="restartGame"
              v-if="phase === 'result'"
            >
              🔄 再玩一次
            </button>
            <button 
              class="btn next-btn" 
              @click="nextLevel"
              v-if="phase === 'result' && gameWon"
            >
              ⬆️ 下一關
            </button>
          </div>
        </div>

        <!-- 遊戲結果 -->
        <div class="game-result" v-if="gameEnded">
          <div class="result-card card">
            <h2>🎉 遊戲結束！</h2>
            <div class="result-stats">
              <p>🏆 最終等級: <strong>{{ level }}</strong></p>
              <p>🎯 最終分數: <strong>{{ score }}</strong></p>
              <p>🧠 記憶力評級: <strong>{{ memoryRating }}</strong></p>
            </div>
            
            <div class="ai-feedback">
              <h3>🤖 AI的評價</h3>
              <p>{{ aiFeedback }}</p>
            </div>
            
            <div class="result-actions">
              <button class="btn" @click="playAgain">🎮 再玩一次</button>
              <NuxtLink to="/" class="btn btn-secondary">🏠 返回首頁</NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameEnded = ref(false)
const gameWon = ref(false)
const level = ref(1)
const score = ref(0)
const phase = ref('ai') // 'ai', 'player', 'result'
const sequence = ref([])
const playerSequence = ref([])
const currentIndex = ref(0)
const gridCells = ref([])

// 初始化網格
const initGrid = () => {
  gridCells.value = Array(9).fill(null).map(() => ({
    active: false,
    highlight: false,
    correct: false,
    wrong: false
  }))
}

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  gameEnded.value = false
  level.value = 1
  score.value = 0
  initGrid()
  generateSequence()
}

// 生成序列
const generateSequence = () => {
  const length = Math.min(3 + level.value, 9)
  sequence.value = []
  
  for (let i = 0; i < length; i++) {
    sequence.value.push(Math.floor(Math.random() * 9))
  }
  
  playerSequence.value = []
  currentIndex.value = 0
  phase.value = 'ai'
  
  // AI演示序列
  showSequence()
}

// 顯示序列
const showSequence = async () => {
  for (let i = 0; i < sequence.value.length; i++) {
    const cellIndex = sequence.value[i]
    
    // 點亮格子
    gridCells.value[cellIndex].active = true
    await new Promise(resolve => setTimeout(resolve, 800))
    
    // 熄滅格子
    gridCells.value[cellIndex].active = false
    await new Promise(resolve => setTimeout(resolve, 200))
  }
  
  // 輪到玩家
  phase.value = 'player'
}

// 處理格子點擊
const handleCellClick = (index) => {
  if (phase.value !== 'player') return
  
  // 檢查是否正確
  const isCorrect = index === sequence.value[currentIndex.value]
  
  if (isCorrect) {
    // 正確
    gridCells.value[index].correct = true
    playerSequence.value.push(index)
    currentIndex.value++
    
    // 檢查是否完成
    if (currentIndex.value >= sequence.value.length) {
      // 完成當前等級
      score.value += level.value * 10
      gameWon.value = true
      phase.value = 'result'
      gameResult.value = '🎉 太棒了！你記住了！'
    }
  } else {
    // 錯誤
    gridCells.value[index].wrong = true
    gameWon.value = false
    phase.value = 'result'
    gameResult.value = '❌ 哎呀，記錯了！'
    
    // 顯示正確答案
    setTimeout(() => {
      showCorrectAnswer()
    }, 1000)
  }
  
  // 清除效果
  setTimeout(() => {
    gridCells.value[index].correct = false
    gridCells.value[index].wrong = false
  }, 500)
}

// 顯示正確答案
const showCorrectAnswer = async () => {
  for (let i = 0; i < sequence.value.length; i++) {
    const cellIndex = sequence.value[i]
    gridCells.value[cellIndex].highlight = true
    await new Promise(resolve => setTimeout(resolve, 300))
    gridCells.value[cellIndex].highlight = false
    await new Promise(resolve => setTimeout(resolve, 200))
  }
}

// 下一關
const nextLevel = () => {
  level.value++
  generateSequence()
}

// 重新開始
const restartGame = () => {
  level.value = 1
  score.value = 0
  generateSequence()
}

// 再玩一次
const playAgain = () => {
  gameStarted.value = false
  gameEnded.value = false
}

// 遊戲結果文字
const gameResult = ref('')

// 記憶力評級
const memoryRating = computed(() => {
  if (level.value >= 8) return '🧠 記憶大師'
  if (level.value >= 6) return '🎯 記憶高手'
  if (level.value >= 4) return '👍 記憶不錯'
  if (level.value >= 2) return '😊 記憶一般'
  return '🤔 需要練習'
})

// AI評價
const aiFeedback = computed(() => {
  if (level.value >= 8) {
    return '哇！你的記憶力簡直太厲害了！連我都佩服你！🧠✨'
  } else if (level.value >= 6) {
    return '不錯哦！你的記憶力真的很棒，繼續加油！🎯💪'
  } else if (level.value >= 4) {
    return '還行啦！多練習一下會更厲害的！👍😊'
  } else if (level.value >= 2) {
    return '嗯...還需要多練習哦！我相信你可以的！💪'
  } else {
    return '沒關係！第一次玩都是這樣的，多玩幾次就會變厲害的！🤗'
  }
})

// 監聽遊戲結束
const checkGameEnd = () => {
  if (level.value > 10) {
    gameEnded.value = true
  }
}

// 監聽等級變化
watch(level, checkGameEnd)

onMounted(() => {
  initGrid()
})
</script>

<style lang="scss" scoped>
.game-page {
  min-height: 100vh;
  background: var(--bg-primary);
}

// 遊戲導航
.game-nav {
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-color);
  padding: 1rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
  
  .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
}

.back-btn {
  color: var(--primary-color);
  text-decoration: none;
  font-weight: bold;
  transition: color 0.3s ease;
  
  &:hover {
    color: var(--accent-color);
  }
}

.game-title {
  color: var(--text-primary);
  font-size: 1.5rem;
}

.game-stats {
  display: flex;
  gap: 1rem;
  
  .stat {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

// 遊戲容器
.game-container {
  padding: 2rem 0;
}

// 遊戲說明
.game-intro {
  max-width: 600px;
  margin: 0 auto;
  
  .intro-card {
    text-align: center;
    
    h2 {
      color: var(--primary-color);
      margin-bottom: 1rem;
      font-size: 2rem;
    }
    
    p {
      color: var(--text-secondary);
      margin-bottom: 1.5rem;
      font-size: 1.1rem;
    }
  }
  
  .fun-instructions {
    margin-bottom: 2rem;
    
    .instruction-item {
      display: flex;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1rem;
      padding: 1rem;
      background: var(--bg-tertiary);
      border-radius: 8px;
      border-left: 3px solid var(--accent-color);
      
      .step {
        font-size: 1.5rem;
        min-width: 40px;
      }
      
      span:last-child {
        color: var(--text-secondary);
        font-size: 1rem;
      }
    }
  }
  
  .ai-message {
    margin-bottom: 2rem;
    padding: 1rem;
    background: linear-gradient(45deg, rgba(0, 212, 255, 0.1), rgba(255, 0, 255, 0.1));
    border-radius: 8px;
    border: 1px solid var(--primary-color);
    
    p {
      color: var(--primary-color);
      font-weight: bold;
      margin: 0;
    }
  }
}

// 遊戲進行中
.game-play {
  max-width: 800px;
  margin: 0 auto;
}

// 遊戲狀態
.game-status {
  margin-bottom: 2rem;
}

.status-info {
  display: flex;
  justify-content: space-around;
  margin-bottom: 1rem;
  
  .status-item {
    text-align: center;
    
    .label {
      color: var(--text-secondary);
      font-size: 0.9rem;
      display: block;
    }
    
    .value {
      color: var(--primary-color);
      font-size: 1.5rem;
      font-weight: bold;
    }
  }
}

.game-phase {
  text-align: center;
  
  .phase-indicator {
    padding: 1rem;
    border-radius: 8px;
    font-weight: bold;
    
    &.ai-phase {
      background: rgba(0, 212, 255, 0.1);
      color: var(--primary-color);
      border: 1px solid var(--primary-color);
    }
    
    &.player-phase {
      background: rgba(0, 255, 136, 0.1);
      color: var(--accent-color);
      border: 1px solid var(--accent-color);
    }
    
    &.result-phase {
      background: rgba(255, 0, 255, 0.1);
      color: var(--secondary-color);
      border: 1px solid var(--secondary-color);
    }
  }
}

// 記憶網格
.memory-grid {
  margin-bottom: 2rem;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  max-width: 400px;
  margin: 0 auto;
}

.grid-cell {
  aspect-ratio: 1;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  
  &:hover {
    border-color: var(--primary-color);
    transform: scale(1.05);
  }
  
  &.active {
    background: var(--primary-color);
    border-color: var(--primary-color);
    box-shadow: var(--glow-primary);
    transform: scale(1.1);
  }
  
  &.highlight {
    background: var(--accent-color);
    border-color: var(--accent-color);
    box-shadow: var(--glow-accent);
    animation: pulse 0.5s ease-in-out;
  }
  
  &.correct {
    background: var(--accent-color);
    border-color: var(--accent-color);
    box-shadow: var(--glow-accent);
  }
  
  &.wrong {
    background: #ff4444;
    border-color: #ff4444;
    box-shadow: 0 0 20px rgba(255, 68, 68, 0.5);
  }
  
  .cell-number {
    color: var(--text-primary);
    font-size: 1.5rem;
    font-weight: bold;
  }
}

// 控制按鈕
.game-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  
  .restart-btn {
    background: var(--secondary-color);
  }
  
  .next-btn {
    background: var(--accent-color);
  }
}

// 遊戲結果
.game-result {
  max-width: 600px;
  margin: 0 auto;
  
  .result-card {
    text-align: center;
    
    h2 {
      color: var(--accent-color);
      margin-bottom: 2rem;
    }
  }
}

.result-stats {
  margin-bottom: 2rem;
  
  p {
    color: var(--text-secondary);
    margin-bottom: 0.5rem;
    
    strong {
      color: var(--primary-color);
      font-size: 1.2rem;
    }
  }
}

.ai-feedback {
  margin-bottom: 2rem;
  
  h3 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
  
  p {
    color: var(--text-secondary);
    line-height: 1.6;
  }
}

.result-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  
  .btn-secondary {
    background: transparent;
    border: 2px solid var(--primary-color);
    
    &:hover {
      background: var(--primary-color);
    }
  }
}

// 響應式設計
@media (max-width: 768px) {
  .game-nav .container {
    flex-direction: column;
    gap: 1rem;
  }
  
  .status-info {
    flex-direction: column;
    gap: 1rem;
  }
  
  .grid-container {
    gap: 0.5rem;
  }
  
  .result-actions {
    flex-direction: column;
  }
}
</style> 