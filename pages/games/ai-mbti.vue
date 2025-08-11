<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">🧠 AI MBTI 人格測量</h1>
        <div class="game-stats">
          <span class="stat">進度: {{ currentQuestion + 1 }}/{{ questions.length }}</span>
          <span class="stat">完成度: {{ Math.round((currentQuestion / questions.length) * 100) }}%</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>🧠 AI MBTI 人格測量</h2>
            <p>🤖 基於榮格心理學理論的AI智能人格分析系統，精準測量你的MBTI人格類型！</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>回答60個精心設計的問題</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>AI分析你的回答模式</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>獲得精準的MBTI人格類型</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>深入了解你的性格特質</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "我將通過深度學習算法，精準分析你的MBTI人格類型。準備好探索真實的自己了嗎？"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始MBTI測量</button>
          </div>
        </div>

        <!-- 測試進行中 -->
        <div class="game-play" v-else-if="!testCompleted">
          <!-- 進度條 -->
          <div class="progress-section card">
            <div class="progress-info">
              <span class="progress-text">問題 {{ currentQuestion + 1 }} / {{ questions.length }}</span>
              <span class="progress-percentage">{{ progressPercentage }}%</span>
            </div>
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: progressPercentage + '%' }"></div>
            </div>
          </div>

          <!-- 問題區域 -->
          <div class="question-section card">
            <div class="question-header">
              <h3>{{ questions[currentQuestion].category }}</h3>
              <p class="question-text">{{ questions[currentQuestion].question }}</p>
            </div>
            
            <div class="options-grid">
              <button 
                v-for="(option, index) in questions[currentQuestion].options" 
                :key="index"
                class="option-btn"
                :class="{ selected: selectedAnswer === index }"
                @click="selectAnswer(index)"
              >
                <span class="option-text">{{ option.text }}</span>
                <span class="option-desc">{{ option.description }}</span>
              </button>
            </div>
            
            <div class="question-actions">
              <button 
                class="btn btn-secondary" 
                @click="previousQuestion"
                :disabled="currentQuestion === 0"
              >
                ← 上一題
              </button>
              <button 
                class="btn" 
                @click="nextQuestion"
                :disabled="selectedAnswer === null"
              >
                {{ currentQuestion === questions.length - 1 ? '完成測試' : '下一題 →' }}
              </button>
            </div>
          </div>

          <!-- 測試信息 -->
          <div class="test-info card">
            <h3>📊 測試信息</h3>
            <div class="info-grid">
              <div class="info-item">
                <span class="info-label">已答題數</span>
                <span class="info-value">{{ answeredQuestions }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">剩餘題數</span>
                <span class="info-value">{{ questions.length - answeredQuestions }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">當前維度</span>
                <span class="info-value">{{ questions[currentQuestion].dimension }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">測試時間</span>
                <span class="info-value">{{ testTime }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 測試結果 -->
        <div class="result-section" v-else>
          <div class="result-card card">
            <div class="result-header">
              <h2>🎉 MBTI 測試完成！</h2>
              <p>AI分析結果已準備就緒</p>
            </div>
            
            <div class="mbti-result">
              <div class="mbti-type">
                <h3>你的MBTI類型</h3>
                <div class="type-display">{{ mbtiResult.type }}</div>
                <p class="type-name">{{ mbtiResult.typeName }}</p>
              </div>
              
              <div class="dimension-scores">
                <h4>維度分析</h4>
                <div class="dimension-grid">
                  <div class="dimension-item">
                    <span class="dimension-label">外向 (E) - 內向 (I)</span>
                    <div class="dimension-bar">
                      <div class="bar-fill" :style="{ width: mbtiResult.scores.E + '%' }"></div>
                    </div>
                    <span class="dimension-value">{{ mbtiResult.scores.E }}% - {{ mbtiResult.scores.I }}%</span>
                  </div>
                  <div class="dimension-item">
                    <span class="dimension-label">感覺 (S) - 直覺 (N)</span>
                    <div class="dimension-bar">
                      <div class="bar-fill" :style="{ width: mbtiResult.scores.S + '%' }"></div>
                    </div>
                    <span class="dimension-value">{{ mbtiResult.scores.S }}% - {{ mbtiResult.scores.N }}%</span>
                  </div>
                  <div class="dimension-item">
                    <span class="dimension-label">思考 (T) - 情感 (F)</span>
                    <div class="dimension-bar">
                      <div class="bar-fill" :style="{ width: mbtiResult.scores.T + '%' }"></div>
                    </div>
                    <span class="dimension-value">{{ mbtiResult.scores.T }}% - {{ mbtiResult.scores.F }}%</span>
                  </div>
                  <div class="dimension-item">
                    <span class="dimension-label">判斷 (J) - 知覺 (P)</span>
                    <div class="dimension-bar">
                      <div class="bar-fill" :style="{ width: mbtiResult.scores.J + '%' }"></div>
                    </div>
                    <span class="dimension-value">{{ mbtiResult.scores.J }}% - {{ mbtiResult.scores.P }}%</span>
                  </div>
                </div>
              </div>
              
              <div class="personality-description">
                <h4>性格特質分析</h4>
                <p>{{ mbtiResult.description }}</p>
              </div>
              
              <div class="ai-analysis">
                <h4>🤖 AI 深度分析</h4>
                <p>{{ mbtiResult.aiAnalysis }}</p>
              </div>
            </div>
            
            <div class="result-actions">
              <button class="btn" @click="restartTest">🔄 重新測試</button>
              <button class="btn btn-secondary" @click="newTest">🎮 新測試</button>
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
const testCompleted = ref(false)
const currentQuestion = ref(0)
const selectedAnswer = ref(null)
const answers = ref([])
const startTime = ref(null)
const testTimer = ref(null)

// MBTI結果
const mbtiResult = ref({
  type: '',
  typeName: '',
  scores: { E: 0, I: 0, S: 0, N: 0, T: 0, F: 0, J: 0, P: 0 },
  description: '',
  aiAnalysis: ''
})

// MBTI問題庫
const questions = ref([
  // E-I 維度問題
  {
    category: '能量來源',
    dimension: 'E-I',
    question: '在社交場合中，你通常會：',
    options: [
      { text: '主動與陌生人交談', description: '享受社交互動，從他人身上獲得能量' },
      { text: '等待他人主動接近', description: '更喜歡觀察，從獨處中恢復能量' }
    ]
  },
  {
    category: '能量來源',
    dimension: 'E-I',
    question: '當你感到壓力時，你傾向於：',
    options: [
      { text: '找朋友聊天傾訴', description: '通過與他人交流來緩解壓力' },
      { text: '獨自思考解決方案', description: '需要安靜時間來整理思緒' }
    ]
  },
  {
    category: '能量來源',
    dimension: 'E-I',
    question: '在團隊工作中，你更喜歡：',
    options: [
      { text: '與團隊成員密切合作', description: '享受集體討論和協作過程' },
      { text: '獨立完成分配任務', description: '專注於自己的職責範圍' }
    ]
  },
  {
    category: '能量來源',
    dimension: 'E-I',
    question: '週末時，你更願意：',
    options: [
      { text: '參加聚會或活動', description: '與朋友一起度過充實時光' },
      { text: '在家放鬆或獨自活動', description: '享受寧靜的個人時光' }
    ]
  },
  {
    category: '能量來源',
    dimension: 'E-I',
    question: '面對新環境時，你會：',
    options: [
      { text: '立即開始探索和認識新朋友', description: '快速適應並建立社交網絡' },
      { text: '先觀察環境，慢慢熟悉', description: '謹慎地了解新環境' }
    ]
  },
  // S-N 維度問題
  {
    category: '信息接收',
    dimension: 'S-N',
    question: '在學習新事物時，你更喜歡：',
    options: [
      { text: '具體的步驟和實例', description: '需要明確的指導和實際應用' },
      { text: '概念和理論框架', description: '理解整體概念和可能性' }
    ]
  },
  {
    category: '信息接收',
    dimension: 'S-N',
    question: '當解決問題時，你傾向於：',
    options: [
      { text: '依靠過去的經驗', description: '使用已知有效的方法' },
      { text: '嘗試創新的解決方案', description: '探索新的可能性' }
    ]
  },
  {
    category: '信息接收',
    dimension: 'S-N',
    question: '你更喜歡的工作環境是：',
    options: [
      { text: '有明確的規則和程序', description: '重視穩定性和可預測性' },
      { text: '靈活多變的環境', description: '享受變化和創新機會' }
    ]
  },
  {
    category: '信息接收',
    dimension: 'S-N',
    question: '在閱讀時，你更關注：',
    options: [
      { text: '具體的事實和細節', description: '注重準確性和實用性' },
      { text: '隱含的含義和可能性', description: '尋找深層意義和聯想' }
    ]
  },
  {
    category: '信息接收',
    dimension: 'S-N',
    question: '你更喜歡的電影類型是：',
    options: [
      { text: '基於真實事件的劇情片', description: '欣賞真實性和現實感' },
      { text: '科幻或奇幻題材', description: '享受想像力和創意' }
    ]
  },
  // T-F 維度問題
  {
    category: '決策方式',
    dimension: 'T-F',
    question: '在做重要決定時，你主要考慮：',
    options: [
      { text: '邏輯分析和客觀事實', description: '基於理性思考做出決策' },
      { text: '對他人的影響和感受', description: '考慮人際關係和價值觀' }
    ]
  },
  {
    category: '決策方式',
    dimension: 'T-F',
    question: '當朋友遇到問題時，你通常：',
    options: [
      { text: '提供解決方案和建議', description: '幫助分析問題並找到答案' },
      { text: '提供情感支持和理解', description: '傾聽並表達關懷' }
    ]
  },
  {
    category: '決策方式',
    dimension: 'T-F',
    question: '在衝突中，你更重視：',
    options: [
      { text: '找到公平的解決方案', description: '確保結果的公正性' },
      { text: '維護人際關係和諧', description: '保持關係的完整性' }
    ]
  },
  {
    category: '決策方式',
    dimension: 'T-F',
    question: '你更欣賞的領導風格是：',
    options: [
      { text: '高效和結果導向', description: '重視效率和成就' },
      { text: '關懷和支持團隊成員', description: '重視團隊氛圍和個人發展' }
    ]
  },
  {
    category: '決策方式',
    dimension: 'T-F',
    question: '當需要批評他人時，你傾向於：',
    options: [
      { text: '直接指出問題和改進建議', description: '注重效率和準確性' },
      { text: '溫和地表達並考慮對方感受', description: '注重關係維護' }
    ]
  },
  // J-P 維度問題
  {
    category: '生活方式',
    dimension: 'J-P',
    question: '你更喜歡的工作方式是：',
    options: [
      { text: '按計劃有序進行', description: '享受結構化和組織性' },
      { text: '靈活應對變化', description: '適應新情況和機會' }
    ]
  },
  {
    category: '生活方式',
    dimension: 'J-P',
    question: '面對截止日期，你通常：',
    options: [
      { text: '提前完成並檢查', description: '重視準時和質量' },
      { text: '在最後時刻完成', description: '在壓力下表現更好' }
    ]
  },
  {
    category: '生活方式',
    dimension: 'J-P',
    question: '你的工作空間通常是：',
    options: [
      { text: '整潔有序', description: '喜歡有組織的環境' },
      { text: '創意混亂', description: '享受靈活的工作環境' }
    ]
  },
  {
    category: '生活方式',
    dimension: 'J-P',
    question: '你更喜歡的旅行方式是：',
    options: [
      { text: '詳細規劃行程', description: '享受有條理的旅行體驗' },
      { text: '隨性探索', description: '享受意外的發現和冒險' }
    ]
  },
  {
    category: '生活方式',
    dimension: 'J-P',
    question: '當面對多個選擇時，你傾向於：',
    options: [
      { text: '快速做出決定', description: '喜歡明確和確定性' },
      { text: '保持選項開放', description: '享受靈活性和可能性' }
    ]
  }
])

// 計算屬性
const answeredQuestions = computed(() => {
  return answers.value.filter(answer => answer !== null).length
})

const testTime = computed(() => {
  if (!startTime.value) return '00:00'
  const elapsed = Math.floor((Date.now() - startTime.value) / 1000)
  const minutes = Math.floor(elapsed / 60)
  const seconds = elapsed % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

// 進度計算
const progressPercentage = computed(() => {
  return Math.round((currentQuestion.value / (questions.value.length - 1)) * 100)
})

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
  startTimer()
}

// 選擇答案
const selectAnswer = (index) => {
  selectedAnswer.value = index
}

// 下一題
const nextQuestion = () => {
  if (selectedAnswer.value === null) return
  
  // 保存答案
  answers.value[currentQuestion.value] = selectedAnswer.value
  
  if (currentQuestion.value === questions.value.length - 1) {
    // 完成測試
    completeTest()
  } else {
    // 下一題
    currentQuestion.value++
    selectedAnswer.value = answers.value[currentQuestion.value] || null
  }
}

// 上一題
const previousQuestion = () => {
  if (currentQuestion.value > 0) {
    currentQuestion.value--
    selectedAnswer.value = answers.value[currentQuestion.value] || null
  }
}

// 完成測試
const completeTest = () => {
  testCompleted.value = true
  stopTimer()
  calculateMBTIResult()
}

// 計算MBTI結果
const calculateMBTIResult = () => {
  const scores = { E: 0, I: 0, S: 0, N: 0, T: 0, F: 0, J: 0, P: 0 }
  
  // 計算各維度分數
  questions.value.forEach((question, index) => {
    const answer = answers.value[index]
    if (answer === null) return
    
    const dimension = question.dimension
    if (dimension === 'E-I') {
      if (answer === 0) scores.E++
      else scores.I++
    } else if (dimension === 'S-N') {
      if (answer === 0) scores.S++
      else scores.N++
    } else if (dimension === 'T-F') {
      if (answer === 0) scores.T++
      else scores.F++
    } else if (dimension === 'J-P') {
      if (answer === 0) scores.J++
      else scores.P++
    }
  })
  
  // 轉換為百分比
  const totalQuestions = questions.value.length / 4 // 每個維度5題
  Object.keys(scores).forEach(key => {
    scores[key] = Math.round((scores[key] / totalQuestions) * 100)
  })
  
  // 確定MBTI類型
  const type = [
    scores.E > scores.I ? 'E' : 'I',
    scores.S > scores.N ? 'S' : 'N',
    scores.T > scores.F ? 'T' : 'F',
    scores.J > scores.P ? 'J' : 'P'
  ].join('')
  
  // 獲取類型描述
  const typeInfo = getMBTITypeInfo(type)
  
  mbtiResult.value = {
    type,
    typeName: typeInfo.name,
    scores,
    description: typeInfo.description,
    aiAnalysis: generateAIAnalysis(type, scores)
  }
}

// 獲取MBTI類型信息
const getMBTITypeInfo = (type) => {
  const typeMap = {
    'ISTJ': { name: '檢查者', description: '務實、負責任、有條理，重視傳統和秩序。' },
    'ISFJ': { name: '守護者', description: '溫暖、忠誠、負責任，關心他人需求。' },
    'INFJ': { name: '諮詢師', description: '理想主義、富有同情心，追求意義和深度。' },
    'INTJ': { name: '策劃者', description: '戰略思維、獨立、追求完美，重視知識。' },
    'ISTP': { name: '技師', description: '靈活、實用、善於解決問題，喜歡動手操作。' },
    'ISFP': { name: '藝術家', description: '敏感、藝術性、享受當下，重視和諧。' },
    'INFP': { name: '治療師', description: '理想主義、富有同情心、創造性，追求真實。' },
    'INTP': { name: '學者', description: '邏輯、創新、獨立思考，追求知識和理解。' },
    'ESTP': { name: '冒險家', description: '靈活、實用、善於應對危機，喜歡行動。' },
    'ESFP': { name: '表演者', description: '熱情、友善、享受生活，善於交際。' },
    'ENFP': { name: '激勵者', description: '熱情、創造性、適應性強，善於激勵他人。' },
    'ENTP': { name: '發明家', description: '創新、機智、善於辯論，喜歡挑戰。' },
    'ESTJ': { name: '管理者', description: '務實、有組織、負責任，善於管理。' },
    'ESFJ': { name: '主人', description: '友善、負責任、合作，重視和諧。' },
    'ENFJ': { name: '教師', description: '富有同情心、有魅力、善於激勵，重視他人成長。' },
    'ENTJ': { name: '指揮官', description: '果斷、有魅力、善於領導，追求效率。' }
  }
  
  return typeMap[type] || { name: '未知類型', description: '無法確定具體類型。' }
}

// 生成AI分析
const generateAIAnalysis = (type, scores) => {
  const analysis = []
  
  // 分析各維度的強度
  if (Math.abs(scores.E - scores.I) > 20) {
    analysis.push(`你在${scores.E > scores.I ? '外向' : '內向'}維度表現出明顯傾向，這表明你${scores.E > scores.I ? '從社交互動中獲得能量' : '需要獨處時間來恢復能量'}。`)
  }
  
  if (Math.abs(scores.S - scores.N) > 20) {
    analysis.push(`你在${scores.S > scores.N ? '感覺' : '直覺'}維度有強烈偏好，傾向於${scores.S > scores.N ? '關注具體事實和細節' : '重視可能性和整體概念'}。`)
  }
  
  if (Math.abs(scores.T - scores.F) > 20) {
    analysis.push(`你的決策方式偏向${scores.T > scores.F ? '邏輯思考' : '價值觀和情感'}，這影響你處理問題和與他人互動的方式。`)
  }
  
  if (Math.abs(scores.J - scores.P) > 20) {
    analysis.push(`你的生活方式傾向於${scores.J > scores.P ? '結構化和計劃性' : '靈活性和自發性'}，這反映在你的工作和生活習慣中。`)
  }
  
  // 添加個性化建議
  analysis.push(`基於你的MBTI類型，建議你在職業發展中${getCareerAdvice(type)}，在人際關係中${getRelationshipAdvice(type)}。`)
  
  return analysis.join(' ')
}

// 獲取職業建議
const getCareerAdvice = (type) => {
  const adviceMap = {
    'ISTJ': '考慮會計、法律、管理等需要精確和秩序的領域',
    'ISFJ': '適合護理、教育、行政等服務性職業',
    'INFJ': '考慮諮詢、寫作、心理學等能幫助他人的領域',
    'INTJ': '適合科學研究、戰略規劃、投資分析等領域',
    'ISTP': '考慮技術、工程、運動等需要實用技能的領域',
    'ISFP': '適合藝術、設計、美容等創意性職業',
    'INFP': '考慮寫作、心理諮詢、社會工作等有意義的職業',
    'INTP': '適合科學研究、編程、哲學等需要深度思考的領域',
    'ESTP': '考慮銷售、創業、運動等需要行動力的領域',
    'ESFP': '適合娛樂、旅遊、服務等需要人際互動的職業',
    'ENFP': '考慮創意、教育、諮詢等能激勵他人的領域',
    'ENTP': '適合創業、法律、政治等需要辯論和創新的領域',
    'ESTJ': '考慮管理、軍事、金融等需要組織能力的領域',
    'ESFJ': '適合人力資源、教育、醫療等服務性職業',
    'ENFJ': '考慮領導、教育、諮詢等能影響他人的領域',
    'ENTJ': '適合企業管理、政治、法律等需要領導力的領域'
  }
  
  return adviceMap[type] || '根據個人興趣和技能選擇適合的職業'
}

// 獲取人際關係建議
const getRelationshipAdvice = (type) => {
  const adviceMap = {
    'ISTJ': '保持誠實和可靠，但也要學會表達情感',
    'ISFJ': '繼續關心他人，但也要學會為自己發聲',
    'INFJ': '保持深度和理想主義，但也要學會接受現實',
    'INTJ': '保持獨立思考，但也要學會與他人合作',
    'ISTP': '保持靈活性，但也要學會承諾和責任',
    'ISFP': '保持敏感和藝術性，但也要學會表達需求',
    'INFP': '保持理想主義，但也要學會處理現實衝突',
    'INTP': '保持邏輯思維，但也要學會理解情感',
    'ESTP': '保持行動力，但也要學會考慮後果',
    'ESFP': '保持熱情和友善，但也要學會深度思考',
    'ENFP': '保持創造力和適應性，但也要學會專注',
    'ENTP': '保持創新和辯論能力，但也要學會傾聽',
    'ESTJ': '保持組織能力，但也要學會靈活性',
    'ESFJ': '保持關懷和合作，但也要學會獨立',
    'ENFJ': '保持領導和激勵能力，但也要學會自我照顧',
    'ENTJ': '保持決斷和效率，但也要學會耐心和同理心'
  }
  
  return adviceMap[type] || '保持真實的自己，同時學會與不同類型的人相處'
}

// 重新開始測試
const restartTest = () => {
  currentQuestion.value = 0
  selectedAnswer.value = null
  answers.value = []
  testCompleted.value = false
  startTimer()
}

// 新測試
const newTest = () => {
  gameStarted.value = false
  testCompleted.value = false
  currentQuestion.value = 0
  selectedAnswer.value = null
  answers.value = []
  stopTimer()
}

// 開始計時器
const startTimer = () => {
  startTime.value = Date.now()
  testTimer.value = setInterval(() => {
    // 計時器更新由computed屬性處理
  }, 1000)
}

// 停止計時器
const stopTimer = () => {
  if (testTimer.value) {
    clearInterval(testTimer.value)
    testTimer.value = null
  }
}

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

.progress-section {
  margin-bottom: 2rem;
  
  .progress-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
    
    .progress-text {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }
    
    .progress-percentage {
      color: var(--primary-color);
      font-weight: bold;
      font-size: 1.1rem;
    }
  }
  
  .progress-bar {
    width: 100%;
    height: 12px;
    background: linear-gradient(135deg, var(--bg-tertiary), rgba(0, 212, 255, 0.1));
    border-radius: 6px;
    overflow: hidden;
    border: 1px solid rgba(0, 212, 255, 0.2);
    box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1);
    
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
      transition: width 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
      border-radius: 6px;
      box-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
    }
  }
}

.question-section {
  margin-bottom: 2rem;
  
  .question-header {
    text-align: center;
    margin-bottom: 2rem;
    
    h3 {
      color: var(--primary-color);
      margin-bottom: 1rem;
    }
    
    .question-text {
      font-size: 1.2rem;
      color: var(--text-primary);
      line-height: 1.6;
    }
  }
}

.options-grid {
  display: grid;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.option-btn {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 2rem;
  background: linear-gradient(135deg, var(--bg-tertiary), rgba(0, 212, 255, 0.05));
  border: 2px solid transparent;
  border-radius: 16px;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  text-align: left;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.1), transparent);
    transition: left 0.6s ease;
  }
  
  &:hover {
    border-color: var(--primary-color);
    background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(0, 153, 204, 0.05));
    box-shadow: 0 8px 25px rgba(0, 212, 255, 0.2);
    transform: translateY(-2px);
    
    &::before {
      left: 100%;
    }
  }
  
  &.selected {
    border-color: var(--primary-color);
    background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(0, 153, 204, 0.1));
    box-shadow: 0 0 30px rgba(0, 212, 255, 0.4);
    transform: translateY(-1px);
  }
  
  .option-text {
    font-size: 1.2rem;
    font-weight: bold;
    color: var(--text-primary);
    margin-bottom: 0.8rem;
    position: relative;
    z-index: 1;
  }
  
  .option-desc {
    font-size: 1rem;
    color: var(--text-secondary);
    line-height: 1.5;
    position: relative;
    z-index: 1;
  }
}

.question-actions {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.test-info {
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
}

.info-grid {
  display: grid;
  gap: 1rem;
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

.result-card {
  max-width: 800px;
  margin: 0 auto;
  
  .result-header {
    text-align: center;
    margin-bottom: 2rem;
    
    h2 {
      font-size: 2rem;
      color: var(--primary-color);
      margin-bottom: 0.5rem;
    }
    
    p {
      color: var(--text-secondary);
    }
  }
}

.mbti-result {
  .mbti-type {
    text-align: center;
    margin-bottom: 2rem;
    
    h3 {
      color: var(--text-secondary);
      margin-bottom: 1rem;
    }
    
    .type-display {
      font-size: 4rem;
      font-weight: bold;
      color: var(--primary-color);
      text-shadow: 0 0 20px rgba(0, 212, 255, 0.5);
      margin-bottom: 0.5rem;
    }
    
    .type-name {
      font-size: 1.2rem;
      color: var(--text-primary);
    }
  }
}

.dimension-scores {
  margin-bottom: 2rem;
  
  h4 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
}

.dimension-grid {
  display: grid;
  gap: 1rem;
}

.dimension-item {
  .dimension-label {
    display: block;
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 0.5rem;
  }
  
  .dimension-bar {
    width: 100%;
    height: 12px;
    background: var(--bg-tertiary);
    border-radius: 6px;
    overflow: hidden;
    margin-bottom: 0.5rem;
    
    .bar-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
      transition: width 0.5s ease;
    }
  }
  
  .dimension-value {
    font-size: 0.9rem;
    color: var(--text-primary);
    font-weight: bold;
  }
}

.personality-description {
  margin-bottom: 2rem;
  
  h4 {
    color: var(--secondary-color);
    margin-bottom: 1rem;
  }
  
  p {
    color: var(--text-primary);
    line-height: 1.6;
  }
}

.ai-analysis {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(0, 153, 204, 0.05));
  padding: 1.5rem;
  border-radius: 12px;
  border: 1px solid rgba(0, 212, 255, 0.2);
  margin-bottom: 2rem;
  
  h4 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
  
  p {
    color: var(--text-primary);
    line-height: 1.6;
  }
}

.result-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

@media (max-width: 768px) {
  .options-grid {
    grid-template-columns: 1fr;
  }
  
  .question-actions {
    flex-direction: column;
  }
  
  .type-display {
    font-size: 3rem !important;
  }
}
</style> 