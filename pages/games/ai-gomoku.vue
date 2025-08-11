<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">⚫ AI五子棋</h1>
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
            <h2>⚫ AI五子棋</h2>
            <p>🤖 與AI進行五子棋對決！先連成五子的一方獲勝～</p>
            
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
                <span>你執黑子先手</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>AI執白子後手</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>先連成五子獲勝</span>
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
                <span class="player-name">⚫ 玩家</span>
                <span class="player-score">{{ playerWins }}</span>
              </div>
              <div class="vs-indicator">VS</div>
              <div class="ai-info">
                <span class="ai-name">⚪ AI</span>
                <span class="ai-score">{{ aiWins }}</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
              <button class="btn undo-btn" @click="undoMove" :disabled="!canUndo">↶ 悔棋</button>
            </div>
          </div>

          <!-- 棋盤區域 -->
          <div class="board-area">
            <div class="board-container card">
              <h3>⚫ 五子棋對決</h3>
              <div class="board-wrapper">
                <canvas 
                  ref="boardCanvas"
                  width="600"
                  height="600"
                  class="board-canvas"
                  @click="handleBoardClick"
                ></canvas>
                
                <!-- 遊戲結束遮罩 -->
                <div class="game-overlay" v-if="gameOver">
                  <div class="game-result">
                    <h2>{{ gameResult.title }}</h2>
                    <p>{{ gameResult.message }}</p>
                    <div class="result-actions">
                      <button class="btn" @click="showGameReplay">📺 查看覆盤</button>
                      <button class="btn" @click="restartGame">🔄 再來一局</button>
                      <button class="btn btn-secondary" @click="newGame">🎮 新遊戲</button>
                    </div>
                  </div>
                </div>
                
                <!-- 覆盤模式 -->
                <div class="replay-overlay" v-if="showReplay">
                  <div class="replay-panel">
                    <h3>📺 遊戲覆盤</h3>
                    <p>查看完整棋盤，分析遊戲過程</p>
                    <div class="replay-actions">
                      <button class="btn" @click="closeReplay">❌ 關閉覆盤</button>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- 當前玩家指示 -->
              <div class="current-player">
                <span class="player-indicator" :class="{ active: currentPlayer === 'player' }">
                  ⚫ 玩家回合
                </span>
                <span class="player-indicator" :class="{ active: currentPlayer === 'ai' }">
                  ⚪ AI回合
                </span>
              </div>
            </div>

            <!-- 遊戲信息 -->
            <div class="game-info card">
              <h3>📊 遊戲信息</h3>
              <div class="info-grid">
                <div class="info-item">
                  <span class="info-label">當前回合</span>
                  <span class="info-value">{{ currentPlayer === 'player' ? '⚫ 玩家' : '⚪ AI' }}</span>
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
                    <span class="move-player">{{ move.player === 'player' ? '⚫' : '⚪' }}</span>
                    <span class="move-position">({{ move.x }}, {{ move.y }})</span>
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
import { ref, computed, onMounted, nextTick, watch } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameOver = ref(false)
const currentPlayer = ref('player')
const moveCount = ref(0)
const playerWins = ref(0)
const aiWins = ref(0)
const difficulty = ref('中級') // 默認中級
const difficultyLevel = ref(2) // 0=初級, 1=中級, 2=高手, 3=大師
const winningPath = ref([]) // 新增：獲勝路徑
const showReplay = ref(false) // 新增：是否顯示覆盤
const replayIndex = ref(0) // 新增：覆盤當前步驟
const replayBoard = ref([]) // 新增：覆盤棋盤

// 難度選項
const difficultyOptions = [
  { name: '初級', level: 0, description: 'AI較為簡單，適合新手' },
  { name: '中級', level: 1, description: 'AI有一定挑戰性' },
  { name: '高手', level: 2, description: 'AI非常智能，極具挑戰' },
  { name: '大師', level: 3, description: 'AI近乎完美，幾乎不可能戰勝' }
]

// 棋盤相關
const boardCanvas = ref(null)
const ctx = ref(null)
const boardSize = 15
const cellSize = 40
const board = ref([])
const moveHistory = ref([])
const canUndo = ref(false)

// 遊戲結果
const gameResult = ref({
  title: '',
  message: ''
})

// 開始遊戲
const startGame = () => {
  console.log('開始五子棋遊戲')
  gameStarted.value = true
  initBoard()
}

// 初始化棋盤
const initBoard = () => {
  console.log('初始化棋盤')
  // 初始化棋盤數據
  board.value = Array(boardSize).fill().map(() => Array(boardSize).fill(null))
  
  // 初始化畫布
  if (boardCanvas.value) {
    console.log('找到畫布元素')
    ctx.value = boardCanvas.value.getContext('2d')
    console.log('ctx:', ctx.value)
    drawBoard()
  } else {
    console.error('找不到畫布元素')
  }
  
  // 重置遊戲狀態
  currentPlayer.value = 'player'
  moveCount.value = 0
  gameOver.value = false
  moveHistory.value = []
  canUndo.value = false
}

// 繪製棋盤
const drawBoard = () => {
  console.log('繪製棋盤')
  if (!ctx.value) {
    console.error('ctx為null，無法繪製棋盤')
    return
  }
  
  // 清空畫布
  ctx.value.clearRect(0, 0, 600, 600)
  
  // 繪製科技感背景
  const gradient = ctx.value.createLinearGradient(0, 0, 600, 600)
  gradient.addColorStop(0, '#0a0a0a')
  gradient.addColorStop(0.5, '#1a1a2e')
  gradient.addColorStop(1, '#16213e')
  ctx.value.fillStyle = gradient
  ctx.value.fillRect(0, 0, 600, 600)
  
  // 繪製網格線 - 科技感
  ctx.value.strokeStyle = '#00d4ff'
  ctx.value.lineWidth = 1
  ctx.value.globalAlpha = 0.3
  
  for (let i = 0; i < boardSize; i++) {
    // 垂直線
    ctx.value.beginPath()
    ctx.value.moveTo(cellSize * (i + 1), cellSize)
    ctx.value.lineTo(cellSize * (i + 1), cellSize * boardSize)
    ctx.value.stroke()
    
    // 水平線
    ctx.value.beginPath()
    ctx.value.moveTo(cellSize, cellSize * (i + 1))
    ctx.value.lineTo(cellSize * boardSize, cellSize * (i + 1))
    ctx.value.stroke()
  }
  
  // 繪製交叉點
  ctx.value.globalAlpha = 0.6
  for (let y = 0; y < boardSize; y++) {
    for (let x = 0; x < boardSize; x++) {
      const centerX = (x + 1) * cellSize
      const centerY = (y + 1) * cellSize
      
      ctx.value.beginPath()
      ctx.value.arc(centerX, centerY, 2, 0, 2 * Math.PI)
      ctx.value.fillStyle = '#00d4ff'
      ctx.value.fill()
    }
  }
  
  ctx.value.globalAlpha = 1
  
  // 繪製棋子
  for (let y = 0; y < boardSize; y++) {
    for (let x = 0; x < boardSize; x++) {
      if (board.value[y][x]) {
        drawStone(x, y, board.value[y][x])
      }
    }
  }
  
  // 繪製獲勝路徑
  if (gameOver.value && winningPath.value.length > 0) {
    drawWinningPath()
  }
  
  console.log('棋盤繪製完成')
}

// 繪製獲勝路徑
const drawWinningPath = () => {
  if (!ctx.value || winningPath.value.length === 0) return
  
  ctx.value.strokeStyle = '#ff6b6b'
  ctx.value.lineWidth = 4
  ctx.value.lineCap = 'round'
  ctx.value.lineJoin = 'round'
  
  // 繪製路徑線條
  ctx.value.beginPath()
  const startPos = winningPath.value[0]
  const startX = (startPos.x + 1) * cellSize
  const startY = (startPos.y + 1) * cellSize
  ctx.value.moveTo(startX, startY)
  
  for (let i = 1; i < winningPath.value.length; i++) {
    const pos = winningPath.value[i]
    const x = (pos.x + 1) * cellSize
    const y = (pos.y + 1) * cellSize
    ctx.value.lineTo(x, y)
  }
  
  ctx.value.stroke()
  
  // 繪製路徑點的高亮效果
  ctx.value.fillStyle = 'rgba(255, 107, 107, 0.3)'
  for (const pos of winningPath.value) {
    const x = (pos.x + 1) * cellSize
    const y = (pos.y + 1) * cellSize
    ctx.value.beginPath()
    ctx.value.arc(x, y, cellSize * 0.5, 0, 2 * Math.PI)
    ctx.value.fill()
  }
}

// 繪製棋子 - 科技感
const drawStone = (x, y, player) => {
  const centerX = (x + 1) * cellSize
  const centerY = (y + 1) * cellSize
  const radius = cellSize * 0.4
  
  // 繪製陰影
  ctx.value.shadowColor = 'rgba(0, 0, 0, 0.5)'
  ctx.value.shadowBlur = 10
  ctx.value.shadowOffsetX = 2
  ctx.value.shadowOffsetY = 2
  
  if (player === 'player') {
    // 黑子 - 科技感
    const gradient = ctx.value.createRadialGradient(
      centerX - radius * 0.3, centerY - radius * 0.3, 0,
      centerX, centerY, radius
    )
    gradient.addColorStop(0, '#00d4ff')
    gradient.addColorStop(0.3, '#0099cc')
    gradient.addColorStop(0.7, '#006699')
    gradient.addColorStop(1, '#003366')
    ctx.value.fillStyle = gradient
    
    // 外圈光暈
    ctx.value.beginPath()
    ctx.value.arc(centerX, centerY, radius + 2, 0, 2 * Math.PI)
    ctx.value.fillStyle = 'rgba(0, 212, 255, 0.3)'
    ctx.value.fill()
  } else {
    // 白子 - 科技感
    const gradient = ctx.value.createRadialGradient(
      centerX - radius * 0.3, centerY - radius * 0.3, 0,
      centerX, centerY, radius
    )
    gradient.addColorStop(0, '#ffffff')
    gradient.addColorStop(0.3, '#e6f3ff')
    gradient.addColorStop(0.7, '#b3d9ff')
    gradient.addColorStop(1, '#80bfff')
    ctx.value.fillStyle = gradient
    
    // 外圈光暈
    ctx.value.beginPath()
    ctx.value.arc(centerX, centerY, radius + 2, 0, 2 * Math.PI)
    ctx.value.fillStyle = 'rgba(255, 255, 255, 0.3)'
    ctx.value.fill()
  }
  
  // 繪製棋子主體
  ctx.value.beginPath()
  ctx.value.arc(centerX, centerY, radius, 0, 2 * Math.PI)
  ctx.value.fill()
  
  // 重置陰影
  ctx.value.shadowColor = 'transparent'
  ctx.value.shadowBlur = 0
  ctx.value.shadowOffsetX = 0
  ctx.value.shadowOffsetY = 0
  
  // 繪製邊框
  ctx.value.strokeStyle = player === 'player' ? '#00d4ff' : '#ffffff'
  ctx.value.lineWidth = 2
  ctx.value.stroke()
  
  // 繪製高光
  ctx.value.beginPath()
  ctx.value.arc(centerX - radius * 0.3, centerY - radius * 0.3, radius * 0.2, 0, 2 * Math.PI)
  ctx.value.fillStyle = 'rgba(255, 255, 255, 0.3)'
  ctx.value.fill()
}

// 處理棋盤點擊
const handleBoardClick = (event) => {
  if (gameOver.value || currentPlayer.value !== 'player') return
  
  const rect = boardCanvas.value.getBoundingClientRect()
  const x = Math.round((event.clientX - rect.left - cellSize) / cellSize)
  const y = Math.round((event.clientY - rect.top - cellSize) / cellSize)
  
  if (x >= 0 && x < boardSize && y >= 0 && y < boardSize && !board.value[y][x]) {
    makeMove(x, y, 'player')
  }
}

// 下棋
const makeMove = (x, y, player) => {
  if (board.value[y][x]) return false
  
  console.log(`${player} 下棋在位置:`, x, y)
  
  // 放置棋子
  board.value[y][x] = player
  moveCount.value++
  
  // 記錄移動
  moveHistory.value.push({ x, y, player })
  canUndo.value = true
  
  // 重新繪製棋盤
  drawBoard()
  
  // 檢查勝利
  if (checkWin(x, y, player)) {
    endGame(player)
    return true
  }
  
  // 檢查平局
  if (moveCount.value === boardSize * boardSize) {
    endGame('draw')
    return true
  }
  
  // 切換玩家
  currentPlayer.value = player === 'player' ? 'ai' : 'player'
  
  // 只有當玩家下棋後才觸發AI回合
  if (currentPlayer.value === 'ai' && player === 'player') {
    setTimeout(() => {
      makeAIMove()
    }, 500)
  }
  
  return true
}

// AI下棋
const makeAIMove = () => {
  console.log('AI開始思考...')
  const move = calculateAIMove()
  console.log('AI計算的移動:', move)
  
  if (move) {
    // 根據難度調整思考時間
    const thinkingTime = getThinkingTime()
    console.log('AI思考時間:', thinkingTime)
    
    setTimeout(() => {
      console.log('AI執行移動:', move.x, move.y)
      makeMove(move.x, move.y, 'ai')
    }, thinkingTime)
  } else {
    console.log('AI沒有找到有效移動')
  }
}

// 計算AI移動 - 大幅改進的智能算法
const calculateAIMove = () => {
  const moves = []
  
  // 檢查所有空位
  for (let y = 0; y < boardSize; y++) {
    for (let x = 0; x < boardSize; x++) {
      if (!board.value[y][x]) {
        const offensiveScore = evaluatePosition(x, y, 'ai')
        const defensiveScore = evaluatePosition(x, y, 'player') * getDefensiveWeight()
        const tacticalScore = evaluateTacticalPosition(x, y, 'ai')
        const strategicScore = difficultyLevel.value >= 2 ? evaluateStrategicPosition(x, y, 'ai') : 0
        const totalScore = offensiveScore + defensiveScore + tacticalScore + strategicScore
        moves.push({ x, y, score: totalScore })
      }
    }
  }
  
  // 按分數排序
  moves.sort((a, b) => b.score - a.score)
  
  // 根據難度等級選擇策略
  switch (difficultyLevel.value) {
    case 0: // 初級 - 較多隨機性，不太防守
      return getRandomMove(moves, 0.8)
    case 1: // 中級 - 平衡策略，適中防守
      return getRandomMove(moves, 0.3)
    case 2: // 高手 - 極少隨機性，極度防守（大幅加強）
      return getRandomMove(moves, 0.001)
    case 3: // 大師 - 完美策略，幾乎不可能戰勝（大幅加強）
      return getPerfectMove(moves)
    default:
      return moves[0]
  }
}

// 完美移動策略 - 幾乎不可能戰勝
const getPerfectMove = (moves) => {
  if (moves.length === 0) return null
  
  // 完美策略：99.8%機率選擇最佳位置，0.2%機率選擇次優位置
  if (Math.random() < 0.998) {
    return moves[0] // 99.8%機率選擇最佳位置
  } else if (moves.length > 1) {
    return moves[1] // 0.2%機率選擇次優位置
  }
  
  return moves[0]
}

// 獲取防守權重 - 大幅改進
const getDefensiveWeight = () => {
  switch (difficultyLevel.value) {
    case 0: return 0.3 // 初級不太防守
    case 1: return 1.2 // 中級適中防守
    case 2: return 4.5 // 高手極度防守（大幅加強）
    case 3: return 6.0 // 大師完美防守，幾乎不可能突破（大幅加強）
    default: return 1.0
  }
}

// 獲取隨機移動（帶權重）
const getRandomMove = (moves, randomness) => {
  if (moves.length === 0) return null
  
  // 如果隨機性很高，直接隨機選擇
  if (Math.random() < randomness) {
    const randomIndex = Math.floor(Math.random() * Math.min(10, moves.length))
    return moves[randomIndex]
  }
  
  // 否則使用加權隨機選擇
  const topMoves = moves.slice(0, Math.min(5, moves.length))
  const weights = topMoves.map((_, index) => Math.pow(0.8, index))
  const totalWeight = weights.reduce((sum, weight) => sum + weight, 0)
  
  let random = Math.random() * totalWeight
  for (let i = 0; i < topMoves.length; i++) {
    random -= weights[i]
    if (random <= 0) {
      return topMoves[i]
    }
  }
  
  return topMoves[0]
}

// 評估位置分數 - 大幅改進的評估函數
const evaluatePosition = (x, y, player) => {
  let score = 0
  
  // 檢查四個方向
  const directions = [
    [1, 0], [0, 1], [1, 1], [1, -1]
  ]
  
  for (const [dx, dy] of directions) {
    const lineScore = evaluateLine(x, y, dx, dy, player)
    score += lineScore
  }
  
  // 位置加成（根據難度調整）
  const centerDistance = Math.abs(x - 7) + Math.abs(y - 7)
  const positionBonus = Math.max(0, 14 - centerDistance) * getPositionWeight()
  score += positionBonus
  
  // 高級難度會考慮更多戰術因素
  if (difficultyLevel.value >= 2) {
    score += evaluateTacticalPosition(x, y, player)
  }
  
  // 大師級別會考慮更深層的戰略
  if (difficultyLevel.value >= 3) {
    score += evaluateStrategicPosition(x, y, player)
  }
  
  return score
}

// 獲取位置權重
const getPositionWeight = () => {
  switch (difficultyLevel.value) {
    case 0: return 1 // 初級不太重視位置
    case 1: return 4 // 中級適中重視
    case 2: return 20 // 高手極度重視位置（大幅加強）
    case 3: return 30 // 大師完美重視位置（大幅加強）
    default: return 2
  }
}

// 評估戰略位置（大師級別專用）- 大幅改進
const evaluateStrategicPosition = (x, y, player) => {
  let strategicScore = 0
  
  // 檢查是否會形成多個威脅
  const threatCount = countThreats(x, y, player)
  strategicScore += threatCount * 500 // 大幅加強威脅檢測
  
  // 檢查是否會阻止對手形成威脅
  const opponentThreats = countThreats(x, y, player === 'ai' ? 'player' : 'ai')
  strategicScore += opponentThreats * 800 // 大幅加強防守
  
  // 檢查是否會形成活四
  if (hasLiveFour(x, y, player)) {
    strategicScore += 50000 // 大幅加強
  }
  
  // 檢查是否會形成雙活三
  if (hasDoubleLiveThree(x, y, player)) {
    strategicScore += 20000 // 大幅加強
  }
  
  // 檢查是否會形成活三
  if (hasLiveThree(x, y, player)) {
    strategicScore += 5000 // 大幅加強
  }
  
  // 檢查是否會阻止對手形成活四
  if (hasLiveFour(x, y, player === 'ai' ? 'player' : 'ai')) {
    strategicScore += 40000 // 大幅加強
  }
  
  return strategicScore
}

// 計算威脅數量
const countThreats = (x, y, player) => {
  let threats = 0
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (evaluateLine(x, y, dx, dy, player) > 100) {
      threats++
    }
  }
  
  return threats
}

// 檢查是否形成活四
const hasLiveFour = (x, y, player) => {
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isLiveFour(x, y, dx, dy, player)) {
      return true
    }
  }
  
  return false
}

// 檢查是否形成活三
const hasLiveThree = (x, y, player) => {
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isLiveThree(x, y, dx, dy, player)) {
      return true
    }
  }
  
  return false
}

// 檢查是否形成雙活三
const hasDoubleLiveThree = (x, y, player) => {
  let liveThreeCount = 0
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isLiveThree(x, y, dx, dy, player)) {
      liveThreeCount++
      if (liveThreeCount >= 2) return true
    }
  }
  
  return false
}

// 檢查是否形成活四
const isLiveFour = (x, y, dx, dy, player) => {
  // 臨時放置棋子
  const originalValue = board.value[y][x]
  board.value[y][x] = player
  
  let count = 1
  let blocked = 0
  
  // 正向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x + dx * i
    const ny = y + dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 反向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x - dx * i
    const ny = y - dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 恢復原始狀態
  board.value[y][x] = originalValue
  
  return count === 4 && blocked === 0
}

// 評估戰術位置（高級難度專用）- 大幅改進
const evaluateTacticalPosition = (x, y, player) => {
  let tacticalScore = 0
  
  // 檢查是否在邊緣（通常不利）
  if (x === 0 || x === 14 || y === 0 || y === 14) {
    tacticalScore -= 20 // 加強邊緣懲罰
  }
  
  // 檢查是否在角落（更不利）
  if ((x === 0 || x === 14) && (y === 0 || y === 14)) {
    tacticalScore -= 40 // 加強角落懲罰
  }
  
  // 檢查是否會形成活三
  const liveThreeScore = evaluateLiveThree(x, y, player)
  tacticalScore += liveThreeScore * 8 // 大幅加強活三價值
  
  // 檢查是否會形成死四（被阻擋的四子）
  const deadFourScore = evaluateDeadFour(x, y, player)
  tacticalScore += deadFourScore * 2 // 加強死四價值
  
  // 檢查是否會形成活二
  const liveTwoScore = evaluateLiveTwo(x, y, player)
  tacticalScore += liveTwoScore * 2 // 新增活二評估
  
  return tacticalScore
}

// 評估死四
const evaluateDeadFour = (x, y, player) => {
  let deadFourCount = 0
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isDeadFour(x, y, dx, dy, player)) {
      deadFourCount++
    }
  }
  
  return deadFourCount * 100
}

// 檢查是否形成死四
const isDeadFour = (x, y, dx, dy, player) => {
  // 臨時放置棋子
  const originalValue = board.value[y][x]
  board.value[y][x] = player
  
  let count = 1
  let blocked = 0
  
  // 正向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x + dx * i
    const ny = y + dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 反向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x - dx * i
    const ny = y - dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 恢復原始狀態
  board.value[y][x] = originalValue
  
  return count === 4 && blocked === 1
}

// 評估活三（高級戰術）
const evaluateLiveThree = (x, y, player) => {
  let liveThreeCount = 0
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isLiveThree(x, y, dx, dy, player)) {
      liveThreeCount++
    }
  }
  
  return liveThreeCount * 50
}

// 評估活二（新增）
const evaluateLiveTwo = (x, y, player) => {
  let liveTwoCount = 0
  const directions = [[1, 0], [0, 1], [1, 1], [1, -1]]
  
  for (const [dx, dy] of directions) {
    if (isLiveTwo(x, y, dx, dy, player)) {
      liveTwoCount++
    }
  }
  
  return liveTwoCount * 100
}

// 檢查是否形成活二
const isLiveTwo = (x, y, dx, dy, player) => {
  // 臨時放置棋子
  const originalValue = board.value[y][x]
  board.value[y][x] = player
  
  let count = 1
  let blocked = 0
  
  // 正向檢查
  for (let i = 1; i < 3; i++) {
    const nx = x + dx * i
    const ny = y + dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 反向檢查
  for (let i = 1; i < 3; i++) {
    const nx = x - dx * i
    const ny = y - dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 恢復原始狀態
  board.value[y][x] = originalValue
  
  return count === 2 && blocked === 0
}

// 檢查是否形成活三
const isLiveThree = (x, y, dx, dy, player) => {
  // 臨時放置棋子
  const originalValue = board.value[y][x]
  board.value[y][x] = player
  
  let count = 1
  let blocked = 0
  
  // 正向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x + dx * i
    const ny = y + dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 反向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x - dx * i
    const ny = y - dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      break
    } else {
      blocked++
      break
    }
  }
  
  // 恢復原始狀態
  board.value[y][x] = originalValue
  
  return count === 3 && blocked === 0
}

// 評估一條線 - 大幅改進的評估邏輯
const evaluateLine = (x, y, dx, dy, player) => {
  let count = 1
  let blocked = 0
  let space = 0
  
  // 正向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x + dx * i
    const ny = y + dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      space++
      break
    } else {
      blocked++
      break
    }
  }
  
  // 反向檢查
  for (let i = 1; i < 5; i++) {
    const nx = x - dx * i
    const ny = y - dy * i
    if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize) {
      blocked++
      break
    }
    if (board.value[ny][nx] === player) {
      count++
    } else if (board.value[ny][nx] === null) {
      space++
      break
    } else {
      blocked++
      break
    }
  }
  
  // 根據難度調整評分
  return calculateLineScore(count, blocked, space)
}

// 計算線條分數 - 改進
const calculateLineScore = (count, blocked, space) => {
  const baseScore = getBaseScore(count, blocked)
  const difficultyMultiplier = getDifficultyMultiplier()
  
  return baseScore * difficultyMultiplier
}

// 獲取基礎分數 - 改進
const getBaseScore = (count, blocked) => {
  if (count >= 5) return 1000000 // 必勝
  if (count === 4 && blocked === 0) return 100000 // 必勝威脅（加強）
  if (count === 4 && blocked === 1) return 10000 // 強威脅（加強）
  if (count === 3 && blocked === 0) return 5000 // 強威脅（加強）
  if (count === 3 && blocked === 1) return 500 // 中等威脅（加強）
  if (count === 2 && blocked === 0) return 150 // 中等威脅
  if (count === 2 && blocked === 1) return 15 // 弱威脅
  
  return count
}

// 獲取難度倍數 - 改進
const getDifficultyMultiplier = () => {
  switch (difficultyLevel.value) {
    case 0: return 0.3 // 初級大幅降低評分
    case 1: return 1.0 // 中級正常評分
    case 2: return 4.0 // 高手大幅提高評分（大幅加強）
    case 3: return 6.0 // 大師極度提高評分（大幅加強）
    default: return 1.0
  }
}

// 獲取AI思考時間
const getThinkingTime = () => {
  switch (difficultyLevel.value) {
    case 0: return 200 + Math.random() * 400 // 初級：0.2-0.6秒
    case 1: return 600 + Math.random() * 600 // 中級：0.6-1.2秒
    case 2: return 1000 + Math.random() * 800 // 高手：1.0-1.8秒
    case 3: return 1200 + Math.random() * 800 // 大師：1.2-2.0秒
    default: return 800 + Math.random() * 700
  }
}

// 檢查勝利
const checkWin = (x, y, player) => {
  const directions = [
    [1, 0], [0, 1], [1, 1], [1, -1]
  ]
  
  for (const [dx, dy] of directions) {
    let count = 1
    let path = [{x, y}] // 記錄路徑
    
    // 正向檢查
    for (let i = 1; i < 5; i++) {
      const nx = x + dx * i
      const ny = y + dy * i
      if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize || board.value[ny][nx] !== player) {
        break
      }
      count++
      path.push({x: nx, y: ny})
    }
    
    // 反向檢查
    for (let i = 1; i < 5; i++) {
      const nx = x - dx * i
      const ny = y - dy * i
      if (nx < 0 || nx >= boardSize || ny < 0 || ny >= boardSize || board.value[ny][nx] !== player) {
        break
      }
      count++
      path.unshift({x: nx, y: ny})
    }
    
    if (count >= 5) {
      winningPath.value = path // 記錄獲勝路徑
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
      message: '你成功連成五子，戰勝了AI！'
    }
  } else if (winner === 'ai') {
    aiWins.value++
    gameResult.value = {
      title: '🤖 AI獲勝！',
      message: 'AI成功連成五子，下次再挑戰吧！'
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
  winningPath.value = [] // 清空獲勝路徑
  initBoard()
}

// 新遊戲
const newGame = () => {
  winningPath.value = [] // 清空獲勝路徑
  gameStarted.value = false
  playerWins.value = 0
  aiWins.value = 0
  showReplay.value = false
  replayIndex.value = 0
}

// 顯示遊戲覆盤
const showGameReplay = () => {
  showReplay.value = true
}

// 關閉覆盤
const closeReplay = () => {
  showReplay.value = false
}

// 悔棋
const undoMove = () => {
  if (moveHistory.value.length === 0 || currentPlayer.value === 'ai') return
  
  // 移除最後兩步（玩家和AI的移動）
  for (let i = 0; i < 2 && moveHistory.value.length > 0; i++) {
    const lastMove = moveHistory.value.pop()
    board.value[lastMove.y][lastMove.x] = null
    moveCount.value--
  }
  
  currentPlayer.value = 'player'
  canUndo.value = moveHistory.value.length > 0
  drawBoard()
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
  console.log('五子棋組件掛載')
})

// 監聽遊戲狀態變化
watch(gameStarted, (newValue) => {
  if (newValue) {
    console.log('遊戲開始，初始化畫布')
    nextTick(() => {
      if (boardCanvas.value) {
        console.log('找到畫布元素，初始化ctx')
        ctx.value = boardCanvas.value.getContext('2d')
        console.log('ctx初始化完成:', ctx.value)
        drawBoard()
      } else {
        console.error('遊戲開始時找不到畫布元素')
      }
    })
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

.board-area {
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

.board-canvas {
  border: 3px solid #333;
  border-radius: 12px;
  cursor: pointer;
  transition: border-color 0.3s ease;
  background: #f4d03f;
  display: block;
  max-width: 100%;
  height: auto;
  
  &:hover {
    border-color: #00d4ff;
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

.replay-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  z-index: 1000;
}

.replay-panel {
  background: linear-gradient(135deg, var(--bg-secondary), var(--bg-tertiary));
  border: 2px solid var(--primary-color);
  border-radius: 15px;
  padding: 2rem;
  max-width: 500px;
  width: 90%;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  
  h3 {
    color: var(--primary-color);
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
  }
}

.replay-panel p {
  color: var(--text-secondary);
  margin-bottom: 1.5rem;
}

.replay-actions {
  display: flex;
  justify-content: center;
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
    border-left: 3px solid #000;
  }
  
  &.ai {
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
  }
}

@media (max-width: 768px) {
  .board-area {
    grid-template-columns: 1fr;
  }
  
  .board-canvas {
    width: 100%;
    max-width: 400px;
    height: auto;
  }
}
</style> 