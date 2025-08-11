<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">AI猜數字</h1>
        <div class="game-stats">
          <span class="stat">回合: {{ round }}</span>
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
            <h2>🎯 AI讀心術遊戲</h2>
            <p>🤖 AI說它會讀心術！讓它猜猜你心裡在想什麼數字～</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>想一個1-100之間的數字</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>AI會猜測你的數字</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>告訴AI猜得對不對</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>看看AI多快能猜中！</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我準備好了！讓我來讀取你的想法吧～"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始挑戰AI</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- AI猜測區域 -->
          <div class="ai-section card">
            <div class="ai-header">
              <div class="ai-avatar">🤖</div>
              <div class="ai-info">
                <h3>AI助手</h3>
                <p>正在學習你的思維模式...</p>
              </div>
            </div>
            
            <div class="ai-guess">
              <div class="guess-number">{{ currentGuess }}</div>
              <p class="guess-text">🤖 AI: "我猜你的數字是 {{ currentGuess }}，對嗎？"</p>
            </div>
            
            <div class="ai-thinking" v-if="isThinking">
              <div class="thinking-dots">
                <span></span>
                <span></span>
                <span></span>
              </div>
              <p>🤖 AI正在讀取你的想法...</p>
            </div>
          </div>

          <!-- 玩家回應區域 -->
          <div class="player-section card">
            <h3>你的回應</h3>
            <div class="response-buttons">
              <button 
                class="response-btn too-low" 
                @click="respond('too-low')"
                :disabled="isThinking"
              >
                太小了
              </button>
              <button 
                class="response-btn correct" 
                @click="respond('correct')"
                :disabled="isThinking"
              >
                猜對了！
              </button>
              <button 
                class="response-btn too-high" 
                @click="respond('too-high')"
                :disabled="isThinking"
              >
                太大了
              </button>
            </div>
            
            <div class="game-history">
              <h4>猜測歷史</h4>
              <div class="history-list">
                <div 
                  v-for="(guess, index) in guessHistory" 
                  :key="index"
                  class="history-item"
                  :class="guess.response"
                >
                  <span class="guess-num">{{ guess.number }}</span>
                  <span class="guess-response">{{ getResponseText(guess.response) }}</span>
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
                <p>🤖 AI用了 <strong>{{ round }}</strong> 次就猜中了你的數字！</p>
                <p>🎯 你的分數: <strong>{{ score }}</strong></p>
              </div>
              
              <div class="ai-analysis">
                <h3>🤖 AI的感想</h3>
                <p>{{ aiAnalysis }}</p>
              </div>
            
            <div class="result-actions">
              <button class="btn" @click="playAgain">再玩一次</button>
              <NuxtLink to="/" class="btn btn-secondary">返回首頁</NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const gameEnded = ref(false)
const isThinking = ref(false)
const round = ref(0)
const score = ref(0)
const currentGuess = ref(0)
const guessHistory = ref([])
const targetNumber = ref(0)

// AI學習參數
const aiMin = ref(1)
const aiMax = ref(100)
const aiLearningRate = ref(0.1)

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  gameEnded.value = false
  round.value = 0
  score.value = 0
  guessHistory.value = []
  aiMin.value = 1
  aiMax.value = 100
  
  // 讓玩家選擇數字（這裡簡化為隨機生成）
  targetNumber.value = Math.floor(Math.random() * 100) + 1
  console.log('目標數字:', targetNumber.value)
  
  makeGuess()
}

// AI猜測
const makeGuess = () => {
  isThinking.value = true
  
  // 模擬AI思考時間
  setTimeout(() => {
    round.value++
    
    // 使用二分法 + 隨機偏移來模擬AI學習
    const baseGuess = Math.floor((aiMin.value + aiMax.value) / 2)
    const randomOffset = Math.floor(Math.random() * 10) - 5
    currentGuess.value = Math.max(aiMin.value, Math.min(aiMax.value, baseGuess + randomOffset))
    
    isThinking.value = false
  }, 1000 + Math.random() * 1000)
}

// 玩家回應
const respond = (response) => {
  const guess = {
    number: currentGuess.value,
    response: response
  }
  
  guessHistory.value.push(guess)
  
  // AI學習
  if (response === 'too-low') {
    aiMin.value = Math.max(aiMin.value, currentGuess.value + 1)
  } else if (response === 'too-high') {
    aiMax.value = Math.min(aiMax.value, currentGuess.value - 1)
  } else if (response === 'correct') {
    // 遊戲結束
    gameEnded.value = true
    score.value = Math.max(0, 100 - round.value * 10)
    return
  }
  
  // 繼續猜測
  makeGuess()
}

// 獲取回應文字
const getResponseText = (response) => {
  switch (response) {
    case 'too-low': return '太小了'
    case 'too-high': return '太大了'
    case 'correct': return '猜對了！'
    default: return ''
  }
}

// AI分析文字
const aiAnalysis = computed(() => {
  if (round.value <= 3) {
    return '🎉 哇！我很快就猜中了！你的思維模式很規律呢，我喜歡和你玩遊戲～'
  } else if (round.value <= 6) {
    return '😊 不錯的挑戰！我花了一些時間來理解你的思維模式，你真是個有趣的玩家！'
  } else {
    return '🤔 哇！你真是個難以預測的玩家！我學到了很多，下次我會更厲害的！'
  }
})

// 再玩一次
const playAgain = () => {
  gameStarted.value = false
  gameEnded.value = false
}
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
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  max-width: 1000px;
  margin: 0 auto;
}

// AI區域
.ai-section {
  .ai-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 2rem;
    
    .ai-avatar {
      font-size: 3rem;
      width: 80px;
      height: 80px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--bg-tertiary);
      border-radius: 50%;
      border: 2px solid var(--primary-color);
      animation: pulse 2s ease-in-out infinite;
    }
    
    .ai-info {
      h3 {
        color: var(--primary-color);
        margin-bottom: 0.5rem;
      }
      
      p {
        color: var(--text-secondary);
        font-size: 0.9rem;
      }
    }
  }
}

.ai-guess {
  text-align: center;
  margin-bottom: 2rem;
  
  .guess-number {
    font-size: 4rem;
    font-weight: bold;
    color: var(--accent-color);
    text-shadow: var(--glow-accent);
    margin-bottom: 1rem;
    animation: float 3s ease-in-out infinite;
  }
  
  .guess-text {
    color: var(--text-secondary);
    font-size: 1.1rem;
  }
}

.ai-thinking {
  text-align: center;
  
  .thinking-dots {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-bottom: 1rem;
    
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
  
  p {
    color: var(--text-secondary);
  }
}

// 玩家區域
.player-section {
  h3 {
    color: var(--secondary-color);
    margin-bottom: 1.5rem;
    text-align: center;
  }
}

.response-buttons {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 2rem;
}

.response-btn {
  padding: 1rem;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
    transition: left 0.5s;
  }
  
  &:hover::before {
    left: 100%;
  }
  
  &.too-low {
    background: linear-gradient(45deg, #ff6b6b, #ff8e8e);
    color: white;
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 20px rgba(255, 107, 107, 0.5);
    }
  }
  
  &.correct {
    background: linear-gradient(45deg, var(--accent-color), #00cc6a);
    color: white;
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 20px rgba(0, 255, 136, 0.5);
    }
  }
  
  &.too-high {
    background: linear-gradient(45deg, #4ecdc4, #44a08d);
    color: white;
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 20px rgba(78, 205, 196, 0.5);
    }
  }
  
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
    
    &:hover {
      transform: none;
      box-shadow: none;
    }
  }
}

// 猜測歷史
.game-history {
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
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  margin-bottom: 0.5rem;
  border-radius: 4px;
  background: var(--bg-tertiary);
  
  &.too-low {
    border-left: 3px solid #ff6b6b;
  }
  
  &.too-high {
    border-left: 3px solid #4ecdc4;
  }
  
  &.correct {
    border-left: 3px solid var(--accent-color);
    background: rgba(0, 255, 136, 0.1);
  }
  
  .guess-num {
    font-weight: bold;
    color: var(--text-primary);
  }
  
  .guess-response {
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

.ai-analysis {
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
  
  .ai-guess .guess-number {
    font-size: 3rem;
  }
  
  .result-actions {
    flex-direction: column;
  }
}
</style> 