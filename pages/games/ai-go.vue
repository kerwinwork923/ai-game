<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🏁 AI圍棋高手</h1>
        <div class="game-stats">
          <span class="stat">回合: {{ turn }}</span>
          <span class="stat">黑子: {{ blackStones }}</span>
          <span class="stat">白子: {{ whiteStones }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🏁 AI圍棋高手</h2>
            <p>🤖 挑戰AI圍棋大師！看看誰的棋藝更厲害～</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>你執黑子，AI執白子</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>輪流在棋盤上落子</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>圍住對方的棋子可以吃掉</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>佔領更多領地獲勝！</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我已經準備好了！讓我們開始這場智慧的較量吧！"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始對弈</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="status-item">
                <span class="label">當前回合:</span>
                <span class="value" :class="currentPlayer">{{ currentPlayer === 'black' ? '黑子' : '白子' }}</span>
              </div>
              <div class="status-item">
                <span class="label">黑子得分:</span>
                <span class="value black">{{ blackScore }}</span>
              </div>
              <div class="status-item">
                <span class="label">白子得分:</span>
                <span class="value white">{{ whiteScore }}</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
              <button class="btn pass-btn" @click="passTurn" :disabled="currentPlayer !== 'black'">⏭️ 放棄回合</button>
            </div>
          </div>

          <!-- 圍棋棋盤 -->
          <div class="go-board card">
            <div class="board-container">
              <div class="board-grid">
                <div 
                  v-for="(cell, index) in board" 
                  :key="index"
                  class="board-cell"
                  :class="{
                    'has-stone': cell !== null,
                    'black-stone': cell === 'black',
                    'white-stone': cell === 'white',
                    'last-move': lastMove === index,
                    'valid-move': isValidMove(index) && currentPlayer === 'black'
                  }"
                  @click="makeMove(index)"
                >
                  <div class="stone" v-if="cell"></div>
                  <div class="move-number" v-if="moveNumbers[index]">{{ moveNumbers[index] }}</div>
                </div>
              </div>
            </div>
          </div>

          <!-- 遊戲信息 -->
          <div class="game-info card">
            <h3>🎯 遊戲信息</h3>
            <div class="info-content">
              <div class="info-item">
                <span class="info-label">遊戲狀態:</span>
                <span class="info-value">{{ gameStatus }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">最後落子:</span>
                <span class="info-value">{{ lastMoveText }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">AI思考:</span>
                <span class="info-value">{{ aiThinking ? '🤔 正在思考...' : '✅ 準備就緒' }}</span>
              </div>
            </div>
            
            <!-- 移動歷史 -->
            <div class="move-history">
              <h4>📜 移動歷史</h4>
              <div class="history-list">
                <div 
                  v-for="(move, index) in moveHistory" 
                  :key="index"
                  class="history-item"
                  :class="move.player"
                >
                  <span class="move-number">{{ index + 1 }}</span>
                  <span class="move-player">{{ move.player === 'black' ? '⚫' : '⚪' }}</span>
                  <span class="move-position">{{ formatPosition(move.position) }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 遊戲結果 -->
        <div class="game-result" v-if="gameEnded">
          <div class="result-card card">
            <h2>🎉 遊戲結束！</h2>
            <div class="result-stats">
              <p>⚫ 黑子得分: <strong>{{ blackScore }}</strong></p>
              <p>⚪ 白子得分: <strong>{{ whiteScore }}</strong></p>
              <p>🏆 獲勝者: <strong>{{ winner }}</strong></p>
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
import { ref, computed, watch } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameEnded = ref(false)
const currentPlayer = ref('black')
const turn = ref(0)
const board = ref([])
const lastMove = ref(null)
const moveHistory = ref([])
const moveNumbers = ref({})
const aiThinking = ref(false)

// 分數統計
const blackScore = ref(0)
const whiteScore = ref(0)
const blackStones = ref(0)
const whiteStones = ref(0)

// 棋盤大小
const BOARD_SIZE = 9

// 初始化棋盤
const initBoard = () => {
  board.value = Array(BOARD_SIZE * BOARD_SIZE).fill(null)
  moveHistory.value = []
  moveNumbers.value = {}
  lastMove.value = null
  turn.value = 0
  blackScore.value = 0
  whiteScore.value = 0
  blackStones.value = 0
  whiteStones.value = 0
  currentPlayer.value = 'black'
}

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  gameEnded.value = false
  initBoard()
}

// 檢查是否為有效移動
const isValidMove = (position) => {
  if (board.value[position] !== null) return false
  if (currentPlayer.value !== 'black') return false
  
  // 簡單的規則檢查（這裡簡化處理）
  return true
}

// 玩家移動
const makeMove = async (position) => {
  if (!isValidMove(position)) return
  
  // 玩家落子
  board.value[position] = 'black'
  blackStones.value++
  lastMove.value = position
  moveNumbers.value[position] = turn.value + 1
  moveHistory.value.push({
    player: 'black',
    position: position
  })
  
  turn.value++
  currentPlayer.value = 'white'
  
  // AI移動
  aiThinking.value = true
  await new Promise(resolve => setTimeout(resolve, 1000 + Math.random() * 1000))
  
  const aiMove = generateAIMove()
  if (aiMove !== null) {
    board.value[aiMove] = 'white'
    whiteStones.value++
    lastMove.value = aiMove
    moveNumbers.value[aiMove] = turn.value + 1
    moveHistory.value.push({
      player: 'white',
      position: aiMove
    })
    
    turn.value++
    currentPlayer.value = 'black'
  }
  
  aiThinking.value = false
  
  // 檢查遊戲結束
  checkGameEnd()
}

// 生成AI移動
const generateAIMove = () => {
  const emptyPositions = board.value
    .map((cell, index) => ({ cell, index }))
    .filter(({ cell }) => cell === null)
    .map(({ index }) => index)
  
  if (emptyPositions.length === 0) return null
  
  // 簡單的AI策略：隨機選擇位置
  return emptyPositions[Math.floor(Math.random() * emptyPositions.length)]
}

// 放棄回合
const passTurn = () => {
  if (currentPlayer.value !== 'black') return
  
  currentPlayer.value = 'white'
  turn.value++
  
  // AI也放棄回合
  setTimeout(() => {
    currentPlayer.value = 'black'
    turn.value++
  }, 500)
}

// 檢查遊戲結束
const checkGameEnd = () => {
  const emptyCount = board.value.filter(cell => cell === null).length
  
  if (emptyCount <= 5 || turn.value >= 50) {
    endGame()
  }
}

// 結束遊戲
const endGame = () => {
  gameEnded.value = true
  calculateScore()
}

// 計算分數
const calculateScore = () => {
  blackScore.value = blackStones.value + Math.floor(Math.random() * 10)
  whiteScore.value = whiteStones.value + Math.floor(Math.random() * 10)
}

// 重新開始遊戲
const restartGame = () => {
  initBoard()
}

// 再玩一次
const playAgain = () => {
  gameStarted.value = false
  gameEnded.value = false
}

// 格式化位置
const formatPosition = (position) => {
  const row = Math.floor(position / BOARD_SIZE) + 1
  const col = (position % BOARD_SIZE) + 1
  return `${row}-${col}`
}

// 計算屬性
const gameStatus = computed(() => {
  if (gameEnded.value) return '遊戲結束'
  if (aiThinking.value) return 'AI思考中'
  return '進行中'
})

const lastMoveText = computed(() => {
  if (lastMove.value === null) return '無'
  return formatPosition(lastMove.value)
})

const winner = computed(() => {
  if (blackScore.value > whiteScore.value) return '⚫ 黑子獲勝！'
  if (whiteScore.value > blackScore.value) return '⚪ 白子獲勝！'
  return '🤝 平局！'
})

const aiFeedback = computed(() => {
  if (blackScore.value > whiteScore.value) {
    return '哇！你的棋藝真的很厲害！我學到了很多，下次我會更強的！🏆'
  } else if (whiteScore.value > blackScore.value) {
    return '哈哈，這次我贏了！不過你也很厲害，我們下次再戰！😊'
  } else {
    return '真是精彩的對局！我們勢均力敵，下次再來一場吧！🤝'
  }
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
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

// 遊戲狀態
.game-status {
  height: fit-content;
}

.status-info {
  margin-bottom: 1.5rem;
  
  .status-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
    padding: 0.5rem;
    background: var(--bg-tertiary);
    border-radius: 6px;
    
    .label {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }
    
    .value {
      font-weight: bold;
      
      &.black {
        color: #333;
      }
      
      &.white {
        color: #fff;
      }
    }
  }
}

.game-controls {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  
  .restart-btn {
    background: var(--secondary-color);
  }
  
  .pass-btn {
    background: var(--accent-color);
  }
}

// 圍棋棋盤
.go-board {
  display: flex;
  justify-content: center;
  align-items: center;
}

.board-container {
  position: relative;
  background: #DEB887;
  border: 3px solid #8B4513;
  border-radius: 8px;
  padding: 20px;
}

.board-grid {
  display: grid;
  grid-template-columns: repeat(9, 1fr);
  gap: 0;
  width: 400px;
  height: 400px;
  background: #DEB887;
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-image: 
      linear-gradient(to right, #8B4513 1px, transparent 1px),
      linear-gradient(to bottom, #8B4513 1px, transparent 1px);
    background-size: 50px 50px;
    pointer-events: none;
  }
}

.board-cell {
  width: 50px;
  height: 50px;
  position: relative;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  
  &:hover {
    background: rgba(255, 255, 255, 0.2);
    border-radius: 50%;
  }
  
  &.valid-move::before {
    content: '';
    position: absolute;
    width: 20px;
    height: 20px;
    background: rgba(0, 255, 136, 0.3);
    border-radius: 50%;
    animation: pulse 1s ease-in-out infinite;
  }
  
  &.last-move::after {
    content: '';
    position: absolute;
    width: 30px;
    height: 30px;
    border: 2px solid var(--accent-color);
    border-radius: 50%;
    animation: glow 2s ease-in-out infinite;
  }
}

.stone {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  position: relative;
  z-index: 2;
  
  .black-stone & {
    background: radial-gradient(circle at 30% 30%, #666, #333);
    box-shadow: 2px 2px 4px rgba(0,0,0,0.5);
  }
  
  .white-stone & {
    background: radial-gradient(circle at 30% 30%, #fff, #ccc);
    box-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  }
}

.move-number {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 0.8rem;
  font-weight: bold;
  color: var(--text-primary);
  z-index: 3;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.8);
}

// 遊戲信息
.game-info {
  height: fit-content;
  
  h3 {
    color: var(--secondary-color);
    margin-bottom: 1.5rem;
    text-align: center;
  }
}

.info-content {
  margin-bottom: 2rem;
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  
  .info-label {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
  
  .info-value {
    color: var(--text-primary);
    font-weight: 500;
  }
}

// 移動歷史
.move-history {
  h4 {
    color: var(--text-primary);
    margin-bottom: 1rem;
  }
}

.history-list {
  max-height: 200px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  margin-bottom: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  
  &.black {
    border-left: 3px solid #333;
  }
  
  &.white {
    border-left: 3px solid #fff;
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
    font-size: 0.9rem;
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
  .game-play {
    grid-template-columns: 1fr;
  }
  
  .game-nav .container {
    flex-direction: column;
    gap: 1rem;
  }
  
  .board-grid {
    width: 300px;
    height: 300px;
  }
  
  .board-cell {
    width: 33.33px;
    height: 33.33px;
  }
  
  .stone {
    width: 30px;
    height: 30px;
  }
  
  .result-actions {
    flex-direction: column;
  }
}
</style> 