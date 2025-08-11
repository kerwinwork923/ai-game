<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🧩 AI拼圖</h1>
        <div class="game-stats">
          <span class="stat">移動: {{ moveCount }}</span>
          <span class="stat">時間: {{ gameTime }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🧩 AI拼圖</h2>
            <p>🤖 上傳你的照片，AI會將其分解成拼圖！挑戰不同難度等級～</p>
            
            <!-- 圖片上傳 -->
            <div class="upload-section">
              <h3>📸 上傳圖片</h3>
              <div class="upload-area" @click="triggerFileUpload" @drop="handleDrop" @dragover.prevent>
                <input 
                  ref="fileInput" 
                  type="file" 
                  accept="image/*" 
                  @change="handleFileUpload" 
                  style="display: none"
                >
                <div class="upload-content" v-if="!selectedImage">
                  <div class="upload-icon">📸</div>
                  <p>點擊或拖拽圖片到這裡</p>
                  <p class="upload-hint">支持 JPG, PNG, GIF 格式</p>
                </div>
                <div class="image-preview" v-else>
                  <img :src="selectedImage" alt="預覽圖片" class="preview-img">
                </div>
              </div>
            </div>
            
            <!-- 難度選擇 -->
            <div class="difficulty-selection" v-if="selectedImage">
              <h3>🎯 選擇難度</h3>
              <div class="difficulty-options">
                <button 
                  v-for="option in difficultyOptions" 
                  :key="option.level"
                  class="difficulty-btn"
                  :class="{ active: difficultyLevel === option.level }"
                  @click="selectDifficulty(option.level)"
                >
                  <span class="difficulty-name">{{ option.name }}</span>
                  <span class="difficulty-desc">{{ option.description }}</span>
                  <span class="difficulty-size">{{ option.size }}x{{ option.size }}</span>
                </button>
              </div>
            </div>
            
            <div class="fun-instructions" v-if="selectedImage">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>選擇拼圖難度</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>點擊拼圖塊移動</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>將拼圖還原成原圖</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>挑戰最快完成時間</span>
              </div>
            </div>
            <div class="ai-message" v-if="selectedImage">
              <p>🤖 AI: "我選擇了{{ difficulty }}難度，準備好挑戰了嗎？"</p>
            </div>
            <button class="btn" @click="startGame" :disabled="!selectedImage">🚀 開始拼圖</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="score-info">
                <span class="score-label">移動次數</span>
                <span class="score-value">{{ moveCount }}</span>
              </div>
              <div class="time-info">
                <span class="time-label">遊戲時間</span>
                <span class="time-value">{{ gameTime }}</span>
              </div>
              <div class="progress-info">
                <span class="progress-label">完成進度</span>
                <span class="progress-value">{{ completionRate }}%</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
              <button class="btn hint-btn" @click="showHint" :disabled="hintCount <= 0">💡 提示 ({{ hintCount }})</button>
              <button class="btn solve-btn" @click="solvePuzzle">🔧 自動完成</button>
            </div>
          </div>

          <!-- 拼圖區域 -->
          <div class="puzzle-area">
            <div class="puzzle-container card">
              <h3>🧩 拼圖挑戰</h3>
              <div class="puzzle-wrapper">
                <div class="puzzle-board" :style="{ gridTemplateColumns: `repeat(${gridSize}, 1fr)` }">
                  <div 
                    v-for="(tile, index) in puzzleTiles" 
                    :key="index"
                    class="puzzle-tile"
                    :class="{ 
                      'empty': tile.isEmpty,
                      'correct': tile.isCorrect,
                      'selected': selectedTile === index
                    }"
                    :style="getTileStyle(tile)"
                    @click="selectTile(index)"
                    @dragstart="dragStart($event, index)"
                    @dragover="dragOver($event)"
                    @drop="drop($event, index)"
                    :draggable="!tile.isEmpty"
                  >
                  </div>
                </div>
                
                <!-- 遊戲結束遮罩 -->
                <div class="game-overlay" v-if="gameCompleted">
                  <div class="game-result">
                    <h2>🎉 拼圖完成！</h2>
                    <p>恭喜你成功完成拼圖！</p>
                    <div class="score-display">
                      <div class="final-score">
                        <span>完成時間: {{ gameTime }}</span>
                      </div>
                      <div class="final-moves">
                        <span>移動次數: {{ moveCount }}</span>
                      </div>
                      <div class="new-record" v-if="isNewRecord">
                        <span>🏆 新紀錄！</span>
                      </div>
                    </div>
                    <div class="result-actions">
                      <button class="btn" @click="restartGame">🔄 再來一局</button>
                      <button class="btn btn-secondary" @click="newGame">🎮 新遊戲</button>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- 原圖參考 -->
              <div class="reference-image">
                <h4>📷 原圖參考</h4>
                <img :src="selectedImage" alt="原圖" class="ref-img">
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameCompleted = ref(false)
const selectedImage = ref(null)
const moveCount = ref(0)
const gameTime = ref('00:00')
const difficulty = ref('簡單')
const difficultyLevel = ref(0)
const selectedTile = ref(null)
const hintCount = ref(3)
const isNewRecord = ref(false)

// 難度選項
const difficultyOptions = [
  { name: '簡單', level: 0, description: '適合新手', size: 3 },
  { name: '中等', level: 1, description: '有一定挑戰', size: 4 },
  { name: '困難', level: 2, description: '極具挑戰', size: 5 },
  { name: '專家', level: 3, description: '極限挑戰', size: 6 }
]

// 遊戲相關
const fileInput = ref(null)
const gridSize = ref(3)
const puzzleTiles = ref([])
const originalTiles = ref([])
const gameStartTime = ref(0)
const timerInterval = ref(null)

// 開始遊戲
const startGame = () => {
  if (!selectedImage.value) return
  
  console.log('開始拼圖遊戲')
  gameStarted.value = true
  initPuzzle()
}

// 初始化拼圖
const initPuzzle = () => {
  const size = difficultyOptions[difficultyLevel.value].size
  gridSize.value = size
  const totalTiles = size * size
  
  // 創建拼圖塊
  puzzleTiles.value = []
  originalTiles.value = []
  
  for (let i = 0; i < totalTiles; i++) {
    const tile = {
      id: i,
      currentIndex: i,
      originalIndex: i,
      isEmpty: i === totalTiles - 1,
      isCorrect: true
    }
    puzzleTiles.value.push(tile)
    originalTiles.value.push({ ...tile })
  }
  
  // 打亂拼圖
  shufflePuzzle()
  
  // 重置遊戲狀態
  moveCount.value = 0
  gameCompleted.value = false
  selectedTile.value = null
  hintCount.value = 3
  gameStartTime.value = Date.now()
  
  // 開始計時
  startTimer()
}

// 打亂拼圖
const shufflePuzzle = () => {
  const size = gridSize.value
  const moves = size * size * 10 // 打亂次數
  
  for (let i = 0; i < moves; i++) {
    const emptyIndex = puzzleTiles.value.findIndex(tile => tile.isEmpty)
    const adjacentTiles = getAdjacentTiles(emptyIndex, size)
    
    if (adjacentTiles.length > 0) {
      const randomTile = adjacentTiles[Math.floor(Math.random() * adjacentTiles.length)]
      swapTiles(emptyIndex, randomTile)
    }
  }
  
  // 確保拼圖可解
  if (!isSolvable()) {
    // 如果不可解，交換兩個非空拼圖塊
    const nonEmptyTiles = puzzleTiles.value.filter(tile => !tile.isEmpty)
    if (nonEmptyTiles.length >= 2) {
      const tile1 = nonEmptyTiles[0]
      const tile2 = nonEmptyTiles[1]
      const index1 = puzzleTiles.value.indexOf(tile1)
      const index2 = puzzleTiles.value.indexOf(tile2)
      
      const temp = puzzleTiles.value[index1].currentIndex
      puzzleTiles.value[index1].currentIndex = puzzleTiles.value[index2].currentIndex
      puzzleTiles.value[index2].currentIndex = temp
    }
  }
}

// 獲取相鄰拼圖塊
const getAdjacentTiles = (emptyIndex, size) => {
  const adjacent = []
  const row = Math.floor(emptyIndex / size)
  const col = emptyIndex % size
  
  // 上
  if (row > 0) adjacent.push(emptyIndex - size)
  // 下
  if (row < size - 1) adjacent.push(emptyIndex + size)
  // 左
  if (col > 0) adjacent.push(emptyIndex - 1)
  // 右
  if (col < size - 1) adjacent.push(emptyIndex + 1)
  
  return adjacent
}

// 交換拼圖塊
const swapTiles = (index1, index2) => {
  const temp = puzzleTiles.value[index1].currentIndex
  puzzleTiles.value[index1].currentIndex = puzzleTiles.value[index2].currentIndex
  puzzleTiles.value[index2].currentIndex = temp
  
  // 更新isEmpty狀態
  puzzleTiles.value[index1].isEmpty = puzzleTiles.value[index1].currentIndex === puzzleTiles.value.length - 1
  puzzleTiles.value[index2].isEmpty = puzzleTiles.value[index2].currentIndex === puzzleTiles.value.length - 1
  
  // 更新isCorrect狀態
  puzzleTiles.value[index1].isCorrect = puzzleTiles.value[index1].currentIndex === puzzleTiles.value[index1].originalIndex
  puzzleTiles.value[index2].isCorrect = puzzleTiles.value[index2].currentIndex === puzzleTiles.value[index2].originalIndex
}

// 檢查拼圖是否可解
const isSolvable = () => {
  const size = gridSize.value
  const tiles = puzzleTiles.value.filter(tile => !tile.isEmpty)
  let inversions = 0
  
  for (let i = 0; i < tiles.length; i++) {
    for (let j = i + 1; j < tiles.length; j++) {
      if (tiles[i].currentIndex > tiles[j].currentIndex) {
        inversions++
      }
    }
  }
  
  if (size % 2 === 1) {
    return inversions % 2 === 0
  } else {
    const emptyRow = Math.floor(puzzleTiles.value.findIndex(tile => tile.isEmpty) / size)
    return (inversions + emptyRow) % 2 === 0
  }
}

// 選擇拼圖塊
const selectTile = (index) => {
  if (gameCompleted.value) return
  
  const tile = puzzleTiles.value[index]
  if (tile.isEmpty) return
  
  if (selectedTile.value === null) {
    selectedTile.value = index
  } else {
    // 檢查是否與空位相鄰
    const emptyIndex = puzzleTiles.value.findIndex(t => t.isEmpty)
    const adjacentTiles = getAdjacentTiles(emptyIndex, gridSize.value)
    
    if (adjacentTiles.includes(index)) {
      // 交換拼圖塊
      swapTiles(selectedTile.value, index)
      moveCount.value++
      
      // 檢查是否完成
      if (checkCompletion()) {
        completeGame()
      }
    }
    
    selectedTile.value = null
  }
}

// 拖曳相關功能
const dragStart = (event, index) => {
  if (gameCompleted.value) return
  
  const tile = puzzleTiles.value[index]
  if (tile.isEmpty) return
  
  event.dataTransfer.setData('text/plain', index.toString())
  selectedTile.value = index
}

const dragOver = (event) => {
  event.preventDefault()
}

const drop = (event, dropIndex) => {
  event.preventDefault()
  
  if (gameCompleted.value) return
  
  const dragIndex = parseInt(event.dataTransfer.getData('text/plain'))
  const dragTile = puzzleTiles.value[dragIndex]
  const dropTile = puzzleTiles.value[dropIndex]
  
  if (dragTile.isEmpty || !dropTile.isEmpty) return
  
  // 檢查是否與空位相鄰
  const emptyIndex = puzzleTiles.value.findIndex(t => t.isEmpty)
  const adjacentTiles = getAdjacentTiles(emptyIndex, gridSize.value)
  
  // 只有當拖曳的拼圖塊與空位相鄰時才能交換
  if (adjacentTiles.includes(dragIndex)) {
    // 交換拼圖塊
    swapTiles(dragIndex, dropIndex)
    moveCount.value++
    
    // 檢查是否完成
    if (checkCompletion()) {
      completeGame()
    }
  }
  
  selectedTile.value = null
}

// 檢查完成狀態
const checkCompletion = () => {
  return puzzleTiles.value.every(tile => tile.isCorrect)
}

// 完成遊戲
const completeGame = () => {
  gameCompleted.value = true
  stopTimer()
  
  // 檢查是否為新紀錄
  const currentTime = gameTime.value
  const currentMoves = moveCount.value
  const recordKey = `puzzle_record_${difficultyLevel.value}`
  const record = localStorage.getItem(recordKey)
  
  if (!record || currentMoves < parseInt(record)) {
    localStorage.setItem(recordKey, currentMoves.toString())
    isNewRecord.value = true
  }
}

// 開始計時
const startTimer = () => {
  timerInterval.value = setInterval(() => {
    const elapsed = Math.floor((Date.now() - gameStartTime.value) / 1000)
    const minutes = Math.floor(elapsed / 60)
    const seconds = elapsed % 60
    gameTime.value = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
  }, 1000)
}

// 停止計時
const stopTimer = () => {
  if (timerInterval.value) {
    clearInterval(timerInterval.value)
    timerInterval.value = null
  }
}

// 重新開始遊戲
const restartGame = () => {
  stopTimer()
  initPuzzle()
}

// 新遊戲
const newGame = () => {
  stopTimer()
  gameStarted.value = false
  selectedImage.value = null
}

// 顯示提示
const showHint = () => {
  if (hintCount.value <= 0) return
  
  // 找到第一個不正確的拼圖塊
  const incorrectTile = puzzleTiles.value.find(tile => !tile.isCorrect && !tile.isEmpty)
  if (incorrectTile) {
    selectedTile.value = puzzleTiles.value.indexOf(incorrectTile)
    hintCount.value--
    
    // 3秒後取消選中
    setTimeout(() => {
      selectedTile.value = null
    }, 3000)
  }
}

// 自動完成
const solvePuzzle = () => {
  // 將所有拼圖塊恢復到正確位置
  puzzleTiles.value.forEach((tile, index) => {
    tile.currentIndex = tile.originalIndex
    tile.isEmpty = index === puzzleTiles.value.length - 1
    tile.isCorrect = true
  })
  
  completeGame()
}

// 觸發文件上傳
const triggerFileUpload = () => {
  fileInput.value?.click()
}

// 處理文件上傳
const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file && file.type.startsWith('image/')) {
    const reader = new FileReader()
    reader.onload = (e) => {
      selectedImage.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

// 處理拖拽上傳
const handleDrop = (event) => {
  event.preventDefault()
  const file = event.dataTransfer.files[0]
  if (file && file.type.startsWith('image/')) {
    const reader = new FileReader()
    reader.onload = (e) => {
      selectedImage.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

// 選擇難度
const selectDifficulty = (level) => {
  difficultyLevel.value = level
  difficulty.value = difficultyOptions.find(opt => opt.level === level)?.name || '簡單'
}

// 獲取拼圖塊樣式
const getTileStyle = (tile) => {
  if (tile.isEmpty) return {}
  
  const size = gridSize.value
  const tileSize = 100 / size
  const row = Math.floor(tile.originalIndex / size)
  const col = tile.originalIndex % size
  
  return {
    backgroundImage: `url(${selectedImage.value})`,
    backgroundPosition: `-${col * tileSize}% -${row * tileSize}%`,
    backgroundSize: `${size * 100}%`,
    backgroundRepeat: 'no-repeat',
    width: '100%',
    height: '100%'
  }
}

// 計算屬性
const completionRate = computed(() => {
  if (puzzleTiles.value.length === 0) return 0
  const correctTiles = puzzleTiles.value.filter(tile => tile.isCorrect).length
  return Math.round((correctTiles / puzzleTiles.value.length) * 100)
})

// 組件掛載
onMounted(() => {
  console.log('AI拼圖組件掛載')
})

// 組件卸載
onUnmounted(() => {
  stopTimer()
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

.upload-section {
  margin-bottom: 2rem;
  
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
}

.upload-area {
  border: 2px dashed var(--border-color);
  border-radius: 12px;
  padding: 2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
    background: var(--bg-tertiary);
  }
}

.upload-content {
  text-align: center;
  
  .upload-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
  }
  
  p {
    margin-bottom: 0.5rem;
    color: var(--text-secondary);
  }
  
  .upload-hint {
    font-size: 0.9rem;
    color: var(--text-secondary);
    opacity: 0.7;
  }
}

.image-preview {
  .preview-img {
    max-width: 100%;
    max-height: 200px;
    border-radius: 8px;
  }
}

.difficulty-selection {
  margin-bottom: 2rem;
  padding: 1.5rem;
  background: linear-gradient(135deg, var(--bg-tertiary), var(--bg-secondary));
  border-radius: 12px;
  border: 1px solid var(--border-color);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  
  h3 {
    font-size: 1.2rem;
    margin-bottom: 1rem;
    color: var(--primary-color);
    text-align: center;
  }
}

.difficulty-options {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: center;
}

.difficulty-btn {
  background: linear-gradient(135deg, var(--bg-secondary), var(--bg-tertiary));
  color: var(--text-primary);
  padding: 1rem 1.5rem;
  border-radius: 10px;
  border: 2px solid var(--border-color);
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  min-width: 140px;
  text-align: center;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.2), transparent);
    transition: left 0.5s;
  }
  
  &:hover {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--text-primary);
    border-color: var(--primary-color);
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 212, 255, 0.3);
    
    &::before {
      left: 100%;
    }
  }
  
  &.active {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--text-primary);
    border-color: var(--primary-color);
    font-weight: bold;
    box-shadow: 0 8px 25px rgba(0, 212, 255, 0.4);
    
    &::before {
      left: 100%;
    }
  }
}

.difficulty-name {
  font-size: 1.1rem;
  font-weight: bold;
  z-index: 1;
}

.difficulty-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  z-index: 1;
}

.difficulty-size {
  font-size: 0.9rem;
  font-weight: bold;
  color: var(--accent-color);
  z-index: 1;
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
    margin-bottom: 1rem;
  }
  
  .score-info, .time-info, .progress-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .score-label, .time-label, .progress-label {
    font-weight: bold;
    font-size: 1.1rem;
  }
  
  .score-value, .time-value, .progress-value {
    font-size: 2rem;
    font-weight: bold;
    color: var(--primary-color);
  }
  
  .game-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.puzzle-area {
  display: flex;
  justify-content: center;
}

.puzzle-container {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.puzzle-wrapper {
  position: relative;
  display: inline-block;
}

.puzzle-board {
  display: grid;
  gap: 2px;
  background: var(--bg-tertiary);
  padding: 8px;
  border-radius: 12px;
  border: 3px solid var(--border-color);
  margin-bottom: 1rem;
}

.puzzle-tile {
  width: 80px;
  height: 80px;
  background: var(--bg-secondary);
  border: 2px solid var(--border-color);
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  user-select: none;
  
  &:hover {
    border-color: var(--primary-color);
    transform: scale(1.05);
  }
  
  &.empty {
    background: transparent;
    border: 2px dashed var(--border-color);
    cursor: default;
    draggable: false;
    
    &:hover {
      transform: none;
    }
  }
  
  &.correct {
    border-color: #00ff00;
  }
  
  &.selected {
    border-color: var(--accent-color);
    box-shadow: 0 0 15px rgba(255, 107, 107, 0.5);
  }
}

.tile-content {
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.tile-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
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
  
  .score-display {
    margin-bottom: 2rem;
    
    .final-score, .final-moves {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--primary-color);
      margin-bottom: 0.5rem;
    }
    
    .new-record {
      font-size: 1.2rem;
      color: var(--accent-color);
      font-weight: bold;
    }
  }
  
  .result-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.reference-image {
  text-align: center;
  
  h4 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
  
  .ref-img {
    max-width: 200px;
    max-height: 200px;
    border-radius: 8px;
    border: 2px solid var(--border-color);
  }
}

@media (max-width: 768px) {
  .puzzle-board {
    gap: 1px;
    padding: 4px;
  }
  
  .puzzle-tile {
    width: 60px;
    height: 60px;
  }
  
  .game-controls {
    flex-direction: column;
  }
}
</style> 