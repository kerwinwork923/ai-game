<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🎨 AI畫圖你猜</h1>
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
            <h2>🎨 AI畫圖你猜</h2>
            <p>🤖 AI會畫圖，你來猜！看看你能不能猜中AI畫了什麼～</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>AI開始畫圖</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>觀察繪畫過程</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>猜測AI畫了什麼</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>看看猜得對不對</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我來畫圖，你來猜！準備好挑戰你的觀察力了嗎？"</p>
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
              <button class="btn restart-btn" @click="restartRound">🔄 重新開始</button>
              <button class="btn skip-btn" @click="skipDrawing" :disabled="!isDrawing">⏭️ 跳過繪畫</button>
            </div>
          </div>

          <!-- 繪畫區域 -->
          <div class="drawing-area card">
            <h3>🎨 AI繪畫過程</h3>
            <div class="canvas-container">
              <canvas 
                ref="canvas"
                width="400"
                height="400"
                class="drawing-canvas"
              ></canvas>
              <div class="drawing-overlay" v-if="!isDrawing && !drawingComplete">
                <p>等待AI開始畫圖...</p>
              </div>
              <div class="drawing-progress" v-if="isDrawing">
                <div class="progress-bar">
                  <div class="progress-fill" :style="{ width: drawingProgress + '%' }"></div>
                </div>
                <p>AI正在畫圖... {{ Math.round(drawingProgress) }}%</p>
              </div>
            </div>
          </div>

          <!-- 猜測區域 -->
          <div class="guess-area card" v-if="drawingComplete">
            <h3>🤔 你的猜測</h3>
            <div class="guess-input">
              <input 
                v-model="userGuess" 
                placeholder="輸入你猜的東西..."
                class="guess-text-input"
                @keydown.enter="submitGuess"
              >
              <button 
                class="btn submit-btn" 
                @click="submitGuess"
                :disabled="!userGuess.trim()"
              >
                🎯 提交猜測
              </button>
            </div>
            
            <!-- 快速選項 -->
            <div class="quick-options">
              <h4>💡 快速選項</h4>
              <div class="options-grid">
                <button 
                  v-for="option in quickOptions" 
                  :key="option"
                  class="option-btn"
                  @click="selectOption(option)"
                >
                  {{ option }}
                </button>
              </div>
            </div>
          </div>

          <!-- 結果區域 -->
          <div class="result-area card" v-if="showResult">
            <h3>📊 猜測結果</h3>
            <div class="result-content">
              <div class="ai-answer">
                <h4>🤖 AI畫的是:</h4>
                <p class="answer-text">{{ currentDrawing.answer }}</p>
              </div>
              
              <div class="user-answer">
                <h4>👤 你猜的是:</h4>
                <p class="guess-text">{{ userGuess }}</p>
              </div>
              
              <div class="result-judgment">
                <div class="judgment-icon">{{ isCorrect ? '✅' : '❌' }}</div>
                <div class="judgment-text">
                  {{ isCorrect ? '恭喜猜對了！' : '很遺憾猜錯了！' }}
                </div>
              </div>
              
              <div class="ai-feedback">
                <h4>🤖 AI的評價:</h4>
                <p>{{ aiFeedback }}</p>
              </div>
            </div>
            
            <div class="result-actions">
              <button class="btn" @click="nextRound">⏭️ 下一回合</button>
              <button class="btn btn-secondary" @click="restartGame">🔄 重新開始</button>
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
                :class="record.correct ? 'correct' : 'incorrect'"
              >
                <span class="history-round">第{{ record.round }}回合</span>
                <span class="history-answer">{{ record.answer }}</span>
                <span class="history-guess">{{ record.guess }}</span>
                <span class="history-result">{{ record.correct ? '✅' : '❌' }}</span>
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
const round = ref(1)
const score = ref(0)
const difficulty = ref('中等')
const isDrawing = ref(false)
const drawingComplete = ref(false)
const showResult = ref(false)
const userGuess = ref('')
const isCorrect = ref(false)
const drawingProgress = ref(0)
const gameHistory = ref([])

// 繪畫相關
const canvas = ref(null)
const ctx = ref(null)
const currentDrawing = ref(null)

// 快速選項
const quickOptions = ref([
  '貓', '狗', '房子', '樹', '花', '太陽', '月亮', '星星', '汽車', '飛機',
  '船', '魚', '鳥', '蝴蝶', '蘋果', '香蕉', '蛋糕', '杯子', '書', '手機',
  '兔子', '熊', '大象', '獅子', '老虎', '馬', '牛', '羊', '雞', '鴨',
  '烏龜', '蛇', '青蛙', '蜜蜂', '蜘蛛', '螞蟻', '蝸牛', '螃蟹', '蝦', '章魚',
  '城堡', '橋', '塔', '山', '海', '雲', '雨', '雪', '彩虹', '風',
  '球', '風箏', '氣球', '傘', '帽子', '鞋子', '衣服', '褲子', '裙子', '襪子',
  '鉛筆', '筆', '尺', '剪刀', '膠水', '紙', '信封', '郵票', '錢', '鑰匙',
  '時鐘', '手錶', '眼鏡', '耳機', '相機', '電視', '電腦', '鍵盤', '滑鼠', '喇叭',
  '吉他', '鋼琴', '鼓', '小提琴', '長笛', '薩克斯', '小號', '口琴', '豎琴', '貝斯',
  '足球', '籃球', '網球', '棒球', '排球', '羽毛球', '乒乓球', '高爾夫', '游泳', '跑步'
])

// 繪畫數據庫 - 改進版本
const drawingDatabase = [
  {
    answer: '貓',
    strokes: [
      // 貓臉輪廓
      { x: 200, y: 150, type: 'move' },
      { x: 180, y: 130, type: 'line' },
      { x: 160, y: 120, type: 'line' },
      { x: 140, y: 130, type: 'line' },
      { x: 120, y: 150, type: 'line' },
      { x: 120, y: 180, type: 'line' },
      { x: 140, y: 200, type: 'line' },
      { x: 180, y: 200, type: 'line' },
      { x: 200, y: 180, type: 'line' },
      { x: 200, y: 150, type: 'line' },
      // 左耳
      { x: 140, y: 130, type: 'move' },
      { x: 130, y: 110, type: 'line' },
      { x: 140, y: 100, type: 'line' },
      { x: 150, y: 110, type: 'line' },
      { x: 140, y: 130, type: 'line' },
      // 右耳
      { x: 180, y: 130, type: 'move' },
      { x: 190, y: 110, type: 'line' },
      { x: 200, y: 100, type: 'line' },
      { x: 210, y: 110, type: 'line' },
      { x: 180, y: 130, type: 'line' },
      // 左眼
      { x: 150, y: 140, type: 'move' },
      { x: 150, y: 140, type: 'circle', radius: 4 },
      // 右眼
      { x: 170, y: 140, type: 'move' },
      { x: 170, y: 140, type: 'circle', radius: 4 },
      // 鼻子
      { x: 160, y: 150, type: 'move' },
      { x: 160, y: 150, type: 'circle', radius: 2 },
      // 嘴巴
      { x: 160, y: 160, type: 'move' },
      { x: 155, y: 165, type: 'line' },
      { x: 165, y: 165, type: 'line' },
      // 鬍鬚
      { x: 120, y: 150, type: 'move' },
      { x: 110, y: 145, type: 'line' },
      { x: 120, y: 155, type: 'move' },
      { x: 110, y: 150, type: 'line' },
      { x: 120, y: 160, type: 'move' },
      { x: 110, y: 155, type: 'line' },
      { x: 200, y: 150, type: 'move' },
      { x: 210, y: 145, type: 'line' },
      { x: 200, y: 155, type: 'move' },
      { x: 210, y: 150, type: 'line' },
      { x: 200, y: 160, type: 'move' },
      { x: 210, y: 155, type: 'line' }
    ]
  },
  {
    answer: '房子',
    strokes: [
      // 房子主體
      { x: 150, y: 200, type: 'move' },
      { x: 150, y: 150, type: 'line' },
      { x: 250, y: 150, type: 'line' },
      { x: 250, y: 200, type: 'line' },
      { x: 150, y: 200, type: 'line' },
      // 屋頂
      { x: 150, y: 150, type: 'move' },
      { x: 200, y: 100, type: 'line' },
      { x: 250, y: 150, type: 'line' },
      // 門
      { x: 180, y: 200, type: 'move' },
      { x: 180, y: 170, type: 'line' },
      { x: 200, y: 170, type: 'line' },
      { x: 200, y: 200, type: 'line' },
      { x: 180, y: 200, type: 'line' },
      // 門把手
      { x: 195, y: 185, type: 'move' },
      { x: 195, y: 185, type: 'circle', radius: 2 },
      // 左窗戶
      { x: 160, y: 160, type: 'move' },
      { x: 160, y: 140, type: 'line' },
      { x: 180, y: 140, type: 'line' },
      { x: 180, y: 160, type: 'line' },
      { x: 160, y: 160, type: 'line' },
      // 右窗戶
      { x: 220, y: 160, type: 'move' },
      { x: 220, y: 140, type: 'line' },
      { x: 240, y: 140, type: 'line' },
      { x: 240, y: 160, type: 'line' },
      { x: 220, y: 160, type: 'line' },
      // 煙囪
      { x: 220, y: 120, type: 'move' },
      { x: 220, y: 100, type: 'line' },
      { x: 230, y: 100, type: 'line' },
      { x: 230, y: 120, type: 'line' },
      { x: 220, y: 120, type: 'line' }
    ]
  },
  {
    answer: '樹',
    strokes: [
      { x: 200, y: 250, type: 'move' },
      { x: 200, y: 200, type: 'line' },
      { x: 200, y: 180, type: 'line' },
      { x: 200, y: 160, type: 'line' },
      // 樹幹
      { x: 190, y: 200, type: 'move' },
      { x: 190, y: 250, type: 'line' },
      { x: 210, y: 250, type: 'line' },
      { x: 210, y: 200, type: 'line' },
      // 樹葉
      { x: 200, y: 160, type: 'move' },
      { x: 160, y: 140, type: 'line' },
      { x: 140, y: 160, type: 'line' },
      { x: 160, y: 180, type: 'line' },
      { x: 200, y: 160, type: 'line' },
      { x: 240, y: 140, type: 'line' },
      { x: 260, y: 160, type: 'line' },
      { x: 240, y: 180, type: 'line' },
      { x: 200, y: 160, type: 'line' }
    ]
  },
  {
    answer: '太陽',
    strokes: [
      { x: 200, y: 100, type: 'move' },
      { x: 200, y: 100, type: 'circle', radius: 30 },
      // 光線
      { x: 170, y: 100, type: 'move' },
      { x: 150, y: 100, type: 'line' },
      { x: 250, y: 100, type: 'move' },
      { x: 270, y: 100, type: 'line' },
      { x: 200, y: 70, type: 'move' },
      { x: 200, y: 50, type: 'line' },
      { x: 200, y: 130, type: 'move' },
      { x: 200, y: 150, type: 'line' },
      { x: 170, y: 70, type: 'move' },
      { x: 150, y: 50, type: 'line' },
      { x: 230, y: 70, type: 'move' },
      { x: 250, y: 50, type: 'line' },
      { x: 170, y: 130, type: 'move' },
      { x: 150, y: 150, type: 'line' },
      { x: 230, y: 130, type: 'move' },
      { x: 250, y: 150, type: 'line' }
    ]
  },
  {
    answer: '狗',
    strokes: [
      { x: 200, y: 150, type: 'move' },
      { x: 180, y: 130, type: 'line' },
      { x: 160, y: 120, type: 'line' },
      { x: 140, y: 130, type: 'line' },
      { x: 120, y: 150, type: 'line' },
      { x: 120, y: 180, type: 'line' },
      { x: 140, y: 200, type: 'line' },
      { x: 180, y: 200, type: 'line' },
      { x: 200, y: 180, type: 'line' },
      { x: 200, y: 150, type: 'line' },
      // 耳朵
      { x: 140, y: 130, type: 'move' },
      { x: 130, y: 110, type: 'line' },
      { x: 140, y: 100, type: 'line' },
      { x: 150, y: 110, type: 'line' },
      { x: 180, y: 130, type: 'move' },
      { x: 190, y: 110, type: 'line' },
      { x: 200, y: 100, type: 'line' },
      { x: 210, y: 110, type: 'line' },
      // 眼睛
      { x: 150, y: 140, type: 'move' },
      { x: 150, y: 140, type: 'circle', radius: 3 },
      { x: 170, y: 140, type: 'move' },
      { x: 170, y: 140, type: 'circle', radius: 3 },
      // 鼻子
      { x: 160, y: 150, type: 'move' },
      { x: 160, y: 150, type: 'circle', radius: 2 },
      // 嘴巴
      { x: 160, y: 160, type: 'move' },
      { x: 150, y: 165, type: 'line' },
      { x: 170, y: 165, type: 'line' },
      // 舌頭
      { x: 160, y: 165, type: 'move' },
      { x: 160, y: 175, type: 'line' }
    ]
  },
  {
    answer: '花',
    strokes: [
      { x: 200, y: 200, type: 'move' },
      { x: 200, y: 150, type: 'line' },
      // 花瓣
      { x: 200, y: 150, type: 'move' },
      { x: 200, y: 150, type: 'circle', radius: 20 },
      { x: 180, y: 150, type: 'move' },
      { x: 180, y: 150, type: 'circle', radius: 15 },
      { x: 220, y: 150, type: 'move' },
      { x: 220, y: 150, type: 'circle', radius: 15 },
      { x: 200, y: 130, type: 'move' },
      { x: 200, y: 130, type: 'circle', radius: 15 },
      { x: 200, y: 170, type: 'move' },
      { x: 200, y: 170, type: 'circle', radius: 15 },
      // 花心
      { x: 200, y: 150, type: 'move' },
      { x: 200, y: 150, type: 'circle', radius: 8 },
      // 葉子
      { x: 200, y: 180, type: 'move' },
      { x: 180, y: 200, type: 'line' },
      { x: 200, y: 190, type: 'move' },
      { x: 220, y: 210, type: 'line' }
    ]
  },
  {
    answer: '月亮',
    strokes: [
      { x: 200, y: 100, type: 'move' },
      { x: 200, y: 100, type: 'circle', radius: 40 },
      { x: 220, y: 100, type: 'move' },
      { x: 220, y: 100, type: 'circle', radius: 35 },
      { x: 220, y: 100, type: 'move' },
      { x: 220, y: 100, type: 'fill', color: '#ffffff' }
    ]
  },
  {
    answer: '汽車',
    strokes: [
      { x: 150, y: 200, type: 'move' },
      { x: 150, y: 180, type: 'line' },
      { x: 250, y: 180, type: 'line' },
      { x: 250, y: 200, type: 'line' },
      { x: 150, y: 200, type: 'line' },
      // 車身
      { x: 160, y: 180, type: 'move' },
      { x: 160, y: 160, type: 'line' },
      { x: 240, y: 160, type: 'line' },
      { x: 240, y: 180, type: 'line' },
      // 車窗
      { x: 170, y: 160, type: 'move' },
      { x: 170, y: 170, type: 'line' },
      { x: 230, y: 170, type: 'line' },
      { x: 230, y: 160, type: 'line' },
      // 輪子
      { x: 170, y: 200, type: 'move' },
      { x: 170, y: 200, type: 'circle', radius: 15 },
      { x: 230, y: 200, type: 'move' },
      { x: 230, y: 200, type: 'circle', radius: 15 }
    ]
  }
]

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  initCanvas()
  startDrawing()
}

// 初始化畫布
const initCanvas = () => {
  if (canvas.value) {
    ctx.value = canvas.value.getContext('2d')
    
    // 設置白色背景
    ctx.value.fillStyle = '#ffffff'
    ctx.value.fillRect(0, 0, 400, 400)
    
    // 設置繪畫樣式
    ctx.value.strokeStyle = '#000000'
    ctx.value.lineWidth = 2.5
    ctx.value.lineCap = 'round'
    ctx.value.lineJoin = 'round'
    ctx.value.shadowBlur = 1
    ctx.value.shadowColor = 'rgba(0, 0, 0, 0.3)'
  }
}

// 開始繪畫
const startDrawing = () => {
  isDrawing.value = true
  drawingComplete.value = false
  showResult.value = false
  userGuess.value = ''
  drawingProgress.value = 0
  
  // 確保ctx存在
  if (!ctx.value) {
    console.error('ctx is null, reinitializing canvas')
    initCanvas()
    return
  }
  
  // 隨機選擇一個繪畫
  currentDrawing.value = drawingDatabase[Math.floor(Math.random() * drawingDatabase.length)]
  
  // 清空畫布
  ctx.value.fillStyle = '#ffffff'
  ctx.value.fillRect(0, 0, 400, 400)
  
  // 開始繪畫動畫
  animateDrawing()
}

// 動畫繪畫
const animateDrawing = () => {
  const strokes = currentDrawing.value.strokes
  let currentStroke = 0
  
  const drawNextStroke = () => {
    if (currentStroke >= strokes.length) {
      isDrawing.value = false
      drawingComplete.value = true
      return
    }
    
    const stroke = strokes[currentStroke]
    
    if (stroke.type === 'move') {
      ctx.value.beginPath()
      ctx.value.moveTo(stroke.x, stroke.y)
    } else if (stroke.type === 'line') {
      ctx.value.lineTo(stroke.x, stroke.y)
      ctx.value.stroke()
    } else if (stroke.type === 'circle') {
      ctx.value.beginPath()
      ctx.value.arc(stroke.x, stroke.y, stroke.radius, 0, 2 * Math.PI)
      ctx.value.fill()
    }
    
    currentStroke++
    drawingProgress.value = (currentStroke / strokes.length) * 100
    
    // 繼續下一筆
    setTimeout(drawNextStroke, 100 + Math.random() * 200)
  }
  
  drawNextStroke()
}

// 跳過繪畫
const skipDrawing = () => {
  isDrawing.value = false
  drawingComplete.value = true
  drawingProgress.value = 100
}

// 選擇快速選項
const selectOption = (option) => {
  userGuess.value = option
}

// 提交猜測
const submitGuess = () => {
  if (!userGuess.value.trim()) return
  
  isCorrect.value = userGuess.value.trim().toLowerCase() === currentDrawing.value.answer.toLowerCase()
  
  if (isCorrect.value) {
    score.value += 10
  }
  
  // 記錄遊戲歷史
  gameHistory.value.push({
    round: round.value,
    answer: currentDrawing.value.answer,
    guess: userGuess.value,
    correct: isCorrect.value
  })
  
  showResult.value = true
}

// 下一回合
const nextRound = () => {
  round.value++
  startDrawing()
}

// 重新開始回合
const restartRound = () => {
  startDrawing()
}

// 重新開始遊戲
const restartGame = () => {
  round.value = 1
  score.value = 0
  gameHistory.value = []
  startDrawing()
}

// 計算屬性
const aiFeedback = computed(() => {
  if (isCorrect.value) {
    return '太棒了！你的觀察力很敏銳！'
  } else {
    return `我畫的是${currentDrawing.value.answer}，下次要更仔細觀察哦！`
  }
})

// 組件掛載
onMounted(() => {
  nextTick(() => {
    if (canvas.value) {
      ctx.value = canvas.value.getContext('2d')
    }
  })
})

// 監聽遊戲狀態變化
watch(gameStarted, (newValue) => {
  if (newValue) {
    console.log('遊戲開始，初始化畫布')
    nextTick(() => {
      if (canvas.value) {
        console.log('找到畫布元素，初始化ctx')
        ctx.value = canvas.value.getContext('2d')
        console.log('ctx初始化完成:', ctx.value)
        startDrawing()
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
    justify-content: space-around;
    margin-bottom: 1rem;
  }
  
  .status-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    
    .label {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }
    
    .value {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--primary-color);
    }
  }
  
  .game-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

.drawing-area {
  margin-bottom: 2rem;
  
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.canvas-container {
  position: relative;
  display: flex;
  justify-content: center;
  margin-bottom: 1rem;
}

.drawing-canvas {
  border: 2px solid var(--border-color);
  border-radius: 8px;
  background: white;
  transition: border-color 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
  }
}

.drawing-overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: var(--text-secondary);
  pointer-events: none;
  
  p {
    margin: 0;
    font-size: 1.1rem;
  }
}

.drawing-progress {
  position: absolute;
  bottom: -40px;
  left: 0;
  right: 0;
  text-align: center;
  
  .progress-bar {
    width: 100%;
    height: 8px;
    background: var(--bg-tertiary);
    border-radius: 4px;
    overflow: hidden;
    margin-bottom: 0.5rem;
    
    .progress-fill {
      height: 100%;
      background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
      transition: width 0.3s ease;
    }
  }
  
  p {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

.guess-area {
  margin-bottom: 2rem;
  
  h3 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.guess-input {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.guess-text-input {
  flex: 1;
  padding: 0.75rem;
  border: 2px solid var(--border-color);
  border-radius: 8px;
  background: var(--bg-tertiary);
  color: var(--text-primary);
  font-size: 1rem;
  
  &:focus {
    outline: none;
    border-color: var(--primary-color);
  }
  
  &::placeholder {
    color: var(--text-secondary);
  }
}

.submit-btn {
  white-space: nowrap;
}

.quick-options {
  h4 {
    color: var(--text-secondary);
    margin-bottom: 1rem;
  }
}

.options-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(80px, 1fr));
  gap: 0.5rem;
}

.option-btn {
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  color: var(--text-primary);
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9rem;
  
  &:hover {
    background: var(--primary-color);
    border-color: var(--primary-color);
  }
}

.result-area {
  margin-bottom: 2rem;
  
  h3 {
    color: var(--accent-color);
    margin-bottom: 1rem;
    text-align: center;
  }
}

.result-content {
  margin-bottom: 2rem;
}

.ai-answer, .user-answer {
  margin-bottom: 1rem;
  
  h4 {
    color: var(--text-secondary);
    margin-bottom: 0.5rem;
  }
  
  .answer-text, .guess-text {
    font-size: 1.2rem;
    font-weight: bold;
    color: var(--text-primary);
  }
}

.result-judgment {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  padding: 1rem;
  background: var(--bg-tertiary);
  border-radius: 8px;
  
  .judgment-icon {
    font-size: 2rem;
  }
  
  .judgment-text {
    font-size: 1.1rem;
    font-weight: bold;
    color: var(--text-primary);
  }
}

.ai-feedback {
  h4 {
    color: var(--text-secondary);
    margin-bottom: 0.5rem;
  }
  
  p {
    color: var(--text-primary);
    font-style: italic;
  }
}

.result-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.game-history {
  h3 {
    color: var(--primary-color);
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
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background: var(--bg-tertiary);
  border-radius: 6px;
  font-size: 0.9rem;
  
  &.correct {
    border-left: 3px solid var(--accent-color);
  }
  
  &.incorrect {
    border-left: 3px solid #ff6b6b;
  }
  
  .history-round {
    color: var(--text-secondary);
    min-width: 60px;
  }
  
  .history-answer {
    color: var(--text-primary);
    font-weight: bold;
    min-width: 60px;
  }
  
  .history-guess {
    color: var(--text-secondary);
    flex: 1;
    text-align: center;
  }
  
  .history-result {
    font-size: 1.2rem;
  }
}
</style> 