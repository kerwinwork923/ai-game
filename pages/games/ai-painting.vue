<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🎨 AI繪畫大師</h1>
        <div class="game-stats">
          <span class="stat">回合: {{ round }}</span>
          <span class="stat">得分: {{ score }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🎨 AI繪畫大師</h2>
            <p>🤖 你來畫圖，AI來猜！看看AI能不能猜中你畫了什麼～</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>在畫板上畫出你想畫的東西</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>AI會分析你的畫作</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>看看AI猜得對不對</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>挑戰更高難度！</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我準備好了！讓我來猜猜你畫了什麼吧！"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始遊戲</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 遊戲狀態 -->
          <div class="game-status card">
            <div class="status-info">
              <div class="status-item">
                <span class="label">回合:</span>
                <span class="value">{{ round }}</span>
              </div>
              <div class="status-item">
                <span class="label">得分:</span>
                <span class="value">{{ score }}</span>
              </div>
              <div class="status-item">
                <span class="label">難度:</span>
                <span class="value">{{ difficulty }}</span>
              </div>
            </div>
            
            <div class="game-controls">
              <button class="btn clear-btn" @click="clearCanvas">🧹 清除畫板</button>
              <button class="btn guess-btn" @click="aiGuess" :disabled="!hasDrawing">🤖 AI猜測</button>
            </div>
          </div>

          <!-- 繪畫區域 -->
          <div class="drawing-area card">
            <h3>🎨 畫板</h3>
            <div class="canvas-container">
              <canvas 
                ref="canvas"
                width="400"
                height="400"
                class="drawing-canvas"
                @mousedown="startDrawing"
                @mousemove="draw"
                @mouseup="stopDrawing"
                @mouseleave="stopDrawing"
                @touchstart="startDrawing"
                @touchmove="draw"
                @touchend="stopDrawing"
              ></canvas>
              <div class="canvas-overlay" v-if="!hasDrawing">
                <p>在這裡畫出你想讓AI猜的東西</p>
              </div>
            </div>
            
            <!-- 繪畫工具 -->
            <div class="drawing-tools">
              <div class="tool-group">
                <label>顏色:</label>
                <input type="color" v-model="drawingColor" class="color-picker">
              </div>
              <div class="tool-group">
                <label>筆刷大小:</label>
                <input type="range" v-model="brushSize" min="1" max="20" class="brush-slider">
                <span class="brush-size">{{ brushSize }}px</span>
              </div>
            </div>
          </div>

          <!-- AI猜測區域 -->
          <div class="ai-guess-area card">
            <h3>🤖 AI分析</h3>
            <div class="guess-content" v-if="isAnalyzing">
              <div class="analyzing-indicator">
                <div class="scan-line"></div>
                <p>AI正在分析你的畫作...</p>
                <div class="analysis-dots">
                  <span></span>
                  <span></span>
                  <span></span>
                </div>
              </div>
            </div>
            
            <div class="guess-result" v-else-if="guessResult">
              <div class="ai-guess">
                <h4>🤖 AI猜測:</h4>
                <div class="guess-options">
                  <div 
                    v-for="(guess, index) in guessResult.guesses" 
                    :key="index"
                    class="guess-option"
                    :class="{ correct: guess.correct }"
                  >
                    <span class="guess-rank">{{ index + 1 }}</span>
                    <span class="guess-text">{{ guess.text }}</span>
                    <span class="guess-confidence">{{ guess.confidence }}%</span>
                  </div>
                </div>
              </div>
              
              <div class="guess-feedback">
                <h4>AI的評價:</h4>
                <p>{{ guessResult.feedback }}</p>
              </div>
              
              <div class="guess-actions">
                <button class="btn correct-btn" @click="markCorrect">✅ 猜對了</button>
                <button class="btn wrong-btn" @click="markWrong">❌ 猜錯了</button>
              </div>
            </div>
            
            <div class="guess-prompt" v-else>
              <p>畫完後點擊「AI猜測」按鈕</p>
            </div>
          </div>

          <!-- 遊戲歷史 -->
          <div class="game-history card">
            <h3>📊 遊戲歷史</h3>
            <div class="history-list">
              <div 
                v-for="(record, index) in gameHistory" 
                :key="index"
                class="history-item"
                :class="record.result"
              >
                <span class="history-round">第{{ record.round }}回合</span>
                <span class="history-guess">{{ record.aiGuess }}</span>
                <span class="history-result">{{ record.result === 'correct' ? '✅' : '❌' }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 遊戲結果 -->
        <div class="game-result" v-if="gameEnded">
          <div class="result-card card">
            <h2>🎉 遊戲結束！</h2>
            <div class="result-stats">
              <p>🏆 總得分: <strong>{{ score }}</strong></p>
              <p>🎯 正確率: <strong>{{ accuracy }}%</strong></p>
              <p>🤖 AI表現: <strong>{{ aiPerformance }}</strong></p>
            </div>
            
            <div class="ai-feedback">
              <h3>🤖 AI的感想</h3>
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
import { ref, computed, onMounted, watch, nextTick } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameEnded = ref(false)
const round = ref(0)
const score = ref(0)
const difficulty = ref('簡單')
const isAnalyzing = ref(false)
const hasDrawing = ref(false)
const guessResult = ref(null)
const gameHistory = ref([])

// 繪畫相關
const canvas = ref(null)
const ctx = ref(null)
const isDrawing = ref(false)
const drawingColor = ref('#000000')
const brushSize = ref(5)

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  round.value = 1
  score.value = 0
  gameHistory.value = []
  initCanvas()
}

// 初始化畫布
const initCanvas = () => {
  if (canvas.value) {
    ctx.value = canvas.value.getContext('2d')
    
    // 設置白色背景
    ctx.value.fillStyle = '#ffffff'
    ctx.value.fillRect(0, 0, 400, 400)
    
    // 設置繪畫樣式
    ctx.value.strokeStyle = drawingColor.value
    ctx.value.lineWidth = brushSize.value
    ctx.value.lineCap = 'round'
    ctx.value.lineJoin = 'round'
    
    // 設置抗鋸齒
    ctx.value.imageSmoothingEnabled = true
    ctx.value.imageSmoothingQuality = 'high'
  }
}

// 開始繪畫
const startDrawing = (event) => {
  console.log('開始繪畫', event)
  if (!ctx.value) {
    console.error('ctx is null, reinitializing canvas')
    initCanvas()
    return
  }
  
  isDrawing.value = true
  hasDrawing.value = true
  
  // 設置當前顏色和筆刷大小
  ctx.value.strokeStyle = drawingColor.value
  ctx.value.lineWidth = brushSize.value
  
  // 處理觸摸事件
  const clientX = event.touches ? event.touches[0].clientX : event.clientX
  const clientY = event.touches ? event.touches[0].clientY : event.clientY
  
  const rect = canvas.value.getBoundingClientRect()
  const x = clientX - rect.left
  const y = clientY - rect.top
  
  console.log('繪畫位置:', x, y)
  
  ctx.value.beginPath()
  ctx.value.moveTo(x, y)
}

// 繪畫
const draw = (event) => {
  if (!isDrawing.value || !ctx.value) return
  
  // 確保顏色和筆刷大小是最新的
  ctx.value.strokeStyle = drawingColor.value
  ctx.value.lineWidth = brushSize.value
  
  // 處理觸摸事件
  const clientX = event.touches ? event.touches[0].clientX : event.clientX
  const clientY = event.touches ? event.touches[0].clientY : event.clientY
  
  const rect = canvas.value.getBoundingClientRect()
  const x = clientX - rect.left
  const y = clientY - rect.top
  
  ctx.value.lineTo(x, y)
  ctx.value.stroke()
}

// 停止繪畫
const stopDrawing = () => {
  isDrawing.value = false
}

// 清除畫布
const clearCanvas = () => {
  ctx.value.fillStyle = '#ffffff'
  ctx.value.fillRect(0, 0, 400, 400)
  hasDrawing.value = false
  guessResult.value = null
}

// AI猜測
const aiGuess = async () => {
  if (!hasDrawing.value) return
  
  isAnalyzing.value = true
  
  // 模擬AI分析時間
  await new Promise(resolve => setTimeout(resolve, 2000 + Math.random() * 2000))
  
  // 生成AI猜測結果
  const guesses = generateAIGuesses()
  const feedback = generateAIFeedback()
  
  guessResult.value = {
    guesses: guesses,
    feedback: feedback
  }
  
  isAnalyzing.value = false
}

// 生成AI猜測
const generateAIGuesses = () => {
  const commonObjects = [
    '貓', '狗', '房子', '樹', '花', '太陽', '月亮', '星星', '汽車', '飛機',
    '船', '魚', '鳥', '蝴蝶', '蘋果', '香蕉', '蛋糕', '杯子', '書', '手機',
    '電腦', '電視', '椅子', '桌子', '門', '窗戶', '雲', '雨', '雪', '山',
    '海', '沙灘', '森林', '城堡', '橋', '路', '燈', '鐘', '鑰匙', '錢包'
  ]
  
  const guesses = []
  const usedIndices = new Set()
  
  for (let i = 0; i < 3; i++) {
    let randomIndex
    do {
      randomIndex = Math.floor(Math.random() * commonObjects.length)
    } while (usedIndices.has(randomIndex))
    
    usedIndices.add(randomIndex)
    
    guesses.push({
      text: commonObjects[randomIndex],
      confidence: Math.floor(Math.random() * 40) + 60, // 60-100%
      correct: false
    })
  }
  
  // 按信心度排序
  guesses.sort((a, b) => b.confidence - a.confidence)
  
  return guesses
}

// 生成AI反饋
const generateAIFeedback = () => {
  const feedbacks = [
    '哇！你的畫技真的很棒！線條很流暢，我很容易就認出來了！',
    '不錯的畫作！雖然有些細節可以再完善，但整體感覺很好！',
    '很有趣的畫風！你的創意讓我印象深刻！',
    '畫得很用心呢！我喜歡你的繪畫風格！',
    '哇！這是我見過的最棒的畫作之一！你很有天賦！'
  ]
  
  return feedbacks[Math.floor(Math.random() * feedbacks.length)]
}

// 標記正確
const markCorrect = () => {
  if (guessResult.value) {
    guessResult.value.guesses[0].correct = true
    score.value += 10
    gameHistory.value.push({
      round: round.value,
      aiGuess: guessResult.value.guesses[0].text,
      result: 'correct'
    })
    
    nextRound()
  }
}

// 標記錯誤
const markWrong = () => {
  if (guessResult.value) {
    gameHistory.value.push({
      round: round.value,
      aiGuess: guessResult.value.guesses[0].text,
      result: 'wrong'
    })
    
    nextRound()
  }
}

// 下一回合
const nextRound = () => {
  round.value++
  
  if (round.value > 5) {
    endGame()
  } else {
    clearCanvas()
    guessResult.value = null
  }
}

// 結束遊戲
const endGame = () => {
  gameEnded.value = true
}

// 再玩一次
const playAgain = () => {
  gameStarted.value = false
  gameEnded.value = false
  round.value = 0
  score.value = 0
  gameHistory.value = []
  guessResult.value = null
}

// 計算屬性
const accuracy = computed(() => {
  if (gameHistory.value.length === 0) return 0
  const correct = gameHistory.value.filter(record => record.result === 'correct').length
  return Math.round((correct / gameHistory.value.length) * 100)
})

const aiPerformance = computed(() => {
  if (accuracy.value >= 80) return '⭐⭐⭐⭐⭐ 大師級'
  if (accuracy.value >= 60) return '⭐⭐⭐⭐ 專業級'
  if (accuracy.value >= 40) return '⭐⭐⭐ 進階級'
  if (accuracy.value >= 20) return '⭐⭐ 初級'
  return '⭐ 新手'
})

const aiFeedback = computed(() => {
  if (accuracy.value >= 80) {
    return '哇！你的繪畫技巧簡直太厲害了！我幾乎每次都能猜對，你真是個天才畫家！🎨✨'
  } else if (accuracy.value >= 60) {
    return '太棒了！你的畫作真的很棒！我學到了很多，希望下次能猜得更準確！😊'
  } else if (accuracy.value >= 40) {
    return '不錯的嘗試！你的創意很豐富，雖然我有些猜錯了，但我很享受這個過程！🎨'
  } else {
    return '謝謝你和我一起玩遊戲！每個畫家都有自己的風格，我還在學習中！🤗'
  }
})

// 監聽顏色和筆刷大小變化
watch(drawingColor, (newColor) => {
  if (ctx.value) {
    ctx.value.strokeStyle = newColor
  }
})

watch(brushSize, (newSize) => {
  if (ctx.value) {
    ctx.value.lineWidth = parseInt(newSize)
  }
})

onMounted(() => {
  // 初始化畫布
  nextTick(() => {
    if (canvas.value) {
      ctx.value = canvas.value.getContext('2d')
      
      // 設置白色背景
      ctx.value.fillStyle = '#ffffff'
      ctx.value.fillRect(0, 0, 400, 400)
      
      // 設置繪畫樣式
      ctx.value.strokeStyle = drawingColor.value
      ctx.value.lineWidth = brushSize.value
      ctx.value.lineCap = 'round'
      ctx.value.lineJoin = 'round'
      
      // 設置抗鋸齒
      ctx.value.imageSmoothingEnabled = true
      ctx.value.imageSmoothingQuality = 'high'
    }
  })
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
      color: var(--primary-color);
      font-weight: bold;
    }
  }
}

.game-controls {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  
  .clear-btn {
    background: var(--secondary-color);
  }
  
  .guess-btn {
    background: var(--accent-color);
    
    &:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
  }
}

// 繪畫區域
.drawing-area {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1.5rem;
    text-align: center;
  }
}

.canvas-container {
  position: relative;
  display: flex;
  justify-content: center;
  margin-bottom: 1.5rem;
  pointer-events: auto;
}

.drawing-canvas {
  border: 2px solid var(--border-color);
  border-radius: 8px;
  background: white;
  cursor: crosshair;
  transition: border-color 0.3s ease;
  pointer-events: auto;
  user-select: none;
  touch-action: none;
  
  &:hover {
    border-color: var(--primary-color);
  }
}

.canvas-overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: var(--text-secondary);
  pointer-events: none;
  z-index: 1;
  
  p {
    margin: 0;
    font-size: 1.1rem;
  }
}

// 繪畫工具
.drawing-tools {
  display: flex;
  gap: 2rem;
  justify-content: center;
  align-items: center;
}

.tool-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  
  label {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

.color-picker {
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: none;
  
  &::-webkit-color-swatch-wrapper {
    padding: 0;
  }
  
  &::-webkit-color-swatch {
    border: none;
    border-radius: 8px;
  }
}

.brush-slider {
  width: 100px;
  height: 6px;
  background: var(--bg-tertiary);
  border-radius: 3px;
  outline: none;
  
  &::-webkit-slider-thumb {
    appearance: none;
    width: 16px;
    height: 16px;
    background: var(--primary-color);
    border-radius: 50%;
    cursor: pointer;
  }
}

.brush-size {
  color: var(--text-secondary);
  font-size: 0.9rem;
  min-width: 30px;
}

// AI猜測區域
.ai-guess-area {
  h3 {
    color: var(--secondary-color);
    margin-bottom: 1.5rem;
    text-align: center;
  }
}

.guess-content {
  min-height: 200px;
}

.analyzing-indicator {
  text-align: center;
  padding: 2rem;
  
  .scan-line {
    width: 100%;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--primary-color), transparent);
    margin-bottom: 1rem;
    animation: scan 2s ease-in-out infinite;
  }
  
  p {
    color: var(--primary-color);
    font-weight: bold;
    margin-bottom: 1rem;
  }
}

.analysis-dots {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  
  span {
    width: 8px;
    height: 8px;
    background: var(--primary-color);
    border-radius: 50%;
    animation: pulse 1.5s ease-in-out infinite;
    
    &:nth-child(2) {
      animation-delay: 0.2s;
    }
    
    &:nth-child(3) {
      animation-delay: 0.4s;
    }
  }
}

.guess-result {
  .ai-guess {
    margin-bottom: 1.5rem;
    
    h4 {
      color: var(--primary-color);
      margin-bottom: 1rem;
    }
  }
}

.guess-options {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.guess-option {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  border-left: 3px solid var(--border-color);
  transition: all 0.3s ease;
  
  &.correct {
    border-left-color: var(--accent-color);
    background: rgba(0, 255, 136, 0.1);
  }
  
  .guess-rank {
    width: 24px;
    height: 24px;
    background: var(--primary-color);
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 0.8rem;
  }
  
  .guess-text {
    flex: 1;
    color: var(--text-primary);
    font-weight: 500;
  }
  
  .guess-confidence {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

.guess-feedback {
  margin-bottom: 1.5rem;
  
  h4 {
    color: var(--secondary-color);
    margin-bottom: 0.5rem;
  }
  
  p {
    color: var(--text-secondary);
    line-height: 1.6;
  }
}

.guess-actions {
  display: flex;
  gap: 1rem;
  
  .correct-btn {
    background: var(--accent-color);
  }
  
  .wrong-btn {
    background: #ff4444;
  }
}

.guess-prompt {
  text-align: center;
  padding: 2rem;
  color: var(--text-secondary);
}

// 遊戲歷史
.game-history {
  h3 {
    color: var(--accent-color);
    margin-bottom: 1.5rem;
    text-align: center;
  }
}

.history-list {
  max-height: 200px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  
  &.correct {
    border-left: 3px solid var(--accent-color);
  }
  
  &.wrong {
    border-left: 3px solid #ff4444;
  }
  
  .history-round {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
  
  .history-guess {
    color: var(--text-primary);
    font-weight: 500;
  }
  
  .history-result {
    font-size: 1.2rem;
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
  
  .drawing-tools {
    flex-direction: column;
    gap: 1rem;
  }
  
  .guess-actions {
    flex-direction: column;
  }
  
  .result-actions {
    flex-direction: column;
  }
}
</style> 