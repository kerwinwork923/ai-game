<template>
  <div class="tetris-page">
    <!-- 背景效果 -->
    <div class="background-effects">
      <div class="grid-lines"></div>
      <div class="floating-particles" v-for="i in 30" :key="i"></div>
    </div>
    
    <!-- 遊戲標題 -->
    <div class="game-header">
      <button class="back-btn" @click="$router.push('/')">
        <span class="back-icon">←</span>
        <span class="back-text">返回首頁</span>
      </button>
      <h1 class="game-title">
        <span class="title-glow">AI</span>
        <span class="title-text">俄羅斯方塊</span>
      </h1>
      <p class="game-subtitle">科技版 · AI 對戰體驗</p>
    </div>
    
    <!-- 遊戲模式選擇 -->
    <div class="game-mode-selector" v-if="!gameStarted">
      <h2 class="mode-title">選擇遊戲模式</h2>
      <div class="mode-buttons">
        <button class="mode-btn" @click="selectMode('single')">
          <div class="mode-icon">🎮</div>
          <div class="mode-info">
            <h3>單人模式</h3>
            <p>經典俄羅斯方塊體驗</p>
          </div>
        </button>
        <button class="mode-btn" @click="selectMode('ai')">
          <div class="mode-icon">🤖</div>
          <div class="mode-info">
            <h3>AI 對戰</h3>
            <p>與智能 AI 對手競賽</p>
          </div>
        </button>
      </div>
    </div>
    
    <!-- 遊戲主界面 -->
    <div class="game-main" v-if="gameStarted">
      <!-- 遊戲控制 -->
      <div class="game-controls">
        <div class="control-group">
          <button class="control-btn" @click="startGame" :disabled="gameState.isPlaying">
            <span class="btn-icon">▶️</span>
            <span class="btn-text">開始遊戲</span>
          </button>
          <button class="control-btn" @click="pauseGame" :disabled="!gameState.isPlaying">
            <span class="btn-icon">⏸️</span>
            <span class="btn-text">暫停</span>
          </button>
          <button class="control-btn" @click="resetGame">
            <span class="btn-icon">🔄</span>
            <span class="btn-text">重置</span>
          </button>
        </div>
        
        <div class="difficulty-selector" v-if="gameMode === 'ai'">
          <label class="difficulty-label">AI 難度：</label>
          <select v-model="aiDifficulty" class="difficulty-select">
            <option value="easy">簡單</option>
            <option value="medium">中等</option>
            <option value="hard">困難</option>
          </select>
        </div>
      </div>
      
      <!-- 遊戲區域 -->
      <div class="game-container" :class="{ 'single-mode': gameMode !== 'ai' }">
        <!-- 玩家遊戲板 -->
        <div class="player-board-section">
          <h3 class="board-title">玩家</h3>
          <div class="game-board" ref="playerBoard">
            <div class="board-grid">
              <div 
                v-for="(row, y) in playerBoard" 
                :key="y" 
                class="board-row"
              >
                <div 
                  v-for="(cell, x) in row" 
                  :key="x" 
                  class="board-cell"
                  :class="{
                    'filled': cell,
                    'current-piece': isCurrentPiece(x, y, 'player'),
                    'ghost-piece': isGhostPiece(x, y, 'player'),
                    'line-clear': isLineClear(y, 'player')
                  }"
                  :style="cell ? { backgroundColor: cell, boxShadow: `0 0 8px ${cell}` } : {}"
                ></div>
              </div>
            </div>
            
            <!-- 當前方塊 -->
            <div class="current-piece" v-if="playerPiece">
              <div 
                v-for="(block, index) in playerPiece.blocks" 
                :key="index"
                class="piece-block"
                :style="getBlockStyle(block, 'player')"
              ></div>
            </div>
            
            <!-- 遊戲結束遮罩 -->
            <div class="game-overlay" v-if="gameState.isGameOver">
              <div class="game-over-content">
                <h2 class="game-over-title">遊戲結束</h2>
                <p class="game-over-score">玩家分數：{{ playerScore }}</p>
                <p class="game-over-score" v-if="gameMode === 'ai'">AI 分數：{{ aiScore }}</p>
                <p class="game-over-result" v-if="gameMode === 'ai'">
                  {{ getGameResult() }}
                </p>
                <button class="restart-btn" @click="resetGame">重新開始</button>
              </div>
            </div>
          </div>
        </div>
        
        <!-- AI 遊戲板 (對戰模式) -->
        <div class="ai-board-section" v-if="gameMode === 'ai'">
          <h3 class="board-title">AI 對手</h3>
          <div class="game-board ai-board">
            <div class="board-grid">
              <div 
                v-for="(row, y) in aiBoard" 
                :key="y" 
                class="board-row"
              >
                <div 
                  v-for="(cell, x) in row" 
                  :key="x" 
                  class="board-cell"
                  :class="{
                    'filled': cell,
                    'current-piece': isCurrentPiece(x, y, 'ai'),
                    'ghost-piece': isGhostPiece(x, y, 'ai'),
                    'line-clear': isLineClear(y, 'ai')
                  }"
                  :style="cell ? { backgroundColor: cell, boxShadow: `0 0 8px ${cell}` } : {}"
                ></div>
              </div>
            </div>
            
            <!-- AI 當前方塊 -->
            <div class="current-piece" v-if="aiPiece">
              <div 
                v-for="(block, index) in aiPiece.blocks" 
                :key="index"
                class="piece-block"
                :style="getBlockStyle(block, 'ai')"
              ></div>
            </div>
          </div>
        </div>
        
        <!-- 遊戲信息面板 -->
        <div class="game-info-panel">
          <!-- 分數對比 -->
          <div class="score-comparison" v-if="gameMode === 'ai'">
            <div class="score-card player-score">
              <div class="score-icon">👤</div>
              <div class="score-info">
                <div class="score-label">玩家</div>
                <div class="score-value">{{ playerScore }}</div>
              </div>
            </div>
            <div class="score-card ai-score">
              <div class="score-icon">🤖</div>
              <div class="score-info">
                <div class="score-label">AI</div>
                <div class="score-value">{{ aiScore }}</div>
              </div>
            </div>
          </div>
          
          <!-- 玩家統計 -->
          <div class="player-stats">
            <div class="stat-card">
              <div class="stat-icon">📈</div>
              <div class="stat-content">
                <div class="stat-label">等級</div>
                <div class="stat-value">{{ playerLevel }}</div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">🧱</div>
              <div class="stat-content">
                <div class="stat-label">消除行數</div>
                <div class="stat-value">{{ playerLinesCleared }}</div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">⚡</div>
              <div class="stat-content">
                <div class="stat-label">速度</div>
                <div class="stat-value">{{ playerSpeed }}ms</div>
              </div>
            </div>
          </div>
          
          <!-- 下一個方塊預覽 -->
          <div class="next-piece-section">
            <h3 class="section-title">下一個方塊</h3>
            <div class="next-piece-display">
              <div 
                v-for="(block, index) in playerNextPiece?.blocks || []" 
                :key="index"
                class="next-piece-block"
                :style="getNextBlockStyle(block, 'player')"
              ></div>
            </div>
          </div>
          
          <!-- 操作說明 -->
          <div class="controls-section">
            <h3 class="section-title">操作說明</h3>
            <div class="control-list">
              <div class="control-item">
                <span class="control-key">←→</span>
                <span class="control-desc">左右移動</span>
              </div>
              <div class="control-item">
                <span class="control-key">↓</span>
                <span class="control-desc">快速下降</span>
              </div>
              <div class="control-item">
                <span class="control-key">↑</span>
                <span class="control-desc">旋轉方塊</span>
              </div>
              <div class="control-item">
                <span class="control-key">空格</span>
                <span class="control-desc">硬降到底部</span>
              </div>
              <div class="control-item">
                <span class="control-key">P</span>
                <span class="control-desc">暫停遊戲</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameMode = ref('single')
const aiDifficulty = ref('medium')

const gameState = reactive({
  isPlaying: false,
  isPaused: false,
  isGameOver: false
})

// 玩家數據
const playerBoard = ref(Array(20).fill().map(() => Array(10).fill(0)))
const playerPiece = ref(null)
const playerNextPiece = ref(null)
const playerScore = ref(0)
const playerLevel = ref(1)
const playerLinesCleared = ref(0)
const playerSpeed = ref(1000)

// AI 數據
const aiBoard = ref(Array(20).fill().map(() => Array(10).fill(0)))
const aiPiece = ref(null)
const aiNextPiece = ref(null)
const aiScore = ref(0)
const aiLevel = ref(1)
const aiLinesCleared = ref(0)
const aiSpeed = ref(1000)

// 方塊類型定義
const pieceTypes = {
  I: {
    blocks: [[0, 0], [0, 1], [0, 2], [0, 3]],
    color: '#00d4ff'
  },
  O: {
    blocks: [[0, 0], [0, 1], [1, 0], [1, 1]],
    color: '#ff00ff'
  },
  T: {
    blocks: [[0, 1], [1, 0], [1, 1], [1, 2]],
    color: '#00ff88'
  },
  S: {
    blocks: [[0, 1], [0, 2], [1, 0], [1, 1]],
    color: '#ff8800'
  },
  Z: {
    blocks: [[0, 0], [0, 1], [1, 1], [1, 2]],
    color: '#ff0088'
  },
  J: {
    blocks: [[0, 0], [1, 0], [1, 1], [1, 2]],
    color: '#0088ff'
  },
  L: {
    blocks: [[0, 2], [1, 0], [1, 1], [1, 2]],
    color: '#ffff00'
  }
}

// 遊戲模式選擇
const selectMode = (mode) => {
  gameMode.value = mode
  gameStarted.value = true
  initGame()
}

// 初始化遊戲
const initGame = () => {
  // 重置玩家數據
  playerBoard.value = Array(20).fill().map(() => Array(10).fill(0))
  playerPiece.value = null
  playerNextPiece.value = null
  playerScore.value = 0
  playerLevel.value = 1
  playerLinesCleared.value = 0
  playerSpeed.value = 1000
  
  // 重置 AI 數據
  aiBoard.value = Array(20).fill().map(() => Array(10).fill(0))
  aiPiece.value = null
  aiNextPiece.value = null
  aiScore.value = 0
  aiLevel.value = 1
  aiLinesCleared.value = 0
  aiSpeed.value = 1000
  
  // 重置遊戲狀態
  gameState.isPlaying = false
  gameState.isPaused = false
  gameState.isGameOver = false
  
  // 生成初始方塊（先生成下一個，再出塊以保持預覽一致）
  generateNextPiece('player')
  spawnNewPiece('player')
  generateNextPiece('player')
  
  if (gameMode.value === 'ai') {
    generateNextPiece('ai')
    spawnNewPiece('ai')
    generateNextPiece('ai')
  }
}

// 生成新方塊
const spawnNewPiece = (player) => {
  // 優先使用下一個方塊，確保與預覽一致
  const next = player === 'player' ? playerNextPiece.value : aiNextPiece.value
  let pieceDef
  if (next && pieceTypes[next.type]) {
    pieceDef = { type: next.type, blocks: next.blocks.map(b => [...b]), color: next.color }
  } else {
    const pieceKeys = Object.keys(pieceTypes)
    const randomType = pieceKeys[Math.floor(Math.random() * pieceKeys.length)]
    pieceDef = { type: randomType, blocks: pieceTypes[randomType].blocks.map(b => [...b]), color: pieceTypes[randomType].color }
  }
  
  const newPiece = {
    type: pieceDef.type,
    blocks: pieceDef.blocks,
    color: pieceDef.color,
    x: 3,
    y: 0
  }
  
  if (player === 'player') {
    playerPiece.value = newPiece
  } else {
    aiPiece.value = newPiece
  }
  
  // 檢查遊戲是否結束
  if (!canMovePiece(0, 0, player)) {
    gameState.isGameOver = true
    gameState.isPlaying = false
  }
}

// 生成下一個方塊
const generateNextPiece = (player) => {
  const pieceKeys = Object.keys(pieceTypes)
  const randomPiece = pieceKeys[Math.floor(Math.random() * pieceKeys.length)]
  
  const nextPiece = {
    type: randomPiece,
    blocks: pieceTypes[randomPiece].blocks.map(block => [...block]),
    color: pieceTypes[randomPiece].color
  }
  
  if (player === 'player') {
    playerNextPiece.value = nextPiece
  } else {
    aiNextPiece.value = nextPiece
  }
}

// 檢查方塊是否可以移動
const canMovePiece = (deltaX, deltaY, player, rotatedBlocks = null) => {
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  const board = player === 'player' ? playerBoard.value : aiBoard.value
  
  if (!piece || !piece.blocks) return false
  
  const blocks = rotatedBlocks || piece.blocks
  const newX = piece.x + deltaX
  const newY = piece.y + deltaY
  
  for (const block of blocks) {
    const x = newX + block[0]
    const y = newY + block[1]
    
    if (x < 0 || x >= 10 || y >= 20 || (y >= 0 && board[y][x])) {
      return false
    }
  }
  return true
}

// 移動方塊
const movePiece = (deltaX, deltaY, player) => {
  if (!gameState.isPlaying || gameState.isPaused) return
  
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  
  if (!piece) return
  
  if (canMovePiece(deltaX, deltaY, player)) {
    piece.x += deltaX
    piece.y += deltaY
  } else if (deltaY > 0) {
    // 方塊落地，固定到遊戲板
    placePiece(player)
    clearLines(player)
    spawnNewPiece(player)
    generateNextPiece(player)
    if (player === 'ai') aiPlan = null
  }
}

// 旋轉方塊
const rotatePiece = (player) => {
  if (!gameState.isPlaying || gameState.isPaused) return
  
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  
  if (!piece || !piece.blocks) return
  
  const rotatedBlocks = piece.blocks.map(block => [
    -block[1],
    block[0]
  ])
  
  if (canMovePiece(0, 0, player, rotatedBlocks)) {
    piece.blocks = rotatedBlocks
  }
}

// 硬降方塊
const hardDrop = (player) => {
  if (!gameState.isPlaying || gameState.isPaused) return
  
  while (canMovePiece(0, 1, player)) {
    const piece = player === 'player' ? playerPiece.value : aiPiece.value
    piece.y++
  }
  placePiece(player)
  clearLines(player)
  spawnNewPiece(player)
  generateNextPiece(player)
}

// 固定方塊到遊戲板
const placePiece = (player) => {
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  const board = player === 'player' ? playerBoard.value : aiBoard.value
  
  if (!piece || !piece.blocks) return
  
  for (const block of piece.blocks) {
    const x = piece.x + block[0]
    const y = piece.y + block[1]
    
    if (y >= 0 && y < 20 && x >= 0 && x < 10) {
      board[y][x] = piece.color
    }
  }
}

// 清除完整行
const clearLines = (player) => {
  const board = player === 'player' ? playerBoard.value : aiBoard.value
  const linesToClear = []
  
  for (let y = 19; y >= 0; y--) {
    if (board[y] && board[y].every(cell => cell !== 0)) {
      linesToClear.push(y)
    }
  }
  
  if (linesToClear.length > 0) {
    // 更新分數
    const lineScores = [0, 100, 300, 500, 800]
    const score = lineScores[linesToClear.length]
    
    if (player === 'player') {
      playerScore.value += score * playerLevel.value
      playerLinesCleared.value += linesToClear.length
      playerLevel.value = Math.floor(playerLinesCleared.value / 10) + 1
      playerSpeed.value = Math.max(100, 1000 - (playerLevel.value - 1) * 100)
    } else {
      aiScore.value += score * aiLevel.value
      aiLinesCleared.value += linesToClear.length
      aiLevel.value = Math.floor(aiLinesCleared.value / 10) + 1
      aiSpeed.value = Math.max(100, 1000 - (aiLevel.value - 1) * 100)
    }
    
    // 清除行
    for (const lineY of linesToClear) {
      board.splice(lineY, 1)
      board.unshift(Array(10).fill(0))
    }
  }
}

// AI 移動邏輯（規劃型）
let aiPlan = null

const evaluatePlacementHoles = (board) => {
  // 計算空洞數（越少越好）
  let holes = 0
  for (let x = 0; x < 10; x++) {
    let seenBlock = false
    for (let y = 0; y < 20; y++) {
      if (board[y][x]) seenBlock = true
      else if (seenBlock && !board[y][x]) holes++
    }
  }
  return holes
}

const simulatePlace = (board, piece, offsetX, rotations) => {
  // 旋轉
  let blocks = piece.blocks.map(b => [...b])
  for (let r = 0; r < rotations; r++) {
    blocks = blocks.map(b => [-b[1], b[0]])
  }
  // 水平移動
  const testPiece = { x: 3 + offsetX, y: 0, blocks, color: piece.color }
  // 下落到最底
  while (true) {
    const canDown = blocks.every(b => {
      const nx = testPiece.x + b[0]
      const ny = testPiece.y + b[1] + 1
      return nx >= 0 && nx < 10 && ny < 20 && (ny < 0 || !board[ny][nx])
    })
    if (!canDown) break
    testPiece.y++
  }
  // 將方塊放到模擬盤面
  const sim = board.map(row => row.slice())
  for (const b of blocks) {
    const x = testPiece.x + b[0]
    const y = testPiece.y + b[1]
    if (y >= 0 && y < 20 && x >= 0 && x < 10) sim[y][x] = piece.color
  }
  // 清行
  let lines = 0
  for (let y = 19; y >= 0; y--) {
    if (sim[y].every(c => c)) {
      sim.splice(y, 1)
      sim.unshift(Array(10).fill(0))
      lines++
      y++
    }
  }
  return { sim, lines, landingX: testPiece.x, rotations }
}

const planAI = () => {
  if (!aiPiece.value) return null
  const candidates = []
  for (let rot = 0; rot < 4; rot++) {
    for (let dx = -5; dx <= 5; dx++) {
      const res = simulatePlace(aiBoard.value, aiPiece.value, dx, rot)
      const holes = evaluatePlacementHoles(res.sim)
      const score = res.lines * 1000 - holes * 50
      candidates.push({ ...res, score })
    }
  }
  candidates.sort((a, b) => b.score - a.score)
  return candidates[0]
}

const aiMove = () => {
  if (!gameState.isPlaying || gameState.isPaused || !aiPiece.value) return
  if (!aiPlan) aiPlan = planAI()
  if (!aiPlan) return

  // 將當前形狀/位置對齊目標
  // 先旋轉
  if (aiPlan.rotations > 0) {
    rotatePiece('ai')
    aiPlan.rotations--
    return
  }
  // 橫向移動
  const targetX = aiPlan.landingX
  if (aiPiece.value.x < targetX) { movePiece(1, 0, 'ai'); return }
  if (aiPiece.value.x > targetX) { movePiece(-1, 0, 'ai'); return }
  // 位置正確，硬降
  hardDrop('ai')
  aiPlan = null
}

// 遊戲控制
const startGame = () => {
  if (gameState.isGameOver) {
    resetGame()
  }
  
  gameState.isPlaying = true
  gameState.isPaused = false
  gameLoop()
}

const pauseGame = () => {
  if (gameState.isPlaying) {
    gameState.isPaused = !gameState.isPaused
    if (!gameState.isPaused) {
      gameLoop()
    }
  }
}

const resetGame = () => {
  gameState.isPlaying = false
  gameState.isPaused = false
  gameState.isGameOver = false
  initGame()
}

// 遊戲主循環
const gameLoop = () => {
  if (!gameState.isPlaying || gameState.isPaused) return
  
  // 玩家方塊下落
  if (playerPiece.value) {
    movePiece(0, 1, 'player')
  }
  
  // AI 方塊下落和移動
  if (gameMode.value === 'ai' && aiPiece.value) {
    movePiece(0, 1, 'ai')
    // AI 規劃/行動
    aiMove()
  }
  
  if (gameState.isPlaying && !gameState.isPaused) {
    const interval = gameMode.value === 'ai' ? Math.min(playerSpeed.value, aiSpeed.value) : playerSpeed.value
    setTimeout(() => {
      requestAnimationFrame(gameLoop)
    }, interval)
  }
}

// 鍵盤事件處理
const handleKeydown = (event) => {
  if (!gameState.isPlaying || gameState.isGameOver) return
  
  switch (event.code) {
    case 'ArrowLeft':
      event.preventDefault()
      movePiece(-1, 0, 'player')
      break
    case 'ArrowRight':
      event.preventDefault()
      movePiece(1, 0, 'player')
      break
    case 'ArrowDown':
      event.preventDefault()
      movePiece(0, 1, 'player')
      break
    case 'ArrowUp':
      event.preventDefault()
      rotatePiece('player')
      break
    case 'Space':
      event.preventDefault()
      hardDrop('player')
      break
    case 'KeyP':
      event.preventDefault()
      pauseGame()
      break
  }
}

// 計算屬性
const isCurrentPiece = (x, y, player) => {
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  if (!piece || !piece.blocks) return false
  
  return piece.blocks.some(block => 
    piece.x + block[0] === x && 
    piece.y + block[1] === y &&
    x >= 0 && x < 10 && y >= 0 && y < 20
  )
}

const isGhostPiece = (x, y, player) => {
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  if (!piece || !piece.blocks) return false
  
  // 計算幽靈方塊位置
  let ghostY = piece.y
  while (canMovePiece(0, ghostY - piece.y + 1, player)) {
    ghostY++
  }
  
  return piece.blocks.some(block => 
    piece.x + block[0] === x && 
    ghostY + block[1] === y &&
    x >= 0 && x < 10 && y >= 0 && y < 20
  )
}

const isLineClear = (y, player) => {
  const board = player === 'player' ? playerBoard.value : aiBoard.value
  return board[y] && board[y].every(cell => cell !== 0)
}

const getBlockStyle = (block, player) => {
  const piece = player === 'player' ? playerPiece.value : aiPiece.value
  if (!piece || !block) return {}
  
  return {
    left: `${(piece.x + block[0]) * 25}px`,
    top: `${(piece.y + block[1]) * 25}px`,
    backgroundColor: piece.color,
    boxShadow: `0 0 10px ${piece.color}`,
    position: 'absolute'
  }
}

const getNextBlockStyle = (block, player) => {
  const nextPiece = player === 'player' ? playerNextPiece.value : aiNextPiece.value
  if (!nextPiece || !block) return {}
  
  return {
    left: `${(block[0] + 1) * 20}px`,
    top: `${(block[1] + 1) * 20}px`,
    backgroundColor: nextPiece.color,
    boxShadow: `0 0 8px ${nextPiece.color}`,
    position: 'absolute'
  }
}

const getGameResult = () => {
  if (playerScore.value > aiScore.value) {
    return '🎉 玩家獲勝！'
  } else if (aiScore.value > playerScore.value) {
    return '🤖 AI 獲勝！'
  } else {
    return '🤝 平局！'
  }
}

// 生命週期
onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<style lang="scss" scoped>
.tetris-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 50%, #0a0a0a 100%);
  position: relative;
  overflow: hidden;
  padding: 20px;
}

// 背景效果
.background-effects {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.grid-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    linear-gradient(rgba(0, 212, 255, 0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 212, 255, 0.1) 1px, transparent 1px);
  background-size: 50px 50px;
  animation: gridMove 20s linear infinite;
}

.floating-particles {
  position: absolute;
  width: 2px;
  height: 2px;
  background: var(--primary-color);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
  
  @for $i from 1 through 30 {
    &:nth-child(#{$i}) {
      left: random(100) * 1%;
      top: random(100) * 1%;
      animation-delay: random(6000) * 1ms;
      animation-duration: (random(3000) + 3000) * 1ms;
      opacity: random(100) * 0.01;
    }
  }
}

// 遊戲標題
.game-header {
  text-align: center;
  margin-bottom: 30px;
  position: relative;
  z-index: 1;
  
  .back-btn {
    position: absolute;
    left: 0;
    top: 0;
    display: flex;
    align-items: center;
    gap: 8px;
    background: linear-gradient(45deg, var(--secondary-color), var(--accent-color));
    border: none;
    padding: 10px 16px;
    border-radius: 8px;
    color: var(--text-primary);
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    
    &:hover {
      transform: translateX(-5px);
      box-shadow: 0 0 15px var(--secondary-color);
    }
    
    .back-icon {
      font-size: 1.2rem;
    }
  }
}

.game-title {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 10px;
  
  .title-glow {
    background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-shadow: 0 0 20px var(--primary-color);
  }
  
  .title-text {
    color: var(--text-primary);
  }
}

.game-subtitle {
  color: var(--text-secondary);
  font-size: 1.2rem;
  text-shadow: 0 0 10px var(--accent-color);
}

// 遊戲模式選擇
.game-mode-selector {
  max-width: 600px;
  margin: 50px auto;
  text-align: center;
  position: relative;
  z-index: 1;
  
  .mode-title {
    font-size: 2rem;
    color: var(--text-primary);
    margin-bottom: 30px;
    text-shadow: 0 0 15px var(--primary-color);
  }
  
  .mode-buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
  }
  
  .mode-btn {
    background: var(--bg-secondary);
    border: 2px solid var(--border-color);
    border-radius: 16px;
    padding: 30px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
    
    &:hover {
      border-color: var(--primary-color);
      box-shadow: 0 0 30px var(--primary-color);
      transform: translateY(-5px);
    }
    
    .mode-icon {
      font-size: 3rem;
      margin-bottom: 15px;
    }
    
    .mode-info {
      h3 {
        color: var(--text-primary);
        font-size: 1.5rem;
        margin-bottom: 8px;
      }
      
      p {
        color: var(--text-secondary);
        font-size: 1rem;
      }
    }
  }
}

// 遊戲主界面
.game-main {
  position: relative;
  z-index: 1;
}

// 遊戲控制
.game-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.control-group {
  display: flex;
  gap: 10px;
}

.control-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  color: var(--text-primary);
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  
  &:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 0 20px var(--primary-color);
  }
  
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  
  .btn-icon {
    font-size: 1.2rem;
  }
}

.difficulty-selector {
  display: flex;
  align-items: center;
  gap: 10px;
  
  .difficulty-label {
    color: var(--text-secondary);
    font-weight: bold;
  }
  
  .difficulty-select {
    background: var(--bg-tertiary);
    border: 1px solid var(--border-color);
    color: var(--text-primary);
    padding: 8px 12px;
    border-radius: 6px;
    font-size: 14px;
    
    &:focus {
      outline: none;
      border-color: var(--primary-color);
      box-shadow: 0 0 10px var(--primary-color);
    }
  }
}

// 遊戲容器
.game-container {
  display: grid;
  grid-template-columns: 1fr 1fr 300px;
  gap: 30px;
  max-width: 1400px;
  margin: 0 auto;
  
  &.single-mode {
    grid-template-columns: 1fr 300px;
  }
}

// 遊戲板
.player-board-section,
.ai-board-section {
  text-align: center;
  
  .board-title {
    color: var(--text-primary);
    font-size: 1.5rem;
    margin-bottom: 15px;
    text-shadow: 0 0 10px var(--accent-color);
  }
}

.game-board {
  position: relative;
  width: 250px;
  height: 500px;
  background: var(--bg-secondary);
  border: 3px solid var(--primary-color);
  border-radius: 8px;
  box-shadow: 
    0 0 20px var(--primary-color),
    inset 0 0 20px rgba(0, 212, 255, 0.1);
  overflow: hidden;
  margin: 0 auto;
  
  &.ai-board {
    border-color: var(--secondary-color);
    box-shadow: 
      0 0 20px var(--secondary-color),
      inset 0 0 20px rgba(255, 0, 255, 0.1);
  }
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--primary-color), transparent);
    animation: scanLine 3s linear infinite;
    z-index: 5;
  }
}

.board-grid {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.board-row {
  display: flex;
  height: 25px;
}

.board-cell {
  width: 25px;
  height: 25px;
  border: 1px solid rgba(0, 212, 255, 0.2);
  transition: all 0.2s ease;
  
  &.filled {
    background: var(--primary-color);
    box-shadow: 0 0 10px var(--primary-color);
    border-color: var(--primary-color);
  }
  
  &.current-piece {
    background: var(--accent-color);
    box-shadow: 0 0 15px var(--accent-color);
    border-color: var(--accent-color);
  }
  
  &.ghost-piece {
    background: rgba(0, 212, 255, 0.3);
    border-color: rgba(0, 212, 255, 0.5);
  }
  
  &.line-clear {
    animation: lineClear 0.5s ease-out;
  }
}

.current-piece {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.piece-block {
  position: absolute;
  width: 23px;
  height: 23px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 2px;
  transition: all 0.1s ease;
}

// 遊戲結束遮罩
.game-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.game-over-content {
  text-align: center;
  color: var(--text-primary);
  
  .game-over-title {
    font-size: 2rem;
    margin-bottom: 20px;
    color: var(--accent-color);
    text-shadow: 0 0 20px var(--accent-color);
  }
  
  .game-over-score {
    font-size: 1.2rem;
    margin-bottom: 10px;
    color: var(--text-secondary);
  }
  
  .game-over-result {
    font-size: 1.5rem;
    margin-bottom: 20px;
    color: var(--primary-color);
    text-shadow: 0 0 15px var(--primary-color);
  }
  
  .restart-btn {
    background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
    border: none;
    padding: 12px 24px;
    border-radius: 8px;
    color: var(--text-primary);
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 20px var(--primary-color);
    }
  }
}

// 遊戲信息面板
.game-info-panel {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

// 分數對比
.score-comparison {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.score-card {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 15px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 15px;
  transition: all 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
    box-shadow: 0 0 15px var(--primary-color);
  }
  
  &.player-score {
    border-color: var(--primary-color);
  }
  
  &.ai-score {
    border-color: var(--secondary-color);
  }
  
  .score-icon {
    font-size: 2rem;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--bg-tertiary);
    border-radius: 8px;
  }
  
  .score-info {
    flex: 1;
    
    .score-label {
      color: var(--text-secondary);
      font-size: 0.9rem;
      margin-bottom: 5px;
    }
    
    .score-value {
      color: var(--primary-color);
      font-size: 1.5rem;
      font-weight: bold;
      text-shadow: 0 0 10px var(--primary-color);
    }
  }
}

// 玩家統計
.player-stats {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 15px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 15px;
  transition: all 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
    box-shadow: 0 0 15px var(--primary-color);
  }
  
  .stat-icon {
    font-size: 2rem;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--bg-tertiary);
    border-radius: 8px;
  }
  
  .stat-content {
    flex: 1;
    
    .stat-label {
      color: var(--text-secondary);
      font-size: 0.9rem;
      margin-bottom: 5px;
    }
    
    .stat-value {
      color: var(--primary-color);
      font-size: 1.5rem;
      font-weight: bold;
      text-shadow: 0 0 10px var(--primary-color);
    }
  }
}

.section-title {
  color: var(--text-primary);
  font-size: 1.2rem;
  margin-bottom: 15px;
  text-align: center;
  text-shadow: 0 0 10px var(--accent-color);
}

// 下一個方塊預覽
.next-piece-section {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  
  .next-piece-display {
    position: relative;
    width: 100px;
    height: 100px;
    margin: 0 auto;
    background: var(--bg-tertiary);
    border-radius: 8px;
  }
  
  .next-piece-block {
    position: absolute;
    width: 18px;
    height: 18px;
    border: 1px solid rgba(255, 255, 255, 0.5);
    border-radius: 2px;
  }
}

// 操作說明
.controls-section {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  
  .control-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  
  .control-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    
    .control-key {
      background: var(--bg-tertiary);
      border: 1px solid var(--border-color);
      border-radius: 4px;
      padding: 4px 8px;
      font-size: 0.8rem;
      color: var(--primary-color);
      font-weight: bold;
      min-width: 40px;
      text-align: center;
    }
    
    .control-desc {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }
  }
}

// 動畫
@keyframes gridMove {
  0% {
    transform: translate(0, 0);
  }
  100% {
    transform: translate(50px, 50px);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes scanLine {
  0% {
    top: 0;
  }
  100% {
    top: 100%;
  }
}

@keyframes lineClear {
  0% {
    background: var(--accent-color);
    box-shadow: 0 0 20px var(--accent-color);
  }
  100% {
    background: transparent;
    box-shadow: none;
  }
}

// 響應式設計
@media (max-width: 1200px) {
  .game-container {
    grid-template-columns: 1fr 300px;
    
    .ai-board-section {
      display: none;
    }
  }
}

@media (max-width: 768px) {
  .game-container {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .game-controls {
    flex-direction: column;
    gap: 15px;
  }
  
  .control-group {
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .game-title {
    font-size: 2rem;
  }
  
  .game-board {
    width: 200px;
    height: 400px;
  }
  
  .board-cell {
    width: 20px;
    height: 20px;
  }
  
  .piece-block {
    width: 18px;
    height: 18px;
  }
  
  .mode-buttons {
    grid-template-columns: 1fr;
  }
}
</style> 