<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🐍 AI貪食蛇</h1>
        <div class="game-stats">
          <span class="stat">分數: {{ score }}</span>
          <span class="stat">長度: {{ snakeLength }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <p>Debug: gameStarted = {{ gameStarted }}</p>
          <div class="intro-card card">
            <h2>🐍 AI貪食蛇</h2>
            <div class="robot-preview">
              <RobotAvatar size="large" mood="excited" />
            </div>
            <p>🚀 控制AI蛇在賽博朋克世界中覓食，挑戰無限成長！</p>
            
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
                <span>使用方向鍵控制蛇</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>吃食物增加分數</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>避免撞牆和撞到自己</span>
              </div>
            </div>
            <!-- 遊戲模式選擇 -->
            <div class="game-mode-selection">
              <h3>🎮 選擇遊戲模式</h3>
              <div class="mode-options">
                <button 
                  class="mode-btn"
                  :class="{ active: !isAIMode }"
                  @click="isAIMode = false"
                >
                  <span class="mode-name">🎯 單人模式</span>
                  <span class="mode-desc">獨自挑戰高分</span>
                </button>
                <button 
                  class="mode-btn"
                  :class="{ active: isAIMode }"
                  @click="isAIMode = true"
                >
                  <span class="mode-name">🤖 AI對戰</span>
                  <span class="mode-desc">與AI蛇競爭</span>
                </button>
              </div>
            </div>
            
            <div class="ai-message">
              <p>🤖 AI: "我選擇了{{ difficulty }}難度，{{ isAIMode ? '準備好與我對戰了嗎？' : '準備好挑戰了嗎？' }}"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始遊戲</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <p>Debug: gameStarted = {{ gameStarted }}, 遊戲進行中</p>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="score-info">
                <span class="score-label">{{ isAIMode ? '玩家分數' : '當前分數' }}</span>
                <span class="score-value">{{ score }}</span>
              </div>
              <div class="length-info">
                <span class="length-label">{{ isAIMode ? '玩家長度' : '蛇身長度' }}</span>
                <span class="length-value">{{ snakeLength }}</span>
              </div>
              <div v-if="isAIMode" class="ai-score-info">
                <span class="ai-score-label">AI分數</span>
                <span class="ai-score-value">{{ aiScore }}</span>
              </div>
              <div v-if="isAIMode" class="ai-length-info">
                <span class="ai-length-label">AI長度</span>
                <span class="ai-length-value">{{ aiSnakeLength }}</span>
              </div>
              <div v-if="!isAIMode" class="high-score-info">
                <span class="high-score-label">最高分數</span>
                <span class="high-score-value">{{ highScore }}</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
              <button class="btn pause-btn" @click="togglePause">{{ isPaused ? '▶️ 繼續' : '⏸️ 暫停' }}</button>
            </div>
          </div>

          <!-- 遊戲區域 -->
          <div class="game-area">
            <div class="game-container card">
              <h3>🐍 AI貪食蛇挑戰</h3>
              <div class="game-wrapper">
                <canvas 
                  ref="gameCanvas"
                  width="600"
                  height="400"
                  class="game-canvas"
                  @keydown="handleKeyDown"
                  tabindex="0"
                ></canvas>
                
                <!-- 遊戲結束遮罩 -->
                <div class="game-overlay" v-if="gameOver">
                  <div class="game-result">
                    <h2>{{ gameResult.title }}</h2>
                    <p>{{ gameResult.message }}</p>
                    <div class="score-display">
                      <div class="final-score">
                        <span>最終分數: {{ score }}</span>
                      </div>
                      <div class="final-length">
                        <span>蛇身長度: {{ snakeLength }}</span>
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
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'
import RobotAvatar from '~/components/RobotAvatar.vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameOver = ref(false)
const isPaused = ref(false)
const score = ref(0)
const snakeLength = ref(1)
const highScore = ref(0)
const difficulty = ref('中級')
const difficultyLevel = ref(1) // 0=初級, 1=中級, 2=高手, 3=大師

// 難度選項
const difficultyOptions = [
  { name: '初級', level: 0, description: '速度較慢，適合新手' },
  { name: '中級', level: 1, description: '正常速度，有一定挑戰' },
  { name: '高手', level: 2, description: '速度較快，極具挑戰' },
  { name: '大師', level: 3, description: '極限速度，終極挑戰' }
]

// 遊戲相關
const gameCanvas = ref(null)
const ctx = ref(null)
const gameStartTime = ref(0)
const timerInterval = ref(null)
const animationId = ref(null)
const isNewRecord = ref(false)

// 蛇的狀態
const snake = ref([{ x: 10, y: 10 }])
const direction = ref({ x: 1, y: 0 })
const food = ref({ x: 15, y: 15 })
const gameSpeed = ref(150)

// AI對戰相關
const isAIMode = ref(false)
const aiSnake = ref([{ x: 5, y: 5 }])
const aiDirection = ref({ x: 1, y: 0 })
const aiScore = ref(0)
const aiSnakeLength = ref(1)

// 寶石系統
const gems = ref([])
const gemTypes = [
  { color: '#ff6b6b', points: 20, effect: 'normal' },    // 紅寶石
  { color: '#4ecdc4', points: 30, effect: 'speed' },     // 青寶石
  { color: '#45b7d1', points: 25, effect: 'normal' },    // 藍寶石
  { color: '#96ceb4', points: 35, effect: 'length' },    // 綠寶石
  { color: '#feca57', points: 50, effect: 'bonus' },     // 黃寶石
  { color: '#ff9ff3', points: 40, effect: 'normal' },    // 粉寶石
  { color: '#54a0ff', points: 45, effect: 'shield' },    // 紫寶石
  { color: '#5f27cd', points: 60, effect: 'mega' }       // 鑽石
]

// 遊戲結果
const gameResult = ref({
  title: '',
  message: ''
})

// 開始遊戲
const startGame = () => {
  console.log('開始AI貪食蛇遊戲')
  console.log('設置前gameStarted:', gameStarted.value)
  gameStarted.value = true
  console.log('設置後gameStarted:', gameStarted.value)
  console.log('遊戲狀態已設置為開始')
  
  // 延遲初始化，確保DOM更新
  setTimeout(() => {
    console.log('延遲初始化遊戲')
    initGame()
  }, 100)
}

// 初始化遊戲
const initGame = () => {
  console.log('初始化遊戲開始')
  score.value = 0
  snakeLength.value = 1
  gameOver.value = false
  isPaused.value = false
  gameStartTime.value = Date.now()
  
  // 初始化玩家蛇
  snake.value = [{ x: 10, y: 10 }]
  direction.value = { x: 1, y: 0 }
  
  // 初始化AI蛇（如果開啟AI模式）
  if (isAIMode.value) {
    aiScore.value = 0
    aiSnakeLength.value = 1
    aiSnake.value = [{ x: 5, y: 5 }]
    aiDirection.value = { x: 1, y: 0 }
  }
  
  // 生成食物和寶石
  generateFood()
  generateGems()
  
  // 設置遊戲速度
  setGameSpeed()
  
  console.log('遊戲數據初始化完成，準備初始化畫布')
  
  // 初始化畫布
  nextTick(() => {
    console.log('nextTick執行，檢查畫布元素')
    if (gameCanvas.value) {
      console.log('找到畫布元素，初始化ctx')
      ctx.value = gameCanvas.value.getContext('2d')
      gameCanvas.value.focus()
      console.log('畫布初始化完成，開始渲染')
      // 立即繪製初始畫面
      renderGame()
      startGameLoop()
    } else {
      console.error('找不到畫布元素')
    }
  })
}

// 設置遊戲速度
const setGameSpeed = () => {
  switch (difficultyLevel.value) {
    case 0: gameSpeed.value = 200 // 初級較慢
    case 1: gameSpeed.value = 150 // 中級正常
    case 2: gameSpeed.value = 100 // 高手較快
    case 3: gameSpeed.value = 70  // 大師極快
    default: gameSpeed.value = 150
  }
}

// 生成食物
const generateFood = () => {
  const maxX = 30
  const maxY = 20
  
  do {
    food.value = {
      x: Math.floor(Math.random() * maxX),
      y: Math.floor(Math.random() * maxY)
    }
  } while (isSnakePosition(food.value.x, food.value.y) || isAISnakePosition(food.value.x, food.value.y))
}

// 生成寶石
const generateGems = () => {
  gems.value = []
  const maxX = 30
  const maxY = 20
  const gemCount = Math.floor(Math.random() * 3) + 2 // 2-4個寶石
  
  for (let i = 0; i < gemCount; i++) {
    let gem
    do {
      gem = {
        x: Math.floor(Math.random() * maxX),
        y: Math.floor(Math.random() * maxY),
        type: Math.floor(Math.random() * gemTypes.length),
        id: Date.now() + i
      }
    } while (
      isSnakePosition(gem.x, gem.y) || 
      isAISnakePosition(gem.x, gem.y) ||
      (food.value.x === gem.x && food.value.y === gem.y) ||
      gems.value.some(g => g.x === gem.x && g.y === gem.y)
    )
    
    gems.value.push(gem)
  }
}

// 檢查是否為AI蛇身位置
const isAISnakePosition = (x, y) => {
  if (!isAIMode.value) return false
  return aiSnake.value.some(segment => segment.x === x && segment.y === y)
}

// 檢查是否為蛇身位置
const isSnakePosition = (x, y) => {
  return snake.value.some(segment => segment.x === x && segment.y === y)
}

// 遊戲主循環
const startGameLoop = () => {
  // 使用setInterval控制遊戲速度
  const interval = setInterval(() => {
    if (!gameOver.value && !isPaused.value) {
      updateGame()
      renderGame()
    }
  }, gameSpeed.value)
  
  timerInterval.value = interval
}

// 更新遊戲狀態
const updateGame = () => {
  // 移動玩家蛇
  moveSnake()
  
  // 移動AI蛇（如果開啟AI模式）
  if (isAIMode.value) {
    moveAISnake()
  }
  
  // 檢查玩家碰撞
  if (checkCollision()) {
    endGame()
    return
  }
  
  // 檢查AI碰撞（如果開啟AI模式）
  if (isAIMode.value && checkAICollision()) {
    endGame()
    return
  }
  
  // 檢查是否吃到食物
  if (checkFoodCollision()) {
    eatFood()
  }
  
  // 檢查是否吃到寶石
  if (checkGemCollision()) {
    eatGem()
  }
  
  // 檢查AI是否吃到食物
  if (isAIMode.value && checkAIFoodCollision()) {
    eatAIFood()
  }
  
  // 檢查AI是否吃到寶石
  if (isAIMode.value && checkAIGemCollision()) {
    eatAIGem()
  }
}

// 移動玩家蛇
const moveSnake = () => {
  const head = { ...snake.value[0] }
  head.x += direction.value.x
  head.y += direction.value.y
  
  snake.value.unshift(head)
  
  // 如果沒有吃到食物或寶石，移除尾部
  if (!checkFoodCollision() && !checkGemCollision()) {
    snake.value.pop()
  }
}

// 移動AI蛇
const moveAISnake = () => {
  // AI智能移動邏輯
  const head = { ...aiSnake.value[0] }
  
  // 計算AI移動方向
  calculateAIDirection()
  
  head.x += aiDirection.value.x
  head.y += aiDirection.value.y
  
  aiSnake.value.unshift(head)
  
  // 如果沒有吃到食物或寶石，移除尾部
  if (!checkAIFoodCollision() && !checkAIGemCollision()) {
    aiSnake.value.pop()
  }
}

// 計算AI移動方向
const calculateAIDirection = () => {
  const head = aiSnake.value[0]
  
  // 尋找最近的食物或寶石
  let target = food.value
  let minDistance = getDistance(head, food.value)
  
  // 檢查寶石
  gems.value.forEach(gem => {
    const distance = getDistance(head, gem)
    if (distance < minDistance) {
      minDistance = distance
      target = gem
    }
  })
  
  // 計算移動方向
  const dx = target.x - head.x
  const dy = target.y - head.y
  
  // 避免撞牆和撞到自己
  const possibleMoves = []
  
  // 檢查四個方向
  const directions = [
    { x: 1, y: 0 }, { x: -1, y: 0 }, { x: 0, y: 1 }, { x: 0, y: -1 }
  ]
  
  directions.forEach(dir => {
    const newX = head.x + dir.x
    const newY = head.y + dir.y
    
    // 檢查是否會撞牆
    if (newX >= 0 && newX < 30 && newY >= 0 && newY < 20) {
      // 檢查是否會撞到自己
      const willCollide = aiSnake.value.some(segment => 
        segment.x === newX && segment.y === newY
      )
      
      if (!willCollide) {
        possibleMoves.push(dir)
      }
    }
  })
  
  // 選擇最佳移動方向
  if (possibleMoves.length > 0) {
    // 優先選擇朝向目標的方向
    const bestMove = possibleMoves.find(move => {
      const newX = head.x + move.x
      const newY = head.y + move.y
      const newDistance = getDistance({ x: newX, y: newY }, target)
      return newDistance < minDistance
    })
    
    if (bestMove) {
      aiDirection.value = bestMove
    } else {
      // 隨機選擇一個安全方向
      aiDirection.value = possibleMoves[Math.floor(Math.random() * possibleMoves.length)]
    }
  }
}

// 計算兩點距離
const getDistance = (point1, point2) => {
  return Math.abs(point1.x - point2.x) + Math.abs(point1.y - point2.y)
}

// 檢查玩家碰撞
const checkCollision = () => {
  const head = snake.value[0]
  
  // 檢查牆壁碰撞
  if (head.x < 0 || head.x >= 30 || head.y < 0 || head.y >= 20) {
    return true
  }
  
  // 檢查自身碰撞
  for (let i = 1; i < snake.value.length; i++) {
    if (head.x === snake.value[i].x && head.y === snake.value[i].y) {
      return true
    }
  }
  
  // 檢查與AI蛇碰撞（如果開啟AI模式）
  if (isAIMode.value) {
    for (let i = 0; i < aiSnake.value.length; i++) {
      if (head.x === aiSnake.value[i].x && head.y === aiSnake.value[i].y) {
        return true
      }
    }
  }
  
  return false
}

// 檢查AI碰撞
const checkAICollision = () => {
  const head = aiSnake.value[0]
  
  // 檢查牆壁碰撞
  if (head.x < 0 || head.x >= 30 || head.y < 0 || head.y >= 20) {
    return true
  }
  
  // 檢查自身碰撞
  for (let i = 1; i < aiSnake.value.length; i++) {
    if (head.x === aiSnake.value[i].x && head.y === aiSnake.value[i].y) {
      return true
    }
  }
  
  // 檢查與玩家蛇碰撞
  for (let i = 0; i < snake.value.length; i++) {
    if (head.x === snake.value[i].x && head.y === snake.value[i].y) {
      return true
    }
  }
  
  return false
}

// 檢查玩家食物碰撞
const checkFoodCollision = () => {
  const head = snake.value[0]
  return head.x === food.value.x && head.y === food.value.y
}

// 檢查玩家寶石碰撞
const checkGemCollision = () => {
  const head = snake.value[0]
  return gems.value.some(gem => head.x === gem.x && head.y === gem.y)
}

// 檢查AI食物碰撞
const checkAIFoodCollision = () => {
  const head = aiSnake.value[0]
  return head.x === food.value.x && head.y === food.value.y
}

// 檢查AI寶石碰撞
const checkAIGemCollision = () => {
  const head = aiSnake.value[0]
  return gems.value.some(gem => head.x === gem.x && head.y === gem.y)
}

// 玩家吃食物
const eatFood = () => {
  score.value += 10 * (difficultyLevel.value + 1)
  snakeLength.value = snake.value.length
  generateFood()
}

// 玩家吃寶石
const eatGem = () => {
  const head = snake.value[0]
  const gemIndex = gems.value.findIndex(gem => head.x === gem.x && head.y === gem.y)
  
  if (gemIndex !== -1) {
    const gem = gems.value[gemIndex]
    const gemType = gemTypes[gem.type]
    
    score.value += gemType.points
    snakeLength.value = snake.value.length
    
    // 移除被吃掉的寶石
    gems.value.splice(gemIndex, 1)
    
    // 如果寶石太少，生成新的
    if (gems.value.length < 2) {
      generateGems()
    }
  }
}

// AI吃食物
const eatAIFood = () => {
  aiScore.value += 10 * (difficultyLevel.value + 1)
  aiSnakeLength.value = aiSnake.value.length
  generateFood()
}

// AI吃寶石
const eatAIGem = () => {
  const head = aiSnake.value[0]
  const gemIndex = gems.value.findIndex(gem => head.x === gem.x && head.y === gem.y)
  
  if (gemIndex !== -1) {
    const gem = gems.value[gemIndex]
    const gemType = gemTypes[gem.type]
    
    aiScore.value += gemType.points
    aiSnakeLength.value = aiSnake.value.length
    
    // 移除被吃掉的寶石
    gems.value.splice(gemIndex, 1)
    
    // 如果寶石太少，生成新的
    if (gems.value.length < 2) {
      generateGems()
    }
  }
}

// 渲染遊戲
const renderGame = () => {
  console.log('開始渲染遊戲')
  if (!ctx.value) {
    console.error('ctx為null，無法渲染')
    return
  }
  
  console.log('清空畫布')
  // 清空畫布
  ctx.value.clearRect(0, 0, 600, 400)
  
  // 繪製科技感背景
  const gradient = ctx.value.createLinearGradient(0, 0, 600, 400)
  gradient.addColorStop(0, '#0a0a0a')
  gradient.addColorStop(0.5, '#1a1a2e')
  gradient.addColorStop(1, '#16213e')
  ctx.value.fillStyle = gradient
  ctx.value.fillRect(0, 0, 600, 400)
  
  // 繪製網格
  ctx.value.strokeStyle = '#00d4ff'
  ctx.value.lineWidth = 0.5
  ctx.value.globalAlpha = 0.2
  
  for (let i = 0; i <= 30; i++) {
    ctx.value.beginPath()
    ctx.value.moveTo(i * 20, 0)
    ctx.value.lineTo(i * 20, 400)
    ctx.value.stroke()
  }
  
  for (let i = 0; i <= 20; i++) {
    ctx.value.beginPath()
    ctx.value.moveTo(0, i * 20)
    ctx.value.lineTo(600, i * 20)
    ctx.value.stroke()
  }
  
  ctx.value.globalAlpha = 1
  
  // 繪製玩家蛇
  drawSnake()
  
  // 繪製AI蛇（如果開啟AI模式）
  if (isAIMode.value) {
    drawAISnake()
  }
  
  // 繪製食物
  drawFood()
  
  // 繪製寶石
  drawGems()
}

// 繪製玩家蛇
const drawSnake = () => {
  snake.value.forEach((segment, index) => {
    const x = segment.x * 20 + 10
    const y = segment.y * 20 + 10
    
    if (index === 0) {
      // 蛇頭 - 有趣的設計
      drawSnakeHead(x, y, direction.value, '#00ff88', '#00cc6a')
    } else {
      // 蛇身
      const alpha = 1 - (index / snake.value.length) * 0.5
      ctx.value.fillStyle = `rgba(0, 255, 136, ${alpha})`
      ctx.value.shadowColor = '#00ff88'
      ctx.value.shadowBlur = 5
      
      ctx.value.beginPath()
      ctx.value.arc(x, y, 8, 0, 2 * Math.PI)
      ctx.value.fill()
    }
    
    // 重置陰影
    ctx.value.shadowBlur = 0
  })
}

// 繪製AI蛇
const drawAISnake = () => {
  aiSnake.value.forEach((segment, index) => {
    const x = segment.x * 20 + 10
    const y = segment.y * 20 + 10
    
    if (index === 0) {
      // AI蛇頭 - 機器人風格
      drawSnakeHead(x, y, aiDirection.value, '#ff6b6b', '#cc5555')
    } else {
      // AI蛇身
      const alpha = 1 - (index / aiSnake.value.length) * 0.5
      ctx.value.fillStyle = `rgba(255, 107, 107, ${alpha})`
      ctx.value.shadowColor = '#ff6b6b'
      ctx.value.shadowBlur = 5
      
      ctx.value.beginPath()
      ctx.value.arc(x, y, 8, 0, 2 * Math.PI)
      ctx.value.fill()
    }
    
    // 重置陰影
    ctx.value.shadowBlur = 0
  })
}

// 繪製有趣的蛇頭
const drawSnakeHead = (x, y, direction, color, darkColor) => {
  // 蛇頭主體
  ctx.value.fillStyle = color
  ctx.value.shadowColor = color
  ctx.value.shadowBlur = 15
  
  ctx.value.beginPath()
  ctx.value.arc(x, y, 10, 0, 2 * Math.PI)
  ctx.value.fill()
  
  // 眼睛
  const eyeOffset = 3
  const eyeY = y - 2
  
  // 左眼
  ctx.value.fillStyle = '#ffffff'
  ctx.value.shadowBlur = 0
  ctx.value.beginPath()
  ctx.value.arc(x - eyeOffset, eyeY, 2, 0, 2 * Math.PI)
  ctx.value.fill()
  
  // 右眼
  ctx.value.beginPath()
  ctx.value.arc(x + eyeOffset, eyeY, 2, 0, 2 * Math.PI)
  ctx.value.fill()
  
  // 瞳孔
  ctx.value.fillStyle = '#000000'
  ctx.value.beginPath()
  ctx.value.arc(x - eyeOffset, eyeY, 1, 0, 2 * Math.PI)
  ctx.value.fill()
  
  ctx.value.beginPath()
  ctx.value.arc(x + eyeOffset, eyeY, 1, 0, 2 * Math.PI)
  ctx.value.fill()
  
  // 舌頭
  const tongueLength = 6
  const tongueX = x + direction.x * 12
  const tongueY = y + direction.y * 12
  
  ctx.value.strokeStyle = '#ff0000'
  ctx.value.lineWidth = 2
  ctx.value.beginPath()
  ctx.value.moveTo(x, y)
  ctx.value.lineTo(tongueX, tongueY)
  ctx.value.stroke()
  
  // 舌頭分叉
  ctx.value.beginPath()
  ctx.value.moveTo(tongueX, tongueY)
  ctx.value.lineTo(tongueX + 2, tongueY - 2)
  ctx.value.moveTo(tongueX, tongueY)
  ctx.value.lineTo(tongueX - 2, tongueY - 2)
  ctx.value.stroke()
  
  // 表情 - 根據方向調整
  let mouthY = y + 3
  if (direction.y === -1) mouthY = y + 5
  if (direction.y === 1) mouthY = y + 1
  
  ctx.value.strokeStyle = darkColor
  ctx.value.lineWidth = 1
  ctx.value.beginPath()
  ctx.value.arc(x, mouthY, 2, 0, Math.PI)
  ctx.value.stroke()
}

// 繪製食物
const drawFood = () => {
  const x = food.value.x * 20 + 10
  const y = food.value.y * 20 + 10
  
  // 脈衝效果
  const pulse = Math.sin(Date.now() * 0.01) * 0.3 + 0.7
  
  ctx.value.fillStyle = '#ff6b6b'
  ctx.value.shadowColor = '#ff6b6b'
  ctx.value.shadowBlur = 15 * pulse
  
  ctx.value.beginPath()
  ctx.value.arc(x, y, 6 * pulse, 0, 2 * Math.PI)
  ctx.value.fill()
  
  ctx.value.shadowBlur = 0
}

// 繪製寶石
const drawGems = () => {
  gems.value.forEach(gem => {
    const x = gem.x * 20 + 10
    const y = gem.y * 20 + 10
    const gemType = gemTypes[gem.type]
    
    // 旋轉和脈衝效果
    const time = Date.now() * 0.005
    const pulse = Math.sin(time + gem.id) * 0.2 + 0.8
    const rotation = time + gem.id
    
    ctx.value.save()
    ctx.value.translate(x, y)
    ctx.value.rotate(rotation)
    
    // 寶石主體
    ctx.value.fillStyle = gemType.color
    ctx.value.shadowColor = gemType.color
    ctx.value.shadowBlur = 20 * pulse
    
    // 繪製鑽石形狀
    ctx.value.beginPath()
    ctx.value.moveTo(0, -8 * pulse)
    ctx.value.lineTo(6 * pulse, -4 * pulse)
    ctx.value.lineTo(6 * pulse, 4 * pulse)
    ctx.value.lineTo(0, 8 * pulse)
    ctx.value.lineTo(-6 * pulse, 4 * pulse)
    ctx.value.lineTo(-6 * pulse, -4 * pulse)
    ctx.value.closePath()
    ctx.value.fill()
    
    // 寶石高光
    ctx.value.fillStyle = 'rgba(255, 255, 255, 0.6)'
    ctx.value.beginPath()
    ctx.value.moveTo(0, -6 * pulse)
    ctx.value.lineTo(3 * pulse, -2 * pulse)
    ctx.value.lineTo(3 * pulse, 2 * pulse)
    ctx.value.lineTo(0, 6 * pulse)
    ctx.value.lineTo(-3 * pulse, 2 * pulse)
    ctx.value.lineTo(-3 * pulse, -2 * pulse)
    ctx.value.closePath()
    ctx.value.fill()
    
    ctx.value.restore()
    ctx.value.shadowBlur = 0
  })
}

// 處理鍵盤輸入
const handleKeyDown = (event) => {
  if (gameOver.value || isPaused.value) return
  
  switch (event.key) {
    case 'ArrowUp':
      if (direction.value.y === 0) {
        direction.value = { x: 0, y: -1 }
      }
      break
    case 'ArrowDown':
      if (direction.value.y === 0) {
        direction.value = { x: 0, y: 1 }
      }
      break
    case 'ArrowLeft':
      if (direction.value.x === 0) {
        direction.value = { x: -1, y: 0 }
      }
      break
    case 'ArrowRight':
      if (direction.value.x === 0) {
        direction.value = { x: 1, y: 0 }
      }
      break
  }
}

// 結束遊戲
const endGame = () => {
  gameOver.value = true
  
  // 檢查是否為新紀錄
  if (score.value > highScore.value) {
    highScore.value = score.value
    isNewRecord.value = true
    localStorage.setItem('aiSnakeHighScore', score.value.toString())
  } else {
    isNewRecord.value = false
  }
  
  gameResult.value = {
    title: '💀 遊戲結束！',
    message: '蛇撞到了牆壁或自己，遊戲結束！'
  }
  
  stopGameLoop()
}

// 停止遊戲循環
const stopGameLoop = () => {
  if (timerInterval.value) {
    clearInterval(timerInterval.value)
    timerInterval.value = null
  }
  if (animationId.value) {
    cancelAnimationFrame(animationId.value)
    animationId.value = null
  }
}

// 重新開始遊戲
const restartGame = () => {
  stopGameLoop()
  initGame()
}

// 新遊戲
const newGame = () => {
  stopGameLoop()
  gameStarted.value = false
  score.value = 0
  snakeLength.value = 1
  isNewRecord.value = false
}

// 暫停/繼續遊戲
const togglePause = () => {
  isPaused.value = !isPaused.value
}

// 選擇難度
const selectDifficulty = (level) => {
  difficultyLevel.value = level
  difficulty.value = difficultyOptions.find(opt => opt.level === level)?.name || '中級'
}

// 組件掛載
onMounted(() => {
  console.log('AI貪食蛇組件掛載')
  console.log('初始gameStarted狀態:', gameStarted.value)
  // 從localStorage讀取最高分數
  const savedHighScore = localStorage.getItem('aiSnakeHighScore')
  if (savedHighScore) {
    highScore.value = parseInt(savedHighScore)
  }
})

// 組件卸載
onUnmounted(() => {
  stopGameLoop()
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
  
  .robot-preview {
    margin: 1rem 0;
    display: flex;
    justify-content: center;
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

.game-mode-selection {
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

.mode-options {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.mode-btn {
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

.mode-name {
  font-size: 1.1rem;
  font-weight: bold;
  z-index: 1;
}

.mode-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  z-index: 1;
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
  
  .score-info, .length-info, .high-score-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .score-label, .length-label, .high-score-label {
    font-weight: bold;
    font-size: 1.1rem;
  }
  
  .score-value, .length-value, .high-score-value, .ai-score-value, .ai-length-value {
    font-size: 2rem;
    font-weight: bold;
    color: var(--primary-color);
  }
  
  .ai-score-info, .ai-length-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .ai-score-label, .ai-length-label {
    font-weight: bold;
    font-size: 1.1rem;
    color: #ff6b6b;
  }
  
  .ai-score-value, .ai-length-value {
    color: #ff6b6b;
  }
  
  .game-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.game-area {
  display: flex;
  justify-content: center;
}

.game-container {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.game-wrapper {
  position: relative;
  display: inline-block;
}

.game-canvas {
  border: 3px solid #333;
  border-radius: 12px;
  cursor: pointer;
  transition: border-color 0.3s ease;
  display: block;
  max-width: 100%;
  height: 400px;
  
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
    
    .final-score, .final-length {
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

@media (max-width: 768px) {
  .game-canvas {
    width: 100%;
    max-width: 400px;
  }
  
  .game-controls {
    flex-direction: column;
  }
}
</style> 