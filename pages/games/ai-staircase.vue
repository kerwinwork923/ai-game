<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🤖 AI下樓梯</h1>
        <div class="game-stats">
          <span class="stat">樓層: {{ floor }}</span>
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
            <h2>🤖 AI下樓梯</h2>
            <div class="robot-preview">
              <RobotAvatar size="large" mood="neutral" />
            </div>
            <p>🚀 控制AI機器人下樓梯，避開危險的階梯，挑戰無限深淵！</p>
            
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
                <span>按左右方向鍵移動</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>避開紅色危險階梯</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>挑戰無限深淵</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我選擇了{{ difficulty }}難度，準備好挑戰深淵了嗎？"</p>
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
                <span class="score-label">當前分數</span>
                <span class="score-value">{{ score }}</span>
              </div>
              <div class="floor-info">
                <span class="floor-label">當前樓層</span>
                <span class="floor-value">{{ floor }}</span>
              </div>
              <div class="high-score-info">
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
              <h3>🤖 AI下樓梯挑戰</h3>
              <div class="game-wrapper">
                <canvas 
                  ref="gameCanvas"
                  width="400"
                  height="600"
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
                      <div class="final-floor">
                        <span>到達樓層: {{ floor }}</span>
                      </div>
                      <div class="high-score" v-if="isNewHighScore">
                        <span>🎉 新紀錄！</span>
                      </div>
                    </div>
                    <div class="result-actions">
                      <button class="btn" @click="restartGame">🔄 再來一局</button>
                      <button class="btn btn-secondary" @click="newGame">🎮 新遊戲</button>
                    </div>
                  </div>
                </div>
                
                <!-- 暫停遮罩 -->
                <div class="pause-overlay" v-if="isPaused && !gameOver">
                  <div class="pause-message">
                    <h2>⏸️ 遊戲暫停</h2>
                    <p>按空白鍵繼續遊戲</p>
                  </div>
                </div>
              </div>
              
              <!-- 遊戲信息 -->
              <div class="game-info">
                <div class="info-item">
                  <span class="info-label">遊戲速度</span>
                  <span class="info-value">{{ gameSpeed }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">危險階梯</span>
                  <span class="info-value">{{ dangerCount }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">遊戲時間</span>
                  <span class="info-value">{{ gameTime }}s</span>
                </div>
                <div class="info-item">
                  <span class="info-label">難度等級</span>
                  <span class="info-value">{{ difficulty }}</span>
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
const floor = ref(1)
const highScore = ref(0)
const gameTime = ref(0)
const difficulty = ref('中級')
const difficultyLevel = ref(1)
const gameSpeed = ref('正常')
const dangerCount = ref(0)

// 難度選項
const difficultyOptions = [
  { name: '簡單', level: 0, description: '階梯較少，適合新手' },
  { name: '中級', level: 1, description: '平衡的遊戲體驗' },
  { name: '困難', level: 2, description: '階梯密集，極具挑戰' },
  { name: '地獄', level: 3, description: '極限挑戰，幾乎不可能' }
]

// 遊戲相關
const gameCanvas = ref(null)
const ctx = ref(null)
const animationId = ref(null)
const gameStartTime = ref(0)

// 遊戲對象
const player = ref({
  x: 200,
  y: 50,
  width: 30,
  height: 40,
  velocityX: 0,
  velocityY: 0,
  isOnGround: false
})

const stairs = ref([])
const particles = ref([])

// 遊戲結果
const gameResult = ref({
  title: '',
  message: ''
})

const isNewHighScore = ref(false)

// 開始遊戲
const startGame = () => {
  console.log('開始AI下樓梯遊戲')
  gameStarted.value = true
  initGame()
}

// 初始化遊戲
const initGame = () => {
  score.value = 0
  floor.value = 1
  gameTime.value = 0
  dangerCount.value = 0
  gameOver.value = false
  isPaused.value = false
  gameStartTime.value = Date.now()
  
  // 重置玩家
  player.value = {
    x: 200,
    y: 50,
    width: 30,
    height: 40,
    velocityX: 0,
    velocityY: 0,
    isOnGround: false
  }
  
  stairs.value = []
  particles.value = []
  
  // 生成初始階梯
  generateInitialStairs()
  
  // 初始化畫布
  if (gameCanvas.value) {
    ctx.value = gameCanvas.value.getContext('2d')
    gameCanvas.value.focus()
    // 立即繪製初始畫面
    renderGame()
    startGameLoop()
  }
}

// 生成初始階梯
const generateInitialStairs = () => {
  stairs.value = []
  for (let i = 0; i < 10; i++) {
    const stair = {
      x: Math.random() * 300 + 50,
      y: 550 - i * 50,
      width: 80,
      height: 20,
      isDangerous: Math.random() < getDangerRate()
    }
    stairs.value.push(stair)
    if (stair.isDangerous) dangerCount.value++
  }
}

// 遊戲主循環
const startGameLoop = () => {
  const gameLoop = () => {
    if (!gameOver.value && !isPaused.value) {
      updateGame()
      renderGame()
    }
    animationId.value = requestAnimationFrame(gameLoop)
  }
  gameLoop()
}

// 更新遊戲狀態
const updateGame = () => {
  // 更新遊戲時間
  gameTime.value = Math.floor((Date.now() - gameStartTime.value) / 1000)
  
  // 更新分數
  score.value = Math.floor(gameTime.value * getScoreMultiplier()) + floor.value * 10
  
  // 更新玩家
  updatePlayer()
  
  // 更新階梯
  updateStairs()
  
  // 更新粒子效果
  updateParticles()
  
  // 碰撞檢測
  checkCollisions()
  
  // 生成新階梯
  if (Math.random() < getStairSpawnRate()) {
    spawnStair()
  }
  
  // 更新速度等級
  updateSpeedLevel()
}

// 更新玩家
const updatePlayer = () => {
  // 重力
  player.value.velocityY += 0.5
  player.value.y += player.value.velocityY
  
  // 水平移動
  player.value.x += player.value.velocityX
  
  // 邊界檢查
  if (player.value.x < 0) player.value.x = 0
  if (player.value.x > 370) player.value.x = 370
  
  // 檢查是否掉出畫面
  if (player.value.y > 600) {
    endGame()
  }
  
  // 檢查是否到達新樓層
  if (player.value.y < 100) {
    floor.value++
    // 將所有階梯向下移動
    stairs.value.forEach(stair => {
      stair.y += 50
    })
    // 將玩家重置到頂部
    player.value.y = 550
  }
}

// 更新階梯
const updateStairs = () => {
  for (let i = stairs.value.length - 1; i >= 0; i--) {
    const stair = stairs.value[i]
    stair.y -= getGameSpeed()
    
    // 移除超出畫面的階梯
    if (stair.y + stair.height < 0) {
      stairs.value.splice(i, 1)
    }
  }
}

// 更新粒子效果
const updateParticles = () => {
  for (let i = particles.value.length - 1; i >= 0; i--) {
    const particle = particles.value[i]
    particle.x += particle.vx
    particle.y += particle.vy
    particle.vy += 0.1 // 重力
    particle.life--
    
    if (particle.life <= 0) {
      particles.value.splice(i, 1)
    }
  }
}

// 碰撞檢測
const checkCollisions = () => {
  for (const stair of stairs.value) {
    if (isColliding(player.value, stair)) {
      if (stair.isDangerous) {
        endGame()
        return
      } else {
        // 安全階梯
        player.value.y = stair.y - player.value.height
        player.value.velocityY = 0
        player.value.isOnGround = true
        
        // 添加粒子效果
        for (let i = 0; i < 3; i++) {
          particles.value.push({
            x: player.value.x + player.value.width / 2,
            y: stair.y,
            vx: (Math.random() - 0.5) * 4,
            vy: -Math.random() * 2,
            life: 20
          })
        }
      }
    }
  }
}

// 碰撞檢測函數
const isColliding = (rect1, rect2) => {
  return rect1.x < rect2.x + rect2.width &&
         rect1.x + rect1.width > rect2.x &&
         rect1.y < rect2.y + rect2.height &&
         rect1.y + rect1.height > rect2.y
}

// 生成新階梯
const spawnStair = () => {
  const stair = {
    x: Math.random() * 300 + 50,
    y: 600,
    width: 80,
    height: 20,
    isDangerous: Math.random() < getDangerRate()
  }
  
  stairs.value.push(stair)
  if (stair.isDangerous) dangerCount.value++
}

// 渲染遊戲
const renderGame = () => {
  if (!ctx.value) return
  
  // 清空畫布
  ctx.value.clearRect(0, 0, 400, 600)
  
  // 繪製背景
  drawBackground()
  
  // 繪製階梯
  drawStairs()
  
  // 繪製玩家
  drawPlayer()
  
  // 繪製粒子效果
  drawParticles()
  
  // 繪製UI
  drawUI()
}

// 繪製背景
const drawBackground = () => {
  // 深淵背景
  const gradient = ctx.value.createLinearGradient(0, 0, 0, 600)
  gradient.addColorStop(0, '#0a0a0a')
  gradient.addColorStop(0.3, '#1a1a2e')
  gradient.addColorStop(0.7, '#16213e')
  gradient.addColorStop(1, '#0f3460')
  
  ctx.value.fillStyle = gradient
  ctx.value.fillRect(0, 0, 400, 600)
  
  // 繪製深淵效果
  ctx.value.fillStyle = 'rgba(255, 0, 0, 0.1)'
  for (let i = 0; i < 20; i++) {
    const x = (i * 23) % 400
    const y = 580 + Math.sin(Date.now() * 0.001 + i) * 10
    ctx.value.beginPath()
    ctx.value.arc(x, y, 2, 0, 2 * Math.PI)
    ctx.value.fill()
  }
}

// 繪製階梯
const drawStairs = () => {
  stairs.value.forEach(stair => {
    if (stair.isDangerous) {
      // 危險階梯 - 紅色
      const gradient = ctx.value.createLinearGradient(stair.x, stair.y, stair.x + stair.width, stair.y)
      gradient.addColorStop(0, '#ff4757')
      gradient.addColorStop(0.5, '#ff6b6b')
      gradient.addColorStop(1, '#ff4757')
      ctx.value.fillStyle = gradient
    } else {
      // 安全階梯 - 藍色
      const gradient = ctx.value.createLinearGradient(stair.x, stair.y, stair.x + stair.width, stair.y)
      gradient.addColorStop(0, '#00d4ff')
      gradient.addColorStop(0.5, '#0099cc')
      gradient.addColorStop(1, '#00d4ff')
      ctx.value.fillStyle = gradient
    }
    
    ctx.value.fillRect(stair.x, stair.y, stair.width, stair.height)
    
    // 階梯邊框
    ctx.value.strokeStyle = stair.isDangerous ? '#ff3838' : '#00a8ff'
    ctx.value.lineWidth = 2
    ctx.value.strokeRect(stair.x, stair.y, stair.width, stair.height)
    
    // 發光效果
    ctx.value.shadowColor = stair.isDangerous ? '#ff4757' : '#00d4ff'
    ctx.value.shadowBlur = 10
    ctx.value.fillRect(stair.x, stair.y, stair.width, stair.height)
    ctx.value.shadowBlur = 0
  })
}

// 繪製玩家
const drawPlayer = () => {
  const { x, y, width, height } = player.value
  
  // 繪製機器人 - 更精緻的設計
  // 機器人頭部
  ctx.value.fillStyle = '#00d4ff'
  ctx.value.fillRect(x + 6, y + 3, 18, 15)
  
  // 機器人眼睛
  ctx.value.fillStyle = '#ffffff'
  ctx.value.fillRect(x + 9, y + 6, 3, 3) // 左眼
  ctx.value.fillRect(x + 18, y + 6, 3, 3) // 右眼
  
  // 機器人瞳孔
  ctx.value.fillStyle = '#000000'
  ctx.value.fillRect(x + 10, y + 7, 1, 1) // 左瞳孔
  ctx.value.fillRect(x + 19, y + 7, 1, 1) // 右瞳孔
  
  // 機器人嘴巴
  ctx.value.fillStyle = '#ff6b6b'
  ctx.value.fillRect(x + 12, y + 12, 6, 1)
  
  // 機器人身體
  ctx.value.fillStyle = '#0066cc'
  ctx.value.fillRect(x + 8, y + 18, 14, 12)
  
  // 機器人手臂
  ctx.value.fillStyle = '#00d4ff'
  ctx.value.fillRect(x + 4, y + 20, 4, 8) // 左臂
  ctx.value.fillRect(x + 22, y + 20, 4, 8) // 右臂
  
  // 機器人手部
  ctx.value.fillStyle = '#ffffff'
  ctx.value.fillRect(x + 3, y + 28, 6, 3) // 左手
  ctx.value.fillRect(x + 21, y + 28, 6, 3) // 右手
  
  // 機器人腿部
  ctx.value.fillStyle = '#00d4ff'
  ctx.value.fillRect(x + 9, y + 30, 4, 8) // 左腿
  ctx.value.fillRect(x + 17, y + 30, 4, 8) // 右腿
  
  // 機器人腳部
  ctx.value.fillStyle = '#ffffff'
  ctx.value.fillRect(x + 7, y + 38, 8, 3) // 左腳
  ctx.value.fillRect(x + 15, y + 38, 8, 3) // 右腳
  
  // 機器人天線
  ctx.value.fillStyle = '#ff6b6b'
  ctx.value.fillRect(x + 14, y + 1, 1, 3) // 天線
  ctx.value.fillRect(x + 13, y + 1, 3, 1) // 天線頂部
  
  // 機器人按鈕
  ctx.value.fillStyle = '#ff6b6b'
  ctx.value.fillRect(x + 11, y + 21, 2, 2) // 按鈕1
  ctx.value.fillRect(x + 17, y + 21, 2, 2) // 按鈕2
  
  // 機器人胸部指示燈
  ctx.value.fillStyle = '#00ff00'
  ctx.value.fillRect(x + 13, y + 23, 4, 4)
  
  // 發光效果
  ctx.value.shadowColor = '#00d4ff'
  ctx.value.shadowBlur = 15
  ctx.value.fillRect(x, y, width, height)
  ctx.value.shadowBlur = 0
}

// 繪製粒子效果
const drawParticles = () => {
  particles.value.forEach(particle => {
    ctx.value.fillStyle = `rgba(0, 212, 255, ${particle.life / 20})`
    ctx.value.beginPath()
    ctx.value.arc(particle.x, particle.y, 2, 0, 2 * Math.PI)
    ctx.value.fill()
  })
}

// 繪製UI
const drawUI = () => {
  ctx.value.fillStyle = '#ffffff'
  ctx.value.font = '16px Arial'
  ctx.value.fillText(`樓層: ${floor.value}`, 20, 30)
  ctx.value.fillText(`分數: ${score.value}`, 20, 50)
}

// 處理按鍵事件
const handleKeyDown = (event) => {
  if (event.code === 'Space') {
    event.preventDefault()
    if (gameOver.value) {
      restartGame()
    } else if (isPaused.value) {
      togglePause()
    }
  } else if (event.code === 'ArrowLeft') {
    event.preventDefault()
    player.value.velocityX = -3
  } else if (event.code === 'ArrowRight') {
    event.preventDefault()
    player.value.velocityX = 3
  }
}

// 處理按鍵釋放
const handleKeyUp = (event) => {
  if (event.code === 'ArrowLeft' || event.code === 'ArrowRight') {
    player.value.velocityX = 0
  }
}

// 結束遊戲
const endGame = () => {
  gameOver.value = true
  isNewHighScore.value = score.value > highScore.value
  
  if (isNewHighScore.value) {
    highScore.value = score.value
  }
  
  gameResult.value = {
    title: '💥 遊戲結束！',
    message: isNewHighScore.value ? '🎉 恭喜創造新紀錄！' : '下次再挑戰吧！'
  }
  
  if (animationId.value) {
    cancelAnimationFrame(animationId.value)
  }
}

// 重新開始遊戲
const restartGame = () => {
  if (animationId.value) {
    cancelAnimationFrame(animationId.value)
  }
  initGame()
}

// 新遊戲
const newGame = () => {
  if (animationId.value) {
    cancelAnimationFrame(animationId.value)
  }
  gameStarted.value = false
}

// 切換暫停
const togglePause = () => {
  isPaused.value = !isPaused.value
}

// 選擇難度
const selectDifficulty = (level) => {
  difficultyLevel.value = level
  difficulty.value = difficultyOptions.find(opt => opt.level === level)?.name || '中級'
}

// 獲取遊戲速度
const getGameSpeed = () => {
  const baseSpeed = 1
  const timeMultiplier = Math.floor(gameTime.value / 30) * 0.2
  const difficultyMultiplier = difficultyLevel.value * 0.3
  return baseSpeed + timeMultiplier + difficultyMultiplier
}

// 獲取階梯生成率
const getStairSpawnRate = () => {
  const baseRate = 0.02
  const timeMultiplier = Math.floor(gameTime.value / 20) * 0.01
  const difficultyMultiplier = difficultyLevel.value * 0.01
  return baseRate + timeMultiplier + difficultyMultiplier
}

// 獲取危險階梯機率
const getDangerRate = () => {
  const baseRate = 0.3
  const timeMultiplier = Math.floor(gameTime.value / 40) * 0.05
  const difficultyMultiplier = difficultyLevel.value * 0.1
  return Math.min(0.8, baseRate + timeMultiplier + difficultyMultiplier)
}

// 獲取分數倍數
const getScoreMultiplier = () => {
  return 1 + difficultyLevel.value * 0.5
}

// 更新速度等級
const updateSpeedLevel = () => {
  const speed = getGameSpeed()
  if (speed < 1.5) {
    gameSpeed.value = '正常'
  } else if (speed < 2.5) {
    gameSpeed.value = '快速'
  } else if (speed < 3.5) {
    gameSpeed.value = '極速'
  } else {
    gameSpeed.value = '超音速'
  }
}

// 組件掛載
onMounted(() => {
  console.log('AI下樓梯組件掛載')
  // 從localStorage讀取最高分數
  const savedHighScore = localStorage.getItem('aiStaircaseHighScore')
  if (savedHighScore) {
    highScore.value = parseInt(savedHighScore)
  }
  
  // 添加鍵盤事件監聽
  window.addEventListener('keyup', handleKeyUp)
})

// 組件卸載
onUnmounted(() => {
  if (animationId.value) {
    cancelAnimationFrame(animationId.value)
  }
  // 保存最高分數
  localStorage.setItem('aiStaircaseHighScore', highScore.value.toString())
  
  // 移除鍵盤事件監聽
  window.removeEventListener('keyup', handleKeyUp)
})

// 監聽分數變化，保存最高分數
watch(highScore, (newValue) => {
  localStorage.setItem('aiStaircaseHighScore', newValue.toString())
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
  
  .score-info, .floor-info, .high-score-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .score-label, .floor-label, .high-score-label {
    font-weight: bold;
    font-size: 1.1rem;
  }
  
  .score-value, .floor-value, .high-score-value {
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
  border: 3px solid var(--border-color);
  border-radius: 12px;
  background: #000;
  cursor: pointer;
  transition: border-color 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
  }
}

.game-overlay, .pause-overlay {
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

.game-result, .pause-message {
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
    
    .final-score, .final-floor {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--primary-color);
      margin-bottom: 0.5rem;
    }
    
    .high-score {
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

.game-info {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin-top: 1rem;
  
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
}

@media (max-width: 768px) {
  .game-canvas {
    width: 100%;
    max-width: 350px;
    height: auto;
  }
  
  .game-info {
    grid-template-columns: 1fr;
  }
}
</style> 