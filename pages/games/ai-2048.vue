<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🎯 AI 2048</h1>
        <div class="game-stats">
          <span class="stat">分數: {{ score }}</span>
          <span class="stat">最高: {{ bestScore }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🎯 AI 2048</h2>
            <p>🤖 經典的2048遊戲！滑動方塊，合併相同數字，達到2048！</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>使用方向鍵或滑動</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>合併相同數字</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>達到2048獲勝</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>挑戰更高分數</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "準備好挑戰你的邏輯思維了嗎？讓我們開始2048之旅！"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始遊戲</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="score-info">
                <div class="score-item">
                  <span class="score-label">分數</span>
                  <span class="score-value">{{ score }}</span>
                </div>
                <div class="score-item">
                  <span class="score-label">最高分</span>
                  <span class="score-value">{{ bestScore }}</span>
                </div>
              </div>
              
              <div class="game-controls">
                <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
                <button class="btn undo-btn" @click="undoMove" :disabled="!canUndo">↶ 悔棋</button>
              </div>
            </div>
          </div>

          <!-- 遊戲區域 -->
          <div class="game-area">
            <!-- 2048遊戲板 -->
            <div class="game-board card">
              <div class="board-header">
                <h3>🎯 2048</h3>
                <div class="target-info">
                  <span>目標: 2048</span>
                  <span>當前最大: {{ maxTile }}</span>
                </div>
              </div>
              
              <div class="board-container">
                <div class="board-grid">
                  <div 
                    v-for="(tile, index) in board" 
                    :key="index"
                    class="tile"
                    :class="[
                      `tile-${tile.value}`,
                      { 'tile-new': tile.isNew, 'tile-merged': tile.isMerged }
                    ]"
                    :style="getTileStyle(index)"
                  >
                    <span class="tile-value">{{ tile.value || '' }}</span>
                  </div>
                </div>
                
                <!-- 遊戲結束遮罩 -->
                <div class="game-overlay" v-if="gameOver">
                  <div class="game-result">
                    <h2>{{ gameResult.title }}</h2>
                    <p>{{ gameResult.message }}</p>
                    <div class="result-actions">
                      <button class="btn" @click="restartGame">🔄 再來一局</button>
                      <button class="btn btn-secondary" @click="newGame">🎮 新遊戲</button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- 遊戲信息 -->
            <div class="game-info card">
              <h3>📊 遊戲信息</h3>
              <div class="info-grid">
                <div class="info-item">
                  <span class="info-label">移動次數</span>
                  <span class="info-value">{{ moveCount }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">遊戲時間</span>
                  <span class="info-value">{{ gameTime }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">空位數量</span>
                  <span class="info-value">{{ emptyCells }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">最大方塊</span>
                  <span class="info-value">{{ maxTile }}</span>
                </div>
              </div>
              
              <!-- 操作說明 -->
              <div class="controls-info">
                <h4>🎮 操作說明</h4>
                <div class="controls-list">
                  <div class="control-item">
                    <span class="control-key">↑</span>
                    <span class="control-desc">向上滑動</span>
                  </div>
                  <div class="control-item">
                    <span class="control-key">↓</span>
                    <span class="control-desc">向下滑動</span>
                  </div>
                  <div class="control-item">
                    <span class="control-key">←</span>
                    <span class="control-desc">向左滑動</span>
                  </div>
                  <div class="control-item">
                    <span class="control-key">→</span>
                    <span class="control-desc">向右滑動</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameOver = ref(false)
const score = ref(0)
const bestScore = ref(0)
const moveCount = ref(0)
const gameTime = ref('00:00')
const canUndo = ref(false)

// 遊戲板
const board = ref([])
const boardHistory = ref([])
const startTime = ref(null)
const gameTimer = ref(null)

// 遊戲結果
const gameResult = ref({
  title: '',
  message: ''
})

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  initBoard()
  startTimer()
}

// 初始化遊戲板
const initBoard = () => {
  // 創建4x4的空遊戲板
  board.value = Array(16).fill().map(() => ({ value: 0, isNew: false, isMerged: false }))
  
  // 添加兩個初始方塊
  addRandomTile()
  addRandomTile()
  
  // 重置遊戲狀態
  score.value = 0
  moveCount.value = 0
  gameOver.value = false
  boardHistory.value = []
  canUndo.value = false
}

// 添加隨機方塊
const addRandomTile = () => {
  const emptyCells = board.value.filter(tile => tile.value === 0)
  if (emptyCells.length === 0) return
  
  const randomCell = emptyCells[Math.floor(Math.random() * emptyCells.length)]
  const randomIndex = board.value.indexOf(randomCell)
  
  // 90%機率生成2，10%機率生成4
  const value = Math.random() < 0.9 ? 2 : 4
  
  board.value[randomIndex] = {
    value: value,
    isNew: true,
    isMerged: false
  }
}

// 獲取方塊樣式
const getTileStyle = (index) => {
  const row = Math.floor(index / 4)
  const col = index % 4
  
  return {
    gridRow: row + 1,
    gridColumn: col + 1
  }
}

// 移動方塊
const moveTiles = (direction) => {
  // 保存當前狀態
  const currentBoard = JSON.parse(JSON.stringify(board.value))
  boardHistory.value.push({
    board: currentBoard,
    score: score.value,
    moveCount: moveCount.value
  })
  
  let moved = false
  const newBoard = [...board.value]
  
  // 根據方向移動方塊
  switch (direction) {
    case 'up':
      moved = moveUp(newBoard)
      break
    case 'down':
      moved = moveDown(newBoard)
      break
    case 'left':
      moved = moveLeft(newBoard)
      break
    case 'right':
      moved = moveRight(newBoard)
      break
  }
  
  if (moved) {
    // 添加滑動動畫
    animateMove(board.value, newBoard, direction)
    
    board.value = newBoard
    moveCount.value++
    canUndo.value = true
    
    // 延遲添加新方塊，讓動畫完成
    setTimeout(() => {
      addRandomTile()
      // 檢查遊戲狀態
      checkGameState()
    }, 150)
  }
}

// 滑動動畫
const animateMove = (oldBoard, newBoard, direction) => {
  const tiles = document.querySelectorAll('.tile')
  
  // 簡化的動畫效果
  tiles.forEach((tile, index) => {
    // 新方塊出現動畫
    if (newBoard[index].isNew) {
      tile.style.animation = 'tileSlideIn 0.3s ease-out'
    }
    
    // 合併動畫
    if (newBoard[index].isMerged) {
      tile.style.animation = 'tileMerge 0.3s ease-out'
    }
    
    // 移動動畫（簡化版）
    if (oldBoard[index].value !== newBoard[index].value && newBoard[index].value !== 0) {
      tile.style.animation = 'tileMove 0.2s ease-out'
    }
  })
}

// 向上移動
const moveUp = (board) => {
  let moved = false
  
  for (let col = 0; col < 4; col++) {
    const column = []
    // 收集非零方塊
    for (let row = 0; row < 4; row++) {
      const index = row * 4 + col
      if (board[index].value !== 0) {
        column.push(board[index].value)
      }
    }
    
    // 合併相同方塊
    for (let i = 0; i < column.length - 1; i++) {
      if (column[i] === column[i + 1]) {
        column[i] *= 2
        score.value += column[i]
        column.splice(i + 1, 1)
      }
    }
    
    // 填充零
    while (column.length < 4) {
      column.push(0)
    }
    
    // 更新遊戲板
    for (let row = 0; row < 4; row++) {
      const index = row * 4 + col
      const newValue = column[row]
      if (board[index].value !== newValue) {
        moved = true
      }
      board[index] = {
        value: newValue,
        isNew: false,
        isMerged: false
      }
    }
  }
  
  return moved
}

// 向下移動
const moveDown = (board) => {
  let moved = false
  
  for (let col = 0; col < 4; col++) {
    const column = []
    // 收集非零方塊
    for (let row = 3; row >= 0; row--) {
      const index = row * 4 + col
      if (board[index].value !== 0) {
        column.push(board[index].value)
      }
    }
    
    // 合併相同方塊
    for (let i = 0; i < column.length - 1; i++) {
      if (column[i] === column[i + 1]) {
        column[i] *= 2
        score.value += column[i]
        column.splice(i + 1, 1)
      }
    }
    
    // 填充零
    while (column.length < 4) {
      column.push(0)
    }
    
    // 更新遊戲板
    for (let row = 3; row >= 0; row--) {
      const index = row * 4 + col
      const newValue = column[3 - row]
      if (board[index].value !== newValue) {
        moved = true
      }
      board[index] = {
        value: newValue,
        isNew: false,
        isMerged: false
      }
    }
  }
  
  return moved
}

// 向左移動
const moveLeft = (board) => {
  let moved = false
  
  for (let row = 0; row < 4; row++) {
    const rowTiles = []
    // 收集非零方塊
    for (let col = 0; col < 4; col++) {
      const index = row * 4 + col
      if (board[index].value !== 0) {
        rowTiles.push(board[index].value)
      }
    }
    
    // 合併相同方塊
    for (let i = 0; i < rowTiles.length - 1; i++) {
      if (rowTiles[i] === rowTiles[i + 1]) {
        rowTiles[i] *= 2
        score.value += rowTiles[i]
        rowTiles.splice(i + 1, 1)
      }
    }
    
    // 填充零
    while (rowTiles.length < 4) {
      rowTiles.push(0)
    }
    
    // 更新遊戲板
    for (let col = 0; col < 4; col++) {
      const index = row * 4 + col
      const newValue = rowTiles[col]
      if (board[index].value !== newValue) {
        moved = true
      }
      board[index] = {
        value: newValue,
        isNew: false,
        isMerged: false
      }
    }
  }
  
  return moved
}

// 向右移動
const moveRight = (board) => {
  let moved = false
  
  for (let row = 0; row < 4; row++) {
    const rowTiles = []
    // 收集非零方塊
    for (let col = 3; col >= 0; col--) {
      const index = row * 4 + col
      if (board[index].value !== 0) {
        rowTiles.push(board[index].value)
      }
    }
    
    // 合併相同方塊
    for (let i = 0; i < rowTiles.length - 1; i++) {
      if (rowTiles[i] === rowTiles[i + 1]) {
        rowTiles[i] *= 2
        score.value += rowTiles[i]
        rowTiles.splice(i + 1, 1)
      }
    }
    
    // 填充零
    while (rowTiles.length < 4) {
      rowTiles.push(0)
    }
    
    // 更新遊戲板
    for (let col = 3; col >= 0; col--) {
      const index = row * 4 + col
      const newValue = rowTiles[3 - col]
      if (board[index].value !== newValue) {
        moved = true
      }
      board[index] = {
        value: newValue,
        isNew: false,
        isMerged: false
      }
    }
  }
  
  return moved
}

// 檢查遊戲狀態
const checkGameState = () => {
  // 檢查是否達到2048
  if (maxTile.value >= 2048) {
    gameOver.value = true
    gameResult.value = {
      title: '🎉 恭喜獲勝！',
      message: '你成功達到了2048！'
    }
    return
  }
  
  // 檢查是否還有空位
  if (emptyCells.value > 0) {
    return
  }
  
  // 檢查是否還能移動
  if (!canMove()) {
    gameOver.value = true
    gameResult.value = {
      title: '😔 遊戲結束',
      message: '沒有更多移動可能了！'
    }
  }
}

// 檢查是否還能移動
const canMove = () => {
  // 檢查是否有相鄰的相同方塊
  for (let row = 0; row < 4; row++) {
    for (let col = 0; col < 4; col++) {
      const currentIndex = row * 4 + col
      const currentValue = board.value[currentIndex].value
      
      if (currentValue === 0) return true
      
      // 檢查右邊
      if (col < 3) {
        const rightIndex = row * 4 + (col + 1)
        if (board.value[rightIndex].value === currentValue) return true
      }
      
      // 檢查下邊
      if (row < 3) {
        const downIndex = (row + 1) * 4 + col
        if (board.value[downIndex].value === currentValue) return true
      }
    }
  }
  
  return false
}

// 悔棋
const undoMove = () => {
  if (boardHistory.value.length === 0) return
  
  const lastState = boardHistory.value.pop()
  board.value = lastState.board
  score.value = lastState.score
  moveCount.value = lastState.moveCount
  canUndo.value = boardHistory.value.length > 0
}

// 重新開始遊戲
const restartGame = () => {
  gameOver.value = false
  initBoard()
  startTimer()
}

// 新遊戲
const newGame = () => {
  gameStarted.value = false
  gameOver.value = false
  stopTimer()
}

// 開始計時器
const startTimer = () => {
  startTime.value = Date.now()
  gameTimer.value = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.value) / 1000)
    const minutes = Math.floor(elapsed / 60)
    const seconds = elapsed % 60
    gameTime.value = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
  }, 1000)
}

// 停止計時器
const stopTimer = () => {
  if (gameTimer.value) {
    clearInterval(gameTimer.value)
    gameTimer.value = null
  }
}

// 處理鍵盤事件
const handleKeydown = (event) => {
  if (!gameStarted.value || gameOver.value) return
  
  switch (event.key) {
    case 'ArrowUp':
      event.preventDefault()
      moveTiles('up')
      break
    case 'ArrowDown':
      event.preventDefault()
      moveTiles('down')
      break
    case 'ArrowLeft':
      event.preventDefault()
      moveTiles('left')
      break
    case 'ArrowRight':
      event.preventDefault()
      moveTiles('right')
      break
  }
}

// 計算屬性
const maxTile = computed(() => {
  return Math.max(...board.value.map(tile => tile.value))
})

const emptyCells = computed(() => {
  return board.value.filter(tile => tile.value === 0).length
})

// 組件掛載和卸載
onMounted(() => {
  // 從localStorage讀取最高分
  const savedBestScore = localStorage.getItem('2048-best-score')
  if (savedBestScore) {
    bestScore.value = parseInt(savedBestScore)
  }
  
  // 添加鍵盤事件監聽
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  // 移除鍵盤事件監聽
  document.removeEventListener('keydown', handleKeydown)
  stopTimer()
})

// 監聽分數變化
watch(score, (newScore) => {
  if (newScore > bestScore.value) {
    bestScore.value = newScore
    localStorage.setItem('2048-best-score', newScore.toString())
  }
})
</script>

<style lang="scss" scoped>
.game-page {
  min-height: 100vh;
  background: linear-gradient(135deg, var(--bg-primary) 0%, var(--bg-secondary) 100%);
  padding-top: 80px;
}

.game-nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(10, 10, 10, 0.9);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
  z-index: 1000;
  padding: 1rem 0;
  
  .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
}

.back-btn {
  color: var(--text-secondary);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: color 0.3s ease;
  
  &:hover {
    color: var(--primary-color);
  }
}

.game-title {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--text-primary);
}

.game-stats {
  display: flex;
  gap: 1rem;
  
  .stat {
    background: var(--bg-tertiary);
    padding: 0.5rem 1rem;
    border-radius: 8px;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
}

.game-container {
  padding: 2rem 0;
}

.intro-card {
  text-align: center;
  max-width: 600px;
  margin: 0 auto;
  
  h2 {
    font-size: 2rem;
    margin-bottom: 1rem;
    color: var(--primary-color);
  }
  
  p {
    font-size: 1.1rem;
    margin-bottom: 2rem;
    color: var(--text-secondary);
  }
}

.fun-instructions {
  display: grid;
  gap: 1rem;
  margin-bottom: 2rem;
}

.instruction-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: var(--bg-tertiary);
  border-radius: 8px;
  
  .step {
    font-size: 1.5rem;
  }
}

.ai-message {
  background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  
  p {
    color: var(--text-primary);
    font-weight: bold;
  }
}

.game-status {
  margin-bottom: 2rem;
  
  .status-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  
  .score-info {
    display: flex;
    gap: 2rem;
  }
  
  .score-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    
    .score-label {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }
    
    .score-value {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--primary-color);
    }
  }
  
  .game-controls {
    display: flex;
    gap: 1rem;
  }
}

.game-area {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2rem;
  align-items: start;
}

.game-board {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.board-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  
  .target-info {
    display: flex;
    gap: 1rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
}

.board-container {
  position: relative;
  display: inline-block;
}

.board-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(4, 1fr);
  gap: 8px;
  width: 320px;
  height: 320px;
  background: linear-gradient(135deg, #0a0a0a, #1a1a2e);
  padding: 8px;
  border-radius: 12px;
  border: 2px solid #00d4ff;
  box-shadow: 
    0 0 20px rgba(0, 212, 255, 0.3),
    inset 0 0 20px rgba(0, 212, 255, 0.1);
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: 
      linear-gradient(45deg, transparent 30%, rgba(0, 212, 255, 0.1) 50%, transparent 70%);
    border-radius: 12px;
    pointer-events: none;
  }
}

.tile {
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(205, 193, 180, 0.1);
  border-radius: 8px;
  font-size: 1.5rem;
  font-weight: bold;
  color: #776e65;
  transition: all 0.15s ease;
  position: relative;
  border: 1px solid rgba(0, 212, 255, 0.2);
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), transparent);
    border-radius: 8px;
    pointer-events: none;
  }
  
  &.tile-new {
    animation: tileAppear 0.2s ease;
  }
  
  &.tile-merged {
    animation: tileMerge 0.2s ease;
  }
  
  // 科技感方塊顏色
  &.tile-2 { 
    background: linear-gradient(135deg, #00d4ff, #0099cc);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(0, 212, 255, 0.5);
  }
  &.tile-4 { 
    background: linear-gradient(135deg, #00ff88, #00cc6a);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(0, 255, 136, 0.5);
  }
  &.tile-8 { 
    background: linear-gradient(135deg, #ff6b6b, #ff4757);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
  }
  &.tile-16 { 
    background: linear-gradient(135deg, #ffa502, #ff9500);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(255, 165, 2, 0.5);
  }
  &.tile-32 { 
    background: linear-gradient(135deg, #ff6348, #ff5252);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(255, 99, 72, 0.5);
  }
  &.tile-64 { 
    background: linear-gradient(135deg, #ff4757, #ff3742);
    color: #ffffff;
    box-shadow: 0 0 10px rgba(255, 71, 87, 0.5);
  }
  &.tile-128 { 
    background: linear-gradient(135deg, #ff9ff3, #f368e0);
    color: #ffffff;
    font-size: 1.3rem;
    box-shadow: 0 0 15px rgba(255, 159, 243, 0.6);
  }
  &.tile-256 { 
    background: linear-gradient(135deg, #54a0ff, #2e86de);
    color: #ffffff;
    font-size: 1.3rem;
    box-shadow: 0 0 15px rgba(84, 160, 255, 0.6);
  }
  &.tile-512 { 
    background: linear-gradient(135deg, #5f27cd, #341f97);
    color: #ffffff;
    font-size: 1.3rem;
    box-shadow: 0 0 15px rgba(95, 39, 205, 0.6);
  }
  &.tile-1024 { 
    background: linear-gradient(135deg, #00d2d3, #54a0ff);
    color: #ffffff;
    font-size: 1.1rem;
    box-shadow: 0 0 20px rgba(0, 210, 211, 0.7);
  }
  &.tile-2048 { 
    background: linear-gradient(135deg, #ff9ff3, #f368e0);
    color: #ffffff;
    font-size: 1.1rem;
    box-shadow: 0 0 20px rgba(255, 159, 243, 0.7);
    animation: tileGlow 2s ease-in-out infinite alternate;
  }
}

.game-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
}

.game-result {
  text-align: center;
  color: var(--text-primary);
  
  h2 {
    font-size: 2rem;
    margin-bottom: 1rem;
    color: var(--accent-color);
  }
  
  p {
    font-size: 1.1rem;
    margin-bottom: 2rem;
  }
  
  .result-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.game-info {
  min-width: 300px;
  
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
}

.info-grid {
  display: grid;
  gap: 1rem;
  margin-bottom: 2rem;
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 8px;
  
  .info-label {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
  
  .info-value {
    font-weight: bold;
    color: var(--text-primary);
  }
}

.controls-info {
  h4 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
}

.controls-list {
  display: grid;
  gap: 0.5rem;
}

.control-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  
  .control-key {
    width: 30px;
    height: 30px;
    background: var(--primary-color);
    color: var(--text-primary);
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 0.9rem;
  }
  
  .control-desc {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

@keyframes tileAppear {
  0% {
    opacity: 0;
    transform: scale(0);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes tileSlideIn {
  0% {
    opacity: 0;
    transform: scale(0.3);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.1);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes tileMove {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

@keyframes tileMerge {
  0% {
    transform: scale(1);
  }
  25% {
    transform: scale(1.2);
  }
  50% {
    transform: scale(1.1);
  }
  75% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

@keyframes tileGlow {
  0% {
    box-shadow: 0 0 20px rgba(255, 159, 243, 0.7), 0 0 30px rgba(255, 159, 243, 0.5);
  }
  50% {
    box-shadow: 0 0 30px rgba(255, 159, 243, 0.9), 0 0 40px rgba(255, 159, 243, 0.7);
  }
  100% {
    box-shadow: 0 0 20px rgba(255, 159, 243, 0.7), 0 0 30px rgba(255, 159, 243, 0.5);
  }
}

@media (max-width: 768px) {
  .game-area {
    grid-template-columns: 1fr;
  }
  
  .board-grid {
    width: 280px;
    height: 280px;
  }
  
  .tile {
    font-size: 1.2rem;
    
    &.tile-128, &.tile-256, &.tile-512 {
      font-size: 1rem;
    }
    
    &.tile-1024, &.tile-2048 {
      font-size: 0.9rem;
    }
  }
}
</style> 