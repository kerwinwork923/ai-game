<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">⭕❌ AI圈圈叉叉</h1>
        <div class="game-stats">
          <span class="stat">回合: {{ moveCount }}</span>
          <span class="stat">狀態: {{ gameStatus }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>⭕❌ AI圈圈叉叉</h2>
            <p>🤖 與AI進行經典的圈圈叉叉對決！先連成三子的一方獲勝～</p>
            
            <!-- 難度選擇 -->
            <div class="difficulty-selection">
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
                </button>
              </div>
            </div>
            
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>選擇遊戲難度</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>你執⭕先手</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>AI執❌後手</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>先連成三子獲勝</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我選擇了{{ difficulty }}難度，準備好挑戰了嗎？"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始對決</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="player-info">
                <span class="player-name">⭕ 玩家</span>
                <span class="player-score">{{ playerWins }}</span>
              </div>
              <div class="vs-indicator">VS</div>
              <div class="ai-info">
                <span class="ai-name">❌ AI</span>
                <span class="ai-score">{{ aiWins }}</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
              <button class="btn undo-btn" @click="undoMove" :disabled="!canUndo">↶ 悔棋</button>
            </div>
          </div>

          <!-- 遊戲區域 -->
          <div class="game-area">
            <div class="board-container card">
              <h3>⭕❌ 圈圈叉叉對決</h3>
              <div class="board-wrapper">
                <div class="tic-tac-board">
                  <div 
                    v-for="(cell, index) in board" 
                    :key="index"
                    class="cell"
                    :class="{ 
                      'player': cell === 'player',
                      'ai': cell === 'ai',
                      'winning': winningPath.includes(index)
                    }"
                    @click="makeMove(index)"
                  >
                    <span v-if="cell === 'player'" class="player-mark">⭕</span>
                    <span v-else-if="cell === 'ai'" class="ai-mark">❌</span>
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
              
              <!-- 當前玩家指示 -->
              <div class="current-player">
                <span class="player-indicator" :class="{ active: currentPlayer === 'player' }">
                  ⭕ 玩家回合
                </span>
                <span class="player-indicator" :class="{ active: currentPlayer === 'ai' }">
                  ❌ AI回合
                </span>
              </div>
            </div>

            <!-- 遊戲信息 -->
            <div class="game-info card">
              <h3>📊 遊戲信息</h3>
              <div class="info-grid">
                <div class="info-item">
                  <span class="info-label">當前回合</span>
                  <span class="info-value">{{ currentPlayer === 'player' ? '⭕ 玩家' : '❌ AI' }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">總步數</span>
                  <span class="info-value">{{ moveCount }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">遊戲狀態</span>
                  <span class="info-value">{{ gameStatus }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">AI難度</span>
                  <span class="info-value">{{ difficulty }}</span>
                </div>
              </div>
              
              <!-- 移動歷史 -->
              <div class="move-history">
                <h4>📝 移動歷史</h4>
                <div class="history-list">
                  <div 
                    v-for="(move, index) in moveHistory" 
                    :key="index"
                    class="history-item"
                    :class="move.player"
                  >
                    <span class="move-number">{{ index + 1 }}</span>
                    <span class="move-player">{{ move.player === 'player' ? '⭕' : '❌' }}</span>
                    <span class="move-position">位置 {{ move.position + 1 }}</span>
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
import { ref, computed, onMounted } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameOver = ref(false)
const currentPlayer = ref('player')
const moveCount = ref(0)
const playerWins = ref(0)
const aiWins = ref(0)
const difficulty = ref('中級')
const difficultyLevel = ref(1)
const winningPath = ref([])

// 難度選項
const difficultyOptions = [
  { name: '初級', level: 0, description: 'AI較為簡單，適合新手' },
  { name: '中級', level: 1, description: 'AI有一定挑戰性' },
  { name: '高手', level: 2, description: 'AI非常智能，極具挑戰' },
  { name: '大師', level: 3, description: 'AI近乎完美，幾乎不可能戰勝' }
]

// 遊戲相關
const board = ref(Array(9).fill(null))
const moveHistory = ref([])
const canUndo = ref(false)

// 遊戲結果
const gameResult = ref({
  title: '',
  message: ''
})

// 獲勝組合
const winningCombinations = [
  [0, 1, 2], [3, 4, 5], [6, 7, 8], // 橫向
  [0, 3, 6], [1, 4, 7], [2, 5, 8], // 縱向
  [0, 4, 8], [2, 4, 6] // 對角線
]

// 開始遊戲
const startGame = () => {
  console.log('開始圈圈叉叉遊戲')
  gameStarted.value = true
  initBoard()
}

// 初始化棋盤
const initBoard = () => {
  board.value = Array(9).fill(null)
  currentPlayer.value = 'player'
  moveCount.value = 0
  gameOver.value = false
  moveHistory.value = []
  canUndo.value = false
  winningPath.value = []
}

// 下棋
const makeMove = (index) => {
  if (gameOver.value || currentPlayer.value !== 'player' || board.value[index]) return
  
  // 玩家下棋
  board.value[index] = 'player'
  moveCount.value++
  moveHistory.value.push({ position: index, player: 'player' })
  canUndo.value = true
  
  // 檢查勝利
  if (checkWin('player')) {
    endGame('player')
    return
  }
  
  // 檢查平局
  if (moveCount.value === 9) {
    endGame('draw')
    return
  }
  
  // AI回合
  currentPlayer.value = 'ai'
  setTimeout(() => {
    makeAIMove()
  }, 500)
}

// AI下棋
const makeAIMove = () => {
  const move = calculateAIMove()
  if (move !== null) {
    board.value[move] = 'ai'
    moveCount.value++
    moveHistory.value.push({ position: move, player: 'ai' })
    
    // 檢查勝利
    if (checkWin('ai')) {
      endGame('ai')
      return
    }
    
    // 檢查平局
    if (moveCount.value === 9) {
      endGame('draw')
      return
    }
    
    currentPlayer.value = 'player'
  }
}

// 計算AI移動
const calculateAIMove = () => {
  const availableMoves = board.value
    .map((cell, index) => ({ cell, index }))
    .filter(({ cell }) => cell === null)
    .map(({ index }) => index)
  
  if (availableMoves.length === 0) return null
  
  // 根據難度選擇策略
  switch (difficultyLevel.value) {
    case 0: // 初級 - 較多隨機性
      return getRandomMove(availableMoves, 0.7)
    case 1: // 中級 - 平衡策略
      return getRandomMove(availableMoves, 0.3)
    case 2: // 高手 - 極少隨機性
      return getRandomMove(availableMoves, 0.05)
    case 3: // 大師 - 完美策略
      return getPerfectMove(availableMoves)
    default:
      return availableMoves[0]
  }
}

// 完美移動策略
const getPerfectMove = (availableMoves) => {
  // 檢查AI是否能直接獲勝
  for (const move of availableMoves) {
    board.value[move] = 'ai'
    if (checkWin('ai')) {
      board.value[move] = null
      return move
    }
    board.value[move] = null
  }
  
  // 檢查是否需要阻止玩家獲勝
  for (const move of availableMoves) {
    board.value[move] = 'player'
    if (checkWin('player')) {
      board.value[move] = null
      return move
    }
    board.value[move] = null
  }
  
  // 優先選擇中心位置
  if (availableMoves.includes(4)) {
    return 4
  }
  
  // 優先選擇角落位置
  const corners = [0, 2, 6, 8]
  const availableCorners = corners.filter(corner => availableMoves.includes(corner))
  if (availableCorners.length > 0) {
    return availableCorners[Math.floor(Math.random() * availableCorners.length)]
  }
  
  // 選擇邊緣位置
  const edges = [1, 3, 5, 7]
  const availableEdges = edges.filter(edge => availableMoves.includes(edge))
  if (availableEdges.length > 0) {
    return availableEdges[Math.floor(Math.random() * availableEdges.length)]
  }
  
  // 隨機選擇
  return availableMoves[Math.floor(Math.random() * availableMoves.length)]
}

// 隨機移動
const getRandomMove = (availableMoves, randomness) => {
  if (Math.random() < randomness) {
    return availableMoves[Math.floor(Math.random() * availableMoves.length)]
  }
  
  // 否則使用智能策略
  return getPerfectMove(availableMoves)
}

// 檢查勝利
const checkWin = (player) => {
  for (const combination of winningCombinations) {
    const [a, b, c] = combination
    if (board.value[a] === player && 
        board.value[b] === player && 
        board.value[c] === player) {
      winningPath.value = combination
      return true
    }
  }
  return false
}

// 結束遊戲
const endGame = (winner) => {
  gameOver.value = true
  
  if (winner === 'player') {
    playerWins.value++
    gameResult.value = {
      title: '🎉 恭喜獲勝！',
      message: '你成功連成三子，戰勝了AI！'
    }
  } else if (winner === 'ai') {
    aiWins.value++
    gameResult.value = {
      title: '🤖 AI獲勝！',
      message: 'AI成功連成三子，下次再挑戰吧！'
    }
  } else {
    gameResult.value = {
      title: '🤝 平局！',
      message: '棋盤已滿，雙方勢均力敵！'
    }
  }
}

// 重新開始遊戲
const restartGame = () => {
  initBoard()
}

// 新遊戲
const newGame = () => {
  gameStarted.value = false
  playerWins.value = 0
  aiWins.value = 0
}

// 悔棋
const undoMove = () => {
  if (moveHistory.value.length === 0 || currentPlayer.value === 'ai') return
  
  // 移除最後兩步（玩家和AI的移動）
  for (let i = 0; i < 2 && moveHistory.value.length > 0; i++) {
    const lastMove = moveHistory.value.pop()
    board.value[lastMove.position] = null
    moveCount.value--
  }
  
  currentPlayer.value = 'player'
  canUndo.value = moveHistory.value.length > 0
  winningPath.value = []
}

// 選擇難度
const selectDifficulty = (level) => {
  difficultyLevel.value = level
  difficulty.value = difficultyOptions.find(opt => opt.level === level)?.name || '中級'
}

// 計算屬性
const gameStatus = computed(() => {
  if (gameOver.value) {
    return gameResult.value.title
  }
  return currentPlayer.value === 'player' ? '玩家回合' : 'AI思考中...'
})

// 組件掛載
onMounted(() => {
  console.log('圈圈叉叉組件掛載')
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
  
  .player-info, .ai-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .player-name, .ai-name {
    font-weight: bold;
    font-size: 1.1rem;
  }
  
  .player-score, .ai-score {
    font-size: 2rem;
    font-weight: bold;
    color: var(--primary-color);
  }
  
  .vs-indicator {
    font-size: 1.5rem;
    font-weight: bold;
    color: var(--secondary-color);
  }
  
  .game-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.game-area {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2rem;
  align-items: start;
}

.board-container {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.board-wrapper {
  position: relative;
  display: inline-block;
}

.tic-tac-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4px;
  background: var(--bg-tertiary);
  padding: 8px;
  border-radius: 12px;
  border: 3px solid var(--border-color);
  width: 320px;
  height: 320px;
  margin: 0 auto;
}

.cell {
  width: 100px;
  height: 100px;
  background: var(--bg-secondary);
  border: 2px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 3rem;
  position: relative;
  
  &:hover {
    background: var(--bg-tertiary);
    border-color: var(--primary-color);
    transform: scale(1.02);
  }
  
  &.player {
    .player-mark {
      color: #00d4ff;
      text-shadow: 0 0 10px rgba(0, 212, 255, 0.5);
    }
  }
  
  &.ai {
    .ai-mark {
      color: #ff6b6b;
      text-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
    }
  }
  
  &.winning {
    background: var(--bg-tertiary);
    border-color: var(--primary-color);
    
    .player-mark, .ai-mark {
      color: var(--primary-color);
      text-shadow: 0 0 10px rgba(0, 212, 255, 0.5);
    }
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

.current-player {
  display: flex;
  justify-content: space-between;
  margin-top: 1rem;
  
  .player-indicator {
    padding: 0.5rem 1rem;
    border-radius: 8px;
    background: var(--bg-tertiary);
    color: var(--text-secondary);
    transition: all 0.3s ease;
    
    &.active {
      background: var(--primary-color);
      color: var(--text-primary);
      font-weight: bold;
    }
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

.move-history {
  h4 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
}

.history-list {
  max-height: 200px;
  overflow-y: auto;
  display: grid;
  gap: 0.5rem;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  font-size: 0.9rem;
  
  &.player {
    border-left: 3px solid #00d4ff;
  }
  
  &.ai {
    border-left: 3px solid #ff6b6b;
  }
  
  .move-number {
    font-weight: bold;
    color: var(--text-secondary);
    min-width: 20px;
  }
  
  .move-player {
    font-size: 1.2rem;
  }
  
  .move-position {
    color: var(--text-secondary);
  }
}

@media (max-width: 768px) {
  .game-area {
    grid-template-columns: 1fr;
  }
  
  .tic-tac-board {
    max-width: 300px;
  }
  
  .cell {
    width: 80px;
    height: 80px;
    font-size: 2.5rem;
  }
}
</style> 