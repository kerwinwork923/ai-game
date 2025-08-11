<template>
  <div class="home-page">
    <!-- 背景動畫效果 -->
    <div class="background-effects">
      <div class="floating-particles" v-for="i in 20" :key="i"></div>
    </div>
    
    <!-- 導航欄 -->
    <nav class="navbar">
      <div class="container">
        <div class="nav-brand">
          <h1 class="logo">
            <span class="logo-text">AI</span>
            <span class="logo-games">遊戲合集</span>
          </h1>
        </div>
        <div class="nav-menu">
          <a href="#games" class="nav-link">🎮 遊戲</a>
          <a href="#fun-stats" class="nav-link">📊 數據</a>
        </div>
      </div>
    </nav>

    <!-- 英雄區域 -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1 class="hero-title">
            <span class="title-line">🤖 AI遊戲</span>
            <span class="title-line">瘋狂派對 🎉</span>
          </h1>
          <p class="hero-subtitle">
            準備好和AI一起瘋狂了嗎？這裡有10個超酷的AI遊戲等你來挑戰！
          </p>
          <div class="hero-buttons">
            <button class="btn btn-primary" @click="scrollToGames">
              開始遊戲
            </button>
            <button class="btn btn-secondary" @click="scrollToStats">
              看數據
            </button>
          </div>
        </div>
        <div class="hero-visual">
          <div class="ai-brain">
            <div class="neural-network"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- 遊戲列表 -->
    <section id="games" class="games-section">
      <div class="container">
        <h2 class="section-title">🎮 超酷AI遊戲</h2>
        <div class="games-grid">
          <GameCard 
            v-for="game in games" 
            :key="game.id" 
            :game="game"
            @click="playGame(game)"
          />
        </div>
      </div>
    </section>

    <!-- 趣味統計區域 -->
    <section class="fun-stats-section">
      <div class="container">
        <h2 class="section-title">🎮 遊戲數據</h2>
        <div class="fun-stats">
          <div class="stat-card">
            <div class="stat-icon">🤖</div>
            <div class="stat-number">14+</div>
            <div class="stat-label">瘋狂AI遊戲</div>
          </div>
          <div class="stat-card">
            <div class="stat-icon">🎯</div>
            <div class="stat-number">∞</div>
            <div class="stat-label">無限樂趣</div>
          </div>
          <div class="stat-card">
            <div class="stat-icon">⚡</div>
            <div class="stat-number">24/7</div>
            <div class="stat-label">AI不睡覺</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 頁腳 -->
    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-brand">
            <h3>AI遊戲合集</h3>
            <p>未來科技，無限可能</p>
          </div>
          <div class="footer-links">
            <a href="#games">遊戲</a>
            <a href="#about">關於</a>
            <a href="#contact">聯繫</a>
          </div>
        </div>
        <div class="footer-bottom">
          <p>&copy; 2024 AI遊戲合集. 保留所有權利.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 遊戲數據
const games = ref([
  {
    id: 1,
    title: 'AI猜數字',
    description: '🤖 AI會讀心術！讓它猜猜你心裡在想什麼數字～',
    icon: '🎯',
    difficulty: '簡單',
    players: '1人',
    category: '邏輯'
  },
  {
    id: 2,
    title: 'AI繪畫大師',
    description: '🎨 你來畫圖，AI來猜！看看AI能不能猜中你畫了什麼',
    icon: '🎨',
    difficulty: '中等',
    players: '1人',
    category: '創意'
  },
  {
    id: 3,
    title: 'AI圍棋高手',
    description: '🏁 挑戰AI圍棋大師！看看誰的腦子轉得更快',
    icon: '🏁',
    difficulty: '困難',
    players: '1人',
    category: '策略'
  },
  {
    id: 4,
    title: 'AI解謎大師',
    description: '🧩 AI出謎題考你！看看你的智商有多高',
    icon: '🧩',
    difficulty: '中等',
    players: '1人',
    category: '解謎'
  },
  {
    id: 5,
    title: 'AI記憶挑戰',
    description: '🧠 AI記性超好！挑戰你的記憶力極限',
    icon: '🧠',
    difficulty: '中等',
    players: '1人',
    category: '記憶'
  },
  {
    id: 6,
    title: 'AI詩人',
    description: '✍️ AI寫詩超厲害！讓它為你創作專屬詩歌',
    icon: '✍️',
    difficulty: '簡單',
    players: '1人',
    category: '文學'
  },
  {
    id: 7,
    title: 'AI五子棋',
    description: '⚫ 和AI下五子棋！看誰先連成五子',
    icon: '⚫',
    difficulty: '中等',
    players: '1人',
    category: '棋類'
  },
  {
    id: 8,
    title: 'AI畫圖你猜',
    description: '🎨 AI畫圖你來猜！觀察繪畫過程猜答案',
    icon: '🎨',
    difficulty: '中等',
    players: '1人',
    category: '觀察'
  },
  {
    id: 9,
    title: 'AI 2048',
    description: '🎯 經典2048遊戲！合併方塊達到2048',
    icon: '🎯',
    difficulty: '困難',
    players: '1人',
    category: '邏輯'
  },
  {
    id: 10,
    title: 'AI MBTI 人格測量',
    description: '🧠 基於榮格心理學理論的AI智能人格分析系統，精準測量你的MBTI人格類型！',
    icon: '🧠',
    difficulty: '簡單',
    players: '1人',
    category: '心理學'
  },
  {
    id: 11,
    title: 'AI圈圈叉叉',
    description: '⭕❌ 經典的圈圈叉叉遊戲！與AI進行智能對決，多個難度等級等你挑戰',
    icon: '⭕❌',
    difficulty: '中等',
    players: '1人',
    category: '棋類'
  },
  {
    id: 12,
    title: 'AI跑酷',
    description: '🤖 賽博朋克風格的AI跑酷遊戲！控制AI機器人避開障礙物，挑戰極限速度',
    icon: '🤖',
    difficulty: '困難',
    players: '1人',
    category: '動作'
  },
  {
    id: 13,
    title: 'AI下樓梯',
    description: '🤖 經典下樓梯遊戲的AI版本！控制AI機器人下樓梯，避開危險階梯，挑戰無限深淵',
    icon: '🤖',
    difficulty: '困難',
    players: '1人',
    category: '動作'
  },
  {
    id: 14,
    title: 'AI拼圖',
    description: '🧩 上傳你的照片，AI會將其分解成拼圖！支持4種難度等級，挑戰你的拼圖技巧',
    icon: '🧩',
    difficulty: '中等',
    players: '1人',
    category: '解謎'
  },
  {
    id: 15,
    title: 'AI俄羅斯方塊',
    description: '🔲 科技版俄羅斯方塊！霓虹燈效果、粒子系統、AI對手，體驗未來遊戲的震撼',
    icon: '🔲',
    difficulty: '困難',
    players: '1人',
    category: '動作'
  },
  {
    id: 16,
    title: 'AI益彩畫',
    description: '🎨 科技風益智遊戲！點擊同色區域進行翻牌，將所有色塊染成目標顏色',
    icon: '🎨',
    difficulty: '中等',
    players: '1人',
    category: '益智'
  }
])

// 方法
const scrollToGames = () => {
  document.getElementById('games')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToStats = () => {
  document.querySelector('.fun-stats-section')?.scrollIntoView({ behavior: 'smooth' })
}

const playGame = (game) => {
  // 導航到具體的遊戲頁面
  switch (game.id) {
    case 1:
      navigateTo('/games/ai-guess-number')
      break
    case 2:
      navigateTo('/games/ai-painting')
      break
    case 3:
      navigateTo('/games/ai-go')
      break
    case 4:
      navigateTo('/games/ai-puzzle')
      break
    case 5:
      navigateTo('/games/ai-memory')
      break
    case 6:
      navigateTo('/games/ai-poet')
      break
    case 7:
      navigateTo('/games/ai-gomoku')
      break
    case 8:
      navigateTo('/games/ai-draw-guess')
      break
    case 9:
      navigateTo('/games/ai-2048')
      break
    case 10:
      navigateTo('/games/ai-mbti')
      break
    case 11:
      navigateTo('/games/ai-tic-tac-toe')
      break
    case 12:
      navigateTo('/games/ai-dino-runner')
      break
    case 13:
      navigateTo('/games/ai-staircase')
      break
    case 14:
      navigateTo('/games/ai-puzzle')
      break
    case 15:
      navigateTo('/games/ai-tetris')
      break
    case 16:
      navigateTo('/games/ai-color-flood')
      break
    default:
      // 其他遊戲的路由導航
      console.log('開始遊戲:', game.title)
      alert(`🎮 ${game.title} 正在開發中，敬請期待！`)
  }
}
</script>

<style lang="scss" scoped>
.home-page {
  position: relative;
  min-height: 100vh;
}

// 背景動畫效果
.background-effects {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: -1;
}

.floating-particles {
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--primary-color);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
  
  @for $i from 1 through 20 {
    &:nth-child(#{$i}) {
      left: random(100) * 1%;
      top: random(100) * 1%;
      animation-delay: random(6000) * 1ms;
      animation-duration: (random(3000) + 3000) * 1ms;
    }
  }
}

// 導航欄
.navbar {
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

.nav-brand {
  .logo {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 1.5rem;
    font-weight: bold;
    
    .logo-text {
      color: var(--primary-color);
      text-shadow: var(--glow-primary);
    }
    
    .logo-games {
      color: var(--text-primary);
    }
  }
}

.nav-menu {
  display: flex;
  gap: 2rem;
  
  .nav-link {
    color: var(--text-secondary);
    text-decoration: none;
    transition: color 0.3s ease;
    
    &:hover {
      color: var(--primary-color);
    }
  }
}

// 英雄區域
.hero {
  padding: 120px 0 80px;
  min-height: 100vh;
  display: flex;
  align-items: center;
  
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
}

.hero-content {
  .hero-title {
    font-size: 3.5rem;
    font-weight: bold;
    margin-bottom: 1.5rem;
    line-height: 1.2;
    
    .title-line {
      display: block;
      background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      animation: glow 3s ease-in-out infinite;
    }
  }
  
  .hero-subtitle {
    font-size: 1.2rem;
    color: var(--text-secondary);
    margin-bottom: 2rem;
    line-height: 1.6;
  }
  
  .hero-buttons {
    display: flex;
    gap: 1rem;
    
    .btn-secondary {
      background: transparent;
      border: 2px solid var(--primary-color);
      
      &:hover {
        background: var(--primary-color);
      }
    }
  }
}

.hero-visual {
  display: flex;
  justify-content: center;
  align-items: center;
  
  .ai-brain {
    width: 300px;
    height: 300px;
    position: relative;
    animation: float 4s ease-in-out infinite;
    
    .neural-network {
      width: 100%;
      height: 100%;
      border: 2px solid var(--primary-color);
      border-radius: 50%;
      position: relative;
      
      &::before,
      &::after {
        content: '';
        position: absolute;
        border: 1px solid var(--secondary-color);
        border-radius: 50%;
        animation: pulse 2s ease-in-out infinite;
      }
      
      &::before {
        top: 20%;
        left: 20%;
        width: 60%;
        height: 60%;
      }
      
      &::after {
        top: 40%;
        left: 40%;
        width: 20%;
        height: 20%;
        background: var(--accent-color);
        animation: glow 2s ease-in-out infinite;
      }
    }
  }
}

// 遊戲區域
.games-section {
  padding: 80px 0;
  background: var(--bg-secondary);
  
  .section-title {
    text-align: center;
    font-size: 2.5rem;
    margin-bottom: 3rem;
    background: linear-gradient(45deg, var(--primary-color), var(--accent-color));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

// 趣味統計區域
.fun-stats-section {
  padding: 80px 0;
  background: var(--bg-secondary);
  
  .section-title {
    text-align: center;
    font-size: 2.5rem;
    margin-bottom: 3rem;
    background: linear-gradient(45deg, var(--accent-color), var(--secondary-color));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.fun-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  max-width: 800px;
  margin: 0 auto;
}

.stat-card {
  background: var(--bg-tertiary);
  border: 2px solid var(--border-color);
  border-radius: 16px;
  padding: 2rem;
  text-align: center;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--primary-color), var(--secondary-color), var(--accent-color));
  }
  
  &:hover {
    transform: translateY(-10px) scale(1.05);
    box-shadow: var(--glow-primary);
    border-color: var(--primary-color);
  }
  
  .stat-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
    animation: float 3s ease-in-out infinite;
  }
  
  .stat-number {
    font-size: 3rem;
    font-weight: bold;
    color: var(--primary-color);
    margin-bottom: 0.5rem;
    text-shadow: var(--glow-primary);
  }
  
  .stat-label {
    color: var(--text-secondary);
    font-size: 1.1rem;
    font-weight: 500;
  }
}

// 頁腳
.footer {
  background: var(--bg-primary);
  border-top: 1px solid var(--border-color);
  padding: 3rem 0 1rem;
  
  .footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
  }
  
  .footer-brand {
    h3 {
      color: var(--primary-color);
      margin-bottom: 0.5rem;
    }
    
    p {
      color: var(--text-secondary);
    }
  }
  
  .footer-links {
    display: flex;
    gap: 2rem;
    
    a {
      color: var(--text-secondary);
      text-decoration: none;
      transition: color 0.3s ease;
      
      &:hover {
        color: var(--primary-color);
      }
    }
  }
  
  .footer-bottom {
    text-align: center;
    padding-top: 2rem;
    border-top: 1px solid var(--border-color);
    color: var(--text-secondary);
  }
}

// 響應式設計
@media (max-width: 768px) {
  .hero {
    .container {
      grid-template-columns: 1fr;
      text-align: center;
    }
    
    .hero-title {
      font-size: 2.5rem;
    }
  }
  
  .about-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .stats {
    grid-template-columns: 1fr;
  }
  
  .footer-content {
    flex-direction: column;
    gap: 2rem;
    text-align: center;
  }
  
  .nav-menu {
    display: none;
  }
}
</style> 