<template>
  <div class="game-page">
    <!-- 遊戲導航 -->
    <nav class="game-nav">
      <div class="container">
        <NuxtLink to="/" class="back-btn">
          <span>← 返回首頁</span>
        </NuxtLink>
        <h1 class="game-title">✍️ AI詩人</h1>
        <div class="game-stats">
          <span class="stat">詩歌: {{ poems.length }}</span>
          <span class="stat">收藏: {{ favorites.length }}</span>
        </div>
      </div>
    </nav>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <div class="container">
        <!-- 遊戲說明 -->
        <div class="game-intro" v-if="!gameStarted">
          <div class="intro-card card">
            <h2>✍️ AI詩人</h2>
            <p>🤖 AI會為你創作專屬的詩歌！選擇主題和風格，讓AI為你寫出美麗的詩句～</p>
            <div class="fun-instructions">
              <div class="instruction-item">
                <span class="step">1️⃣</span>
                <span>選擇詩歌主題</span>
              </div>
              <div class="instruction-item">
                <span class="step">2️⃣</span>
                <span>選擇詩歌風格</span>
              </div>
              <div class="instruction-item">
                <span class="step">3️⃣</span>
                <span>AI創作詩歌</span>
              </div>
              <div class="instruction-item">
                <span class="step">4️⃣</span>
                <span>收藏你的最愛</span>
              </div>
            </div>
            <div class="ai-message">
              <p>🤖 AI: "讓我用文字為你描繪美麗的詩篇，每一首都是獨一無二的藝術品！"</p>
            </div>
            <button class="btn" @click="startGame">🚀 開始創作</button>
          </div>
        </div>

        <!-- 遊戲進行中 -->
        <div class="game-play" v-else>
          <!-- 詩歌設定 -->
          <div class="poetry-setup" v-if="!poemGenerated">
            <div class="setup-card card">
              <h3>🎭 選擇詩歌主題</h3>
              <div class="theme-grid">
                <button 
                  v-for="theme in poetryThemes" 
                  :key="theme.id"
                  class="theme-btn"
                  :class="{ active: selectedTheme === theme.id }"
                  @click="selectTheme(theme.id)"
                >
                  <span class="theme-icon">{{ theme.icon }}</span>
                  <span class="theme-name">{{ theme.name }}</span>
                  <span class="theme-desc">{{ theme.description }}</span>
                </button>
              </div>
              
              <h3>🎨 選擇詩歌風格</h3>
              <div class="style-grid">
                <button 
                  v-for="style in poetryStyles" 
                  :key="style.id"
                  class="style-btn"
                  :class="{ active: selectedStyle === style.id }"
                  @click="selectStyle(style.id)"
                >
                  <span class="style-icon">{{ style.icon }}</span>
                  <span class="style-name">{{ style.name }}</span>
                  <span class="style-desc">{{ style.description }}</span>
                </button>
              </div>
              
              <button 
                class="btn create-poem-btn" 
                @click="generatePoem"
                :disabled="!selectedTheme || !selectedStyle"
              >
                ✍️ 創作詩歌
              </button>
            </div>
          </div>

          <!-- 詩歌展示 -->
          <div class="poetry-display" v-else>
            <!-- 詩歌內容 -->
            <div class="poem-card card">
              <div class="poem-header">
                <h3>✍️ AI詩歌</h3>
                <div class="poem-meta">
                  <span class="theme-tag">{{ getThemeName(selectedTheme) }}</span>
                  <span class="style-tag">{{ getStyleName(selectedStyle) }}</span>
                </div>
              </div>
              
              <div class="poem-content" v-if="isGenerating">
                <div class="generating-indicator">
                  <span>🤖 AI正在創作...</span>
                  <div class="typing-dots">
                    <span></span>
                    <span></span>
                    <span></span>
                  </div>
                </div>
              </div>
              
              <div class="poem-content" v-else>
                <div class="poem-title">{{ currentPoem.title }}</div>
                <div class="poem-text">
                  <p v-for="(line, index) in currentPoem.lines" :key="index" class="poem-line">
                    {{ line }}
                  </p>
                </div>
                <div class="poem-footer">
                  <p class="poem-author">— AI詩人</p>
                  <p class="poem-date">{{ formatDate(currentPoem.createdAt) }}</p>
                </div>
              </div>
              
              <div class="poem-actions">
                <button class="btn favorite-btn" @click="toggleFavorite" :class="{ favorited: isFavorited }">
                  {{ isFavorited ? '❤️' : '🤍' }} 收藏
                </button>
                <button class="btn share-btn" @click="sharePoem">
                  📤 分享
                </button>
                <button class="btn new-poem-btn" @click="createNewPoem">
                  ✍️ 新詩歌
                </button>
              </div>
            </div>

            <!-- 詩歌歷史 -->
            <div class="poetry-history card">
              <h3>📚 創作歷史</h3>
              <div class="history-list">
                <div 
                  v-for="(poem, index) in poems.slice(-5)" 
                  :key="index"
                  class="history-item"
                  @click="loadPoem(poem)"
                >
                  <div class="history-poem">
                    <h4>{{ poem.title }}</h4>
                    <p class="history-preview">{{ poem.lines[0] }}...</p>
                  </div>
                  <div class="history-meta">
                    <span class="history-theme">{{ getThemeName(poem.theme) }}</span>
                    <span class="history-style">{{ getStyleName(poem.style) }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- 收藏夾 -->
            <div class="favorites-section card" v-if="favorites.length > 0">
              <h3>❤️ 我的收藏</h3>
              <div class="favorites-list">
                <div 
                  v-for="(poem, index) in favorites" 
                  :key="index"
                  class="favorite-item"
                  @click="loadPoem(poem)"
                >
                  <div class="favorite-poem">
                    <h4>{{ poem.title }}</h4>
                    <p class="favorite-preview">{{ poem.lines[0] }}...</p>
                  </div>
                  <button class="remove-favorite-btn" @click.stop="removeFavorite(poem)">
                    ❌
                  </button>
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
import { ref, computed } from 'vue'

// 遊戲狀態
const gameStarted = ref(false)
const poemGenerated = ref(false)
const selectedTheme = ref(null)
const selectedStyle = ref(null)
const isGenerating = ref(false)
const poems = ref([])
const favorites = ref([])
const currentPoem = ref(null)

// 詩歌主題
const poetryThemes = ref([
  {
    id: 'nature',
    name: '自然之美',
    icon: '🌿',
    description: '描繪大自然的壯麗景色'
  },
  {
    id: 'love',
    name: '愛情詩篇',
    icon: '💕',
    description: '表達深情的浪漫詩歌'
  },
  {
    id: 'life',
    name: '人生感悟',
    icon: '🌟',
    description: '對人生的思考與感悟'
  },
  {
    id: 'dream',
    name: '夢想追求',
    icon: '✨',
    description: '追逐夢想的心路歷程'
  },
  {
    id: 'city',
    name: '都市風情',
    icon: '🏙️',
    description: '描繪現代都市的生活'
  },
  {
    id: 'nostalgia',
    name: '懷舊時光',
    icon: '📷',
    description: '回憶過往的美好時光'
  }
])

// 詩歌風格
const poetryStyles = ref([
  {
    id: 'modern',
    name: '現代詩',
    icon: '📝',
    description: '自由奔放的現代詩風'
  },
  {
    id: 'classical',
    name: '古典詩',
    icon: '📜',
    description: '優雅含蓄的古典詩風'
  },
  {
    id: 'romantic',
    name: '浪漫詩',
    icon: '🌹',
    description: '充滿激情的浪漫詩風'
  },
  {
    id: 'haiku',
    name: '俳句',
    icon: '🌸',
    description: '簡潔優美的日本俳句'
  },
  {
    id: 'free',
    name: '自由詩',
    icon: '🕊️',
    description: '不受拘束的自由詩體'
  },
  {
    id: 'sonnet',
    name: '十四行詩',
    icon: '📖',
    description: '結構嚴謹的十四行詩'
  }
])

// 開始遊戲
const startGame = () => {
  gameStarted.value = true
}

// 選擇主題
const selectTheme = (themeId) => {
  selectedTheme.value = themeId
}

// 選擇風格
const selectStyle = (styleId) => {
  selectedStyle.value = styleId
}

// 生成詩歌
const generatePoem = async () => {
  isGenerating.value = true
  poemGenerated.value = true
  
  // 模擬AI生成時間
  await new Promise(resolve => setTimeout(resolve, 2000 + Math.random() * 2000))
  
  const poem = createPoem()
  currentPoem.value = poem
  poems.value.push(poem)
  
  isGenerating.value = false
}

// 創建詩歌
const createPoem = () => {
  const theme = poetryThemes.value.find(t => t.id === selectedTheme.value)
  const style = poetryStyles.value.find(s => s.id === selectedStyle.value)
  
  const poemTemplates = {
    nature: {
      modern: {
        title: '春日遐想',
        lines: [
          '春風輕撫過山崗',
          '綠意盎然的生機',
          '在陽光下閃耀',
          '如同希望的種子',
          '在心底生根發芽'
        ]
      },
      classical: {
        title: '山居秋暝',
        lines: [
          '空山新雨後',
          '天氣晚來秋',
          '明月松間照',
          '清泉石上流',
          '竹喧歸浣女',
          '蓮動下漁舟'
        ]
      },
      romantic: {
        title: '自然之歌',
        lines: [
          '啊！美麗的大自然',
          '你是如此的壯麗',
          '山川河流都在歌唱',
          '為你的美麗而讚嘆',
          '讓我們一起沉醉',
          '在這無盡的美景中'
        ]
      }
    },
    love: {
      modern: {
        title: '愛的絮語',
        lines: [
          '你的眼神如星辰',
          '照亮我內心的黑暗',
          '每一次的相遇',
          '都是命運的恩賜',
          '讓我們攜手同行'
        ]
      },
      classical: {
        title: '相思',
        lines: [
          '紅豆生南國',
          '春來發幾枝',
          '願君多採擷',
          '此物最相思'
        ]
      },
      romantic: {
        title: '愛的誓言',
        lines: [
          '我愛你如愛生命',
          '你是我心中的太陽',
          '照亮我前行的道路',
          '讓我永遠追隨你的光芒',
          '直到地老天荒'
        ]
      }
    },
    life: {
      modern: {
        title: '人生感悟',
        lines: [
          '歲月如流水般逝去',
          '留下的是成長的痕跡',
          '每一次的跌倒與爬起',
          '都是生命給予的禮物',
          '讓我們珍惜當下'
        ]
      },
      classical: {
        title: '人生如夢',
        lines: [
          '人生如夢幻泡影',
          '如露亦如電',
          '應作如是觀',
          '珍惜當下時光'
        ]
      },
      romantic: {
        title: '生命的讚歌',
        lines: [
          '生命是如此的美好',
          '每一天都是新的開始',
          '讓我們擁抱生活',
          '在風雨中成長',
          '在陽光下綻放'
        ]
      }
    }
  }
  
  const templates = poemTemplates[selectedTheme.value] || poemTemplates.nature
  const styleTemplates = templates[selectedStyle.value] || templates.modern
  
  return {
    ...styleTemplates,
    theme: selectedTheme.value,
    style: selectedStyle.value,
    createdAt: new Date()
  }
}

// 切換收藏
const toggleFavorite = () => {
  if (isFavorited.value) {
    removeFavorite(currentPoem.value)
  } else {
    addFavorite(currentPoem.value)
  }
}

// 添加收藏
const addFavorite = (poem) => {
  if (!favorites.value.find(p => p.title === poem.title)) {
    favorites.value.push(poem)
  }
}

// 移除收藏
const removeFavorite = (poem) => {
  const index = favorites.value.findIndex(p => p.title === poem.title)
  if (index > -1) {
    favorites.value.splice(index, 1)
  }
}

// 創建新詩歌
const createNewPoem = () => {
  poemGenerated.value = false
  selectedTheme.value = null
  selectedStyle.value = null
  currentPoem.value = null
}

// 載入詩歌
const loadPoem = (poem) => {
  currentPoem.value = poem
  poemGenerated.value = true
}

// 分享詩歌
const sharePoem = () => {
  const text = `${currentPoem.value.title}\n\n${currentPoem.value.lines.join('\n')}\n\n— AI詩人`
  if (navigator.share) {
    navigator.share({
      title: currentPoem.value.title,
      text: text
    })
  } else {
    navigator.clipboard.writeText(text)
    alert('詩歌已複製到剪貼板！')
  }
}

// 計算屬性
const isFavorited = computed(() => {
  return favorites.value.some(p => p.title === currentPoem.value?.title)
})

// 輔助函數
const getThemeName = (themeId) => {
  const theme = poetryThemes.value.find(t => t.id === themeId)
  return theme ? theme.name : ''
}

const getStyleName = (styleId) => {
  const style = poetryStyles.value.find(s => s.id === styleId)
  return style ? style.name : ''
}

const formatDate = (date) => {
  return new Date(date).toLocaleDateString('zh-TW')
}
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

.setup-card {
  max-width: 800px;
  margin: 0 auto;
  
  h3 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
    color: var(--primary-color);
  }
}

.theme-grid, .style-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.theme-btn, .style-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1.5rem;
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  
  &:hover {
    border-color: var(--primary-color);
    transform: translateY(-2px);
  }
  
  &.active {
    border-color: var(--primary-color);
    background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
    color: var(--text-primary);
  }
}

.theme-icon, .style-icon {
  font-size: 2rem;
}

.theme-name, .style-name {
  font-weight: bold;
  font-size: 1.1rem;
}

.theme-desc, .style-desc {
  font-size: 0.9rem;
  text-align: center;
  color: var(--text-secondary);
}

.create-poem-btn {
  width: 100%;
  font-size: 1.2rem;
  padding: 1rem;
}

.poem-card {
  max-width: 600px;
  margin: 0 auto 2rem;
  
  .poem-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1.5rem;
    
    h3 {
      color: var(--primary-color);
    }
  }
  
  .poem-meta {
    display: flex;
    gap: 0.5rem;
    
    span {
      padding: 0.25rem 0.5rem;
      background: var(--bg-tertiary);
      border-radius: 4px;
      font-size: 0.8rem;
    }
  }
}

.generating-indicator {
  text-align: center;
  padding: 2rem;
  
  .typing-dots {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-top: 1rem;
    
    span {
      width: 8px;
      height: 8px;
      background: var(--primary-color);
      border-radius: 50%;
      animation: pulse 1s ease-in-out infinite;
      
      &:nth-child(2) {
        animation-delay: 0.2s;
      }
      
      &:nth-child(3) {
        animation-delay: 0.4s;
      }
    }
  }
}

.poem-content {
  text-align: center;
  padding: 2rem 0;
}

.poem-title {
  font-size: 1.5rem;
  font-weight: bold;
  margin-bottom: 1.5rem;
  color: var(--primary-color);
}

.poem-text {
  margin-bottom: 2rem;
}

.poem-line {
  font-size: 1.1rem;
  line-height: 1.8;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.poem-footer {
  border-top: 1px solid var(--border-color);
  padding-top: 1rem;
  
  .poem-author {
    font-style: italic;
    color: var(--text-secondary);
  }
  
  .poem-date {
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
}

.poem-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 1.5rem;
}

.favorite-btn {
  &.favorited {
    background: linear-gradient(45deg, #ff6b6b, #ee5a24);
  }
}

.poetry-history, .favorites-section {
  max-width: 600px;
  margin: 0 auto;
  
  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
}

.history-list, .favorites-list {
  display: grid;
  gap: 1rem;
}

.history-item, .favorite-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background: var(--bg-tertiary);
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  
  &:hover {
    background: var(--bg-secondary);
    transform: translateX(5px);
  }
}

.history-poem, .favorite-poem {
  flex: 1;
  
  h4 {
    color: var(--text-primary);
    margin-bottom: 0.5rem;
  }
  
  .history-preview, .favorite-preview {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
}

.history-meta {
  display: flex;
  gap: 0.5rem;
  
  span {
    padding: 0.25rem 0.5rem;
    background: var(--bg-secondary);
    border-radius: 4px;
    font-size: 0.8rem;
    color: var(--text-secondary);
  }
}

.remove-favorite-btn {
  background: none;
  border: none;
  color: #ff6b6b;
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0.5rem;
  border-radius: 4px;
  transition: all 0.3s ease;
  
  &:hover {
    background: rgba(255, 107, 107, 0.1);
  }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
</style> 