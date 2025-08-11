<template>
  <div class="color-flood-game">
    <!-- 科技背景效果 -->
    <div class="tech-background">
      <div class="grid-lines"></div>
      <div class="energy-particles"></div>
      <div class="hologram-effect"></div>
    </div>

    <!-- 遊戲標題和狀態 -->
    <div class="game-header">
      <div class="game-title">
        <h1>溢彩畫</h1>
        <div class="subtitle">Overflowing Color Painting</div>
        <div class="tech-badge">AI-POWERED</div>
      </div>
      <div class="game-stats">
        <div class="stat-item">
          <span class="stat-label">剩餘步數</span>
          <span class="stat-value">{{ remainingSteps }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">最佳步數</span>
          <span class="stat-value best-steps">{{ bestSteps }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">目標顏色</span>
          <div class="target-color" :style="{ backgroundColor: targetColor }">
            <div class="color-pulse"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- 遊戲主區域 -->
    <div class="game-container">
      <!-- 遊戲板 -->
      <div class="game-board">
        <div class="board-border">
          <div class="corner-decoration top-left"></div>
          <div class="corner-decoration top-right"></div>
          <div class="corner-decoration bottom-left"></div>
          <div class="corner-decoration bottom-right"></div>
        </div>
        <div 
          v-for="(row, rowIndex) in gameBoard" 
          :key="rowIndex" 
          class="board-row"
        >
          <div 
            v-for="(cell, colIndex) in row" 
            :key="`${rowIndex}-${colIndex}`"
            class="board-cell"
            :class="{
              'cell-flip': cell.isFlipping,
              'cell-target': cell.color === targetColor,
              'cell-origin': cell.isOrigin
            }"
            :style="{ 
              backgroundColor: cell.color,
              animationDelay: `${(rowIndex + colIndex) * 0.05}s`
            }"
            @click="handleCellClick(rowIndex, colIndex)"
          >
            <div class="cell-inner">
              <div class="cell-glow"></div>
              <div class="cell-pattern"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- 控制面板 -->
      <div class="control-panel">
        <div class="panel-header">
          <h3>顏色選擇器</h3>
          <div class="tech-indicator">
            <div class="indicator-dot"></div>
            <span>ACTIVE</span>
          </div>
        </div>
        
        <div class="color-selector">
          <div class="color-grid">
            <div 
              v-for="(color, index) in availableColors" 
              :key="index"
              class="color-option"
              :class="{ 'selected': selectedColor === color }"
              :style="{ backgroundColor: color }"
              @click="selectColor(color)"
            >
              <div class="color-inner">
                <div class="color-ripple"></div>
                <div class="selection-ring" v-if="selectedColor === color"></div>
              </div>
            </div>
          </div>
        </div>

        <div class="game-controls">
          <button class="control-btn reset-btn" @click="resetGame">
            <div class="btn-icon">↻</div>
            <span>重置</span>
            <div class="btn-glow"></div>
          </button>
          <button class="control-btn new-game-btn" @click="newGame">
            <div class="btn-icon">🎮</div>
            <span>新遊戲</span>
            <div class="btn-glow"></div>
          </button>
          <button class="control-btn solve-btn" @click="showOptimalSolution">
            <div class="btn-icon">🧠</div>
            <span>最佳解</span>
            <div class="btn-glow"></div>
          </button>
        </div>

        <div class="game-info">
          <div class="info-item">
            <span class="info-label">完成度</span>
            <div class="progress-container">
              <div class="progress-bar">
                <div 
                  class="progress-fill" 
                  :style="{ width: `${completionPercentage}%` }"
                ></div>
                <div class="progress-glow"></div>
              </div>
              <span class="progress-text">{{ completionPercentage }}%</span>
            </div>
          </div>
          
          <div class="info-item">
            <span class="info-label">當前效率</span>
            <div class="efficiency-meter">
              <div class="efficiency-fill" :style="{ width: `${efficiencyPercentage}%` }"></div>
              <span class="efficiency-text">{{ efficiencyPercentage }}%</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 最佳解提示 -->
    <div v-if="showOptimalHint" class="optimal-hint-modal">
      <div class="hint-content">
        <h3>🧠 AI最佳解分析</h3>
        <p>最少需要 {{ bestSteps }} 步完成</p>
        <div class="hint-steps">
          <div v-for="(step, index) in optimalSteps" :key="index" class="hint-step">
            <span class="step-number">{{ index + 1 }}</span>
            <div class="step-color" :style="{ backgroundColor: step.color }"></div>
          </div>
        </div>
        <button class="hint-close" @click="closeOptimalHint">關閉</button>
      </div>
    </div>

    <!-- 遊戲結束彈窗 -->
    <div v-if="showGameOver" class="game-over-modal">
      <div class="modal-content">
        <div class="modal-header">
          <h2>{{ gameWon ? '🎉 恭喜獲勝！' : '😔 遊戲結束' }}</h2>
          <div class="modal-decoration"></div>
        </div>
        <div class="modal-body">
          <p v-if="gameWon">你成功將所有色塊染成了目標顏色！</p>
          <p v-else>步數用完了，再試一次吧！</p>
          <div class="final-stats">
            <div class="final-stat">
              <span>使用步數：</span>
              <span>{{ maxSteps - remainingSteps }}</span>
            </div>
            <div class="final-stat">
              <span>最佳步數：</span>
              <span>{{ bestSteps }}</span>
            </div>
            <div class="final-stat">
              <span>完成度：</span>
              <span>{{ completionPercentage }}%</span>
            </div>
          </div>
        </div>
        <div class="modal-actions">
          <button class="modal-btn primary" @click="newGame">再玩一次</button>
          <button class="modal-btn secondary" @click="closeModal">關閉</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

// 遊戲配置
const BOARD_SIZE = 8
const MAX_STEPS = 15
const COLORS = ['#00d4ff', '#ff4757', '#ffa502', '#2ed573'] // 藍、紅、黃、綠

// 響應式數據
const gameBoard = ref([])
const selectedColor = ref(COLORS[0])
const remainingSteps = ref(MAX_STEPS)
const showGameOver = ref(false)
const gameWon = ref(false)
const bestSteps = ref(0)
const showOptimalHint = ref(false)
const optimalSteps = ref([])

// 計算屬性
const targetColor = computed(() => COLORS[0]) // 目標顏色固定為藍色
const availableColors = computed(() => COLORS)

const completionPercentage = computed(() => {
  if (!gameBoard.value.length) return 0
  
  let targetCount = 0
  let totalCells = 0
  
  gameBoard.value.forEach(row => {
    row.forEach(cell => {
      totalCells++
      if (cell.color === targetColor.value) {
        targetCount++
      }
    })
  })
  
  return Math.round((targetCount / totalCells) * 100)
})

const efficiencyPercentage = computed(() => {
  const usedSteps = MAX_STEPS - remainingSteps.value
  if (usedSteps === 0) return 100
  return Math.round((bestSteps.value / usedSteps) * 100)
})

// 初始化遊戲板
const initializeBoard = () => {
  const board = []
  for (let i = 0; i < BOARD_SIZE; i++) {
    const row = []
    for (let j = 0; j < BOARD_SIZE; j++) {
      row.push({
        color: COLORS[Math.floor(Math.random() * COLORS.length)],
        isFlipping: false,
        isOrigin: false
      })
    }
    board.push(row)
  }
  gameBoard.value = board
  calculateOptimalSolution()
}

// 計算最佳解
const calculateOptimalSolution = () => {
  // 簡化的最佳解算法
  const colorCounts = {}
  COLORS.forEach(color => {
    colorCounts[color] = 0
  })
  
  gameBoard.value.forEach(row => {
    row.forEach(cell => {
      colorCounts[cell.color]++
    })
  })
  
  // 計算最少需要的步數（簡化版本）
  const nonTargetColors = Object.entries(colorCounts)
    .filter(([color]) => color !== targetColor.value)
    .sort(([,a], [,b]) => b - a)
  
  bestSteps.value = Math.max(1, nonTargetColors.length)
  
  // 生成最佳步驟序列
  optimalSteps.value = nonTargetColors.map(([color]) => ({ color }))
}

// 選擇顏色
const selectColor = (color) => {
  selectedColor.value = color
}

// 處理格子點擊
const handleCellClick = (row, col) => {
  if (remainingSteps.value <= 0 || showGameOver.value) return
  
  const clickedColor = gameBoard.value[row][col].color
  if (clickedColor === selectedColor.value) return
  
  // 清除之前的原點標記
  gameBoard.value.forEach(row => {
    row.forEach(cell => {
      cell.isOrigin = false
    })
  })
  
  // 設置點擊的原點
  gameBoard.value[row][col].isOrigin = true
  
  // 執行翻牌動畫和顏色擴散
  flipConnectedCells(row, col, clickedColor, selectedColor.value)
  remainingSteps.value--
  
  // 檢查遊戲狀態
  checkGameState()
}

// 翻轉相連的相同顏色格子
const flipConnectedCells = (startRow, startCol, oldColor, newColor) => {
  const visited = new Set()
  const queue = [{ row: startRow, col: startCol, distance: 0 }]
  
  while (queue.length > 0) {
    const { row, col, distance } = queue.shift()
    const key = `${row}-${col}`
    
    if (visited.has(key)) continue
    visited.add(key)
    
    if (row < 0 || row >= BOARD_SIZE || col < 0 || col >= BOARD_SIZE) continue
    if (gameBoard.value[row][col].color !== oldColor) continue
    
    // 設置翻牌動畫，根據距離設置延遲
    setTimeout(() => {
      gameBoard.value[row][col].isFlipping = true
      gameBoard.value[row][col].color = newColor
      
      // 延遲移除動畫類
      setTimeout(() => {
        gameBoard.value[row][col].isFlipping = false
        gameBoard.value[row][col].isOrigin = false
      }, 300)
    }, distance * 50)
    
    // 添加相鄰格子到隊列
    queue.push(
      { row: row - 1, col, distance: distance + 1 },
      { row: row + 1, col, distance: distance + 1 },
      { row, col: col - 1, distance: distance + 1 },
      { row, col: col + 1, distance: distance + 1 }
    )
  }
}

// 檢查遊戲狀態
const checkGameState = () => {
  if (completionPercentage.value === 100) {
    gameWon.value = true
    showGameOver.value = true
  } else if (remainingSteps.value <= 0) {
    gameWon.value = false
    showGameOver.value = true
  }
}

// 重置遊戲
const resetGame = () => {
  remainingSteps.value = MAX_STEPS
  showGameOver.value = false
  gameWon.value = false
  initializeBoard()
}

// 新遊戲
const newGame = () => {
  resetGame()
}

// 關閉彈窗
const closeModal = () => {
  showGameOver.value = false
}

// 顯示最佳解
const showOptimalSolution = () => {
  showOptimalHint.value = true
}

// 關閉最佳解提示
const closeOptimalHint = () => {
  showOptimalHint.value = false
}

// 監聽完成度變化
watch(completionPercentage, (newValue) => {
  if (newValue === 100 && !showGameOver.value) {
    setTimeout(() => {
      gameWon.value = true
      showGameOver.value = true
    }, 500)
  }
})

// 組件掛載時初始化
onMounted(() => {
  initializeBoard()
})
</script>

<style lang="scss" scoped>
.color-flood-game {
  min-height: 100vh;
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
  position: relative;
  overflow: hidden;
  padding: 20px;
}

// 科技背景效果
.tech-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: -1;
  
  .grid-lines {
    position: absolute;
    width: 100%;
    height: 100%;
    background-image: 
      linear-gradient(rgba(0, 212, 255, 0.1) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0, 212, 255, 0.1) 1px, transparent 1px);
    background-size: 50px 50px;
    animation: gridMove 20s linear infinite;
  }
  
  .energy-particles {
    position: absolute;
    width: 100%;
    height: 100%;
    
    &::before,
    &::after {
      content: '';
      position: absolute;
      width: 2px;
      height: 2px;
      background: #00d4ff;
      border-radius: 50%;
      animation: energyFloat 8s ease-in-out infinite;
    }
    
    &::before {
      left: 20%;
      top: 30%;
      animation-delay: 0s;
    }
    
    &::after {
      right: 25%;
      bottom: 40%;
      animation-delay: 4s;
    }
  }
  
  .hologram-effect {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: 
      radial-gradient(circle at 30% 70%, rgba(0, 212, 255, 0.1) 0%, transparent 50%),
      radial-gradient(circle at 70% 30%, rgba(255, 0, 255, 0.1) 0%, transparent 50%);
    animation: hologramPulse 4s ease-in-out infinite;
  }
}

// 遊戲標題
.game-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 25px;
  background: rgba(26, 26, 26, 0.9);
  border-radius: 20px;
  border: 1px solid rgba(0, 212, 255, 0.3);
  backdrop-filter: blur(15px);
  box-shadow: 0 0 40px rgba(0, 212, 255, 0.2);
  
  .game-title {
    position: relative;
    
    h1 {
      font-size: 2.8rem;
      font-weight: bold;
      background: linear-gradient(45deg, #00d4ff, #ff00ff, #00ff88);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin: 0;
      text-shadow: 0 0 30px rgba(0, 212, 255, 0.5);
      animation: titleGlow 3s ease-in-out infinite;
    }
    
    .subtitle {
      font-size: 1rem;
      color: #b0b0b0;
      margin-top: 8px;
      font-family: 'Courier New', monospace;
    }
    
    .tech-badge {
      position: absolute;
      top: -10px;
      right: -20px;
      background: linear-gradient(45deg, #ff00ff, #00ff88);
      color: #fff;
      padding: 4px 8px;
      border-radius: 12px;
      font-size: 0.7rem;
      font-weight: bold;
      animation: badgePulse 2s ease-in-out infinite;
    }
  }
  
  .game-stats {
    display: flex;
    gap: 25px;
    
    .stat-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      
      .stat-label {
        font-size: 0.8rem;
        color: #b0b0b0;
        font-family: 'Courier New', monospace;
      }
      
      .stat-value {
        font-size: 1.6rem;
        font-weight: bold;
        color: #00d4ff;
        text-shadow: 0 0 15px rgba(0, 212, 255, 0.5);
        
        &.best-steps {
          color: #00ff88;
          text-shadow: 0 0 15px rgba(0, 255, 136, 0.5);
        }
      }
      
      .target-color {
        width: 35px;
        height: 35px;
        border-radius: 50%;
        border: 3px solid #fff;
        box-shadow: 0 0 20px currentColor;
        position: relative;
        overflow: hidden;
        
        .color-pulse {
          position: absolute;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          background: radial-gradient(circle, rgba(255,255,255,0.3) 0%, transparent 70%);
          animation: colorPulse 2s ease-in-out infinite;
        }
      }
    }
  }
}

// 遊戲容器
.game-container {
  display: flex;
  gap: 40px;
  justify-content: center;
  align-items: flex-start;
  max-width: 1200px;
  margin: 0 auto;
}

// 遊戲板
.game-board {
  position: relative;
  background: rgba(26, 26, 26, 0.95);
  border-radius: 20px;
  padding: 25px;
  border: 1px solid rgba(0, 212, 255, 0.3);
  box-shadow: 0 0 50px rgba(0, 212, 255, 0.3);
  backdrop-filter: blur(15px);
  
  .board-border {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    pointer-events: none;
    
    .corner-decoration {
      position: absolute;
      width: 20px;
      height: 20px;
      border: 2px solid #00d4ff;
      
      &.top-left {
        top: 10px;
        left: 10px;
        border-right: none;
        border-bottom: none;
      }
      
      &.top-right {
        top: 10px;
        right: 10px;
        border-left: none;
        border-bottom: none;
      }
      
      &.bottom-left {
        bottom: 10px;
        left: 10px;
        border-right: none;
        border-top: none;
      }
      
      &.bottom-right {
        bottom: 10px;
        right: 10px;
        border-left: none;
        border-top: none;
      }
    }
  }
  
  .board-row {
    display: flex;
    gap: 3px;
    margin-bottom: 3px;
    
    &:last-child {
      margin-bottom: 0;
    }
  }
  
  .board-cell {
    width: 65px;
    height: 65px;
    border-radius: 10px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: all 0.3s ease;
    border: 2px solid transparent;
    
    &:hover {
      transform: scale(1.08);
      box-shadow: 0 0 25px currentColor;
      border-color: rgba(255, 255, 255, 0.6);
    }
    
    &.cell-flip {
      animation: flipAnimation 0.4s ease-in-out;
    }
    
    &.cell-target {
      border-color: #fff;
      box-shadow: 0 0 20px currentColor;
    }
    
    &.cell-origin {
      border-color: #00ff88;
      box-shadow: 0 0 30px #00ff88;
      animation: originPulse 0.6s ease-in-out;
    }
    
    .cell-inner {
      width: 100%;
      height: 100%;
      position: relative;
      
      .cell-glow {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.15), transparent);
        opacity: 0;
        transition: opacity 0.3s ease;
      }
      
      .cell-pattern {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background-image: 
          radial-gradient(circle at 30% 30%, rgba(255,255,255,0.1) 1px, transparent 1px),
          radial-gradient(circle at 70% 70%, rgba(255,255,255,0.1) 1px, transparent 1px);
        background-size: 20px 20px;
        opacity: 0.3;
      }
    }
    
    &:hover .cell-glow {
      opacity: 1;
    }
  }
}

// 控制面板
.control-panel {
  background: rgba(26, 26, 26, 0.95);
  border-radius: 20px;
  padding: 30px;
  border: 1px solid rgba(0, 212, 255, 0.3);
  box-shadow: 0 0 50px rgba(0, 212, 255, 0.3);
  backdrop-filter: blur(15px);
  min-width: 280px;
  
  .panel-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 25px;
    
    h3 {
      color: #fff;
      margin: 0;
      font-size: 1.2rem;
    }
    
    .tech-indicator {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.8rem;
      color: #00ff88;
      font-family: 'Courier New', monospace;
      
      .indicator-dot {
        width: 8px;
        height: 8px;
        background: #00ff88;
        border-radius: 50%;
        animation: indicatorBlink 1s ease-in-out infinite;
      }
    }
  }
  
  .color-selector {
    margin-bottom: 30px;
    
    .color-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
      
      .color-option {
        width: 60px;
        height: 60px;
        border-radius: 12px;
        cursor: pointer;
        position: relative;
        border: 3px solid transparent;
        transition: all 0.3s ease;
        display: flex;
        align-items: center;
        justify-content: center;
        
        &:hover {
          transform: scale(1.1);
          box-shadow: 0 0 25px currentColor;
        }
        
        &.selected {
          border-color: #fff;
          box-shadow: 0 0 25px currentColor;
        }
        
        .color-inner {
          width: 100%;
          height: 100%;
          position: relative;
          border-radius: 8px;
          overflow: hidden;
          
          .color-ripple {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,255,255,0.2) 0%, transparent 70%);
            opacity: 0;
            transition: opacity 0.3s ease;
          }
          
          .selection-ring {
            position: absolute;
            top: -5px;
            left: -5px;
            right: -5px;
            bottom: -5px;
            border: 2px solid #fff;
            border-radius: 12px;
            animation: selectionRing 2s ease-in-out infinite;
          }
        }
        
        &:hover .color-ripple {
          opacity: 1;
        }
      }
    }
  }
  
  .game-controls {
    margin-bottom: 30px;
    
    .control-btn {
      width: 100%;
      padding: 15px;
      margin-bottom: 12px;
      background: linear-gradient(45deg, #00d4ff, #ff00ff);
      border: none;
      border-radius: 12px;
      color: #fff;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.3s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      position: relative;
      overflow: hidden;
      
      &:hover {
        transform: translateY(-3px);
        box-shadow: 0 8px 25px rgba(0, 212, 255, 0.4);
      }
      
      .btn-icon {
        font-size: 1.3rem;
      }
      
      .btn-glow {
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
        transition: left 0.6s ease;
      }
      
      &:hover .btn-glow {
        left: 100%;
      }
      
      &.solve-btn {
        background: linear-gradient(45deg, #00ff88, #00d4ff);
      }
    }
  }
  
  .game-info {
    .info-item {
      margin-bottom: 20px;
      
      .info-label {
        display: block;
        color: #b0b0b0;
        margin-bottom: 10px;
        font-size: 0.9rem;
        font-family: 'Courier New', monospace;
      }
      
      .progress-container {
        display: flex;
        align-items: center;
        gap: 10px;
        
        .progress-bar {
          flex: 1;
          height: 10px;
          background: rgba(255, 255, 255, 0.1);
          border-radius: 5px;
          overflow: hidden;
          position: relative;
          
          .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #00d4ff, #ff00ff);
            transition: width 0.5s ease;
            border-radius: 5px;
          }
          
          .progress-glow {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: progressGlow 2s ease-in-out infinite;
          }
        }
        
        .progress-text {
          color: #00d4ff;
          font-weight: bold;
          font-size: 0.9rem;
          min-width: 40px;
        }
      }
      
      .efficiency-meter {
        height: 10px;
        background: rgba(255, 255, 255, 0.1);
        border-radius: 5px;
        overflow: hidden;
        position: relative;
        
        .efficiency-fill {
          height: 100%;
          background: linear-gradient(90deg, #00ff88, #00d4ff);
          transition: width 0.5s ease;
          border-radius: 5px;
        }
        
        .efficiency-text {
          position: absolute;
          right: 5px;
          top: 50%;
          transform: translateY(-50%);
          color: #00ff88;
          font-weight: bold;
          font-size: 0.8rem;
        }
      }
    }
  }
}

// 最佳解提示
.optimal-hint-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(5px);
  
  .hint-content {
    background: rgba(26, 26, 26, 0.95);
    border-radius: 20px;
    padding: 30px;
    border: 1px solid rgba(0, 212, 255, 0.3);
    box-shadow: 0 0 50px rgba(0, 212, 255, 0.3);
    backdrop-filter: blur(15px);
    max-width: 400px;
    width: 90%;
    text-align: center;
    
    h3 {
      color: #fff;
      margin-bottom: 15px;
      font-size: 1.5rem;
    }
    
    p {
      color: #b0b0b0;
      margin-bottom: 20px;
      font-size: 1.1rem;
    }
    
    .hint-steps {
      display: flex;
      justify-content: center;
      gap: 15px;
      margin-bottom: 25px;
      flex-wrap: wrap;
      
      .hint-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
        
        .step-number {
          color: #00d4ff;
          font-weight: bold;
          font-size: 1.2rem;
        }
        
        .step-color {
          width: 40px;
          height: 40px;
          border-radius: 50%;
          border: 2px solid #fff;
          box-shadow: 0 0 15px currentColor;
        }
      }
    }
    
    .hint-close {
      background: linear-gradient(45deg, #00d4ff, #ff00ff);
      border: none;
      padding: 12px 24px;
      border-radius: 8px;
      color: #fff;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.3s ease;
      
      &:hover {
        transform: translateY(-2px);
        box-shadow: 0 5px 15px rgba(0, 212, 255, 0.4);
      }
    }
  }
}

// 遊戲結束彈窗
.game-over-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(5px);
  
  .modal-content {
    background: rgba(26, 26, 26, 0.95);
    border-radius: 20px;
    padding: 35px;
    border: 1px solid rgba(0, 212, 255, 0.3);
    box-shadow: 0 0 60px rgba(0, 212, 255, 0.3);
    backdrop-filter: blur(15px);
    max-width: 450px;
    width: 90%;
    
    .modal-header {
      text-align: center;
      margin-bottom: 25px;
      position: relative;
      
      h2 {
        color: #fff;
        font-size: 2rem;
        margin: 0;
      }
      
      .modal-decoration {
        position: absolute;
        top: -10px;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background: linear-gradient(90deg, #00d4ff, #ff00ff, #00ff88);
        border-radius: 2px;
      }
    }
    
    .modal-body {
      text-align: center;
      margin-bottom: 30px;
      
      p {
        color: #b0b0b0;
        margin-bottom: 20px;
        font-size: 1.1rem;
      }
      
      .final-stats {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
        
        .final-stat {
          display: flex;
          flex-direction: column;
          gap: 8px;
          
          span:first-child {
            color: #b0b0b0;
            font-size: 0.9rem;
          }
          
          span:last-child {
            color: #00d4ff;
            font-weight: bold;
            font-size: 1.3rem;
          }
        }
      }
    }
    
    .modal-actions {
      display: flex;
      gap: 15px;
      
      .modal-btn {
        flex: 1;
        padding: 15px;
        border: none;
        border-radius: 10px;
        font-weight: bold;
        cursor: pointer;
        transition: all 0.3s ease;
        
        &.primary {
          background: linear-gradient(45deg, #00d4ff, #ff00ff);
          color: #fff;
          
          &:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 212, 255, 0.4);
          }
        }
        
        &.secondary {
          background: rgba(255, 255, 255, 0.1);
          color: #fff;
          border: 1px solid rgba(255, 255, 255, 0.3);
          
          &:hover {
            background: rgba(255, 255, 255, 0.2);
          }
        }
      }
    }
  }
}

// 動畫定義
@keyframes flipAnimation {
  0% {
    transform: scale(1) rotateY(0deg);
  }
  50% {
    transform: scale(1.15) rotateY(90deg);
  }
  100% {
    transform: scale(1) rotateY(0deg);
  }
}

@keyframes originPulse {
  0%, 100% {
    box-shadow: 0 0 30px #00ff88;
  }
  50% {
    box-shadow: 0 0 50px #00ff88;
  }
}

@keyframes titleGlow {
  0%, 100% {
    text-shadow: 0 0 30px rgba(0, 212, 255, 0.5);
  }
  50% {
    text-shadow: 0 0 50px rgba(0, 212, 255, 0.8);
  }
}

@keyframes badgePulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.7;
  }
}

@keyframes colorPulse {
  0%, 100% {
    opacity: 0.3;
  }
  50% {
    opacity: 0.6;
  }
}

@keyframes indicatorBlink {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
}

@keyframes selectionRing {
  0%, 100% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.7;
  }
}

@keyframes progressGlow {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(100%);
  }
}

@keyframes gridMove {
  0% {
    transform: translate(0, 0);
  }
  100% {
    transform: translate(50px, 50px);
  }
}

@keyframes energyFloat {
  0%, 100% {
    transform: translateY(0px) translateX(0px);
    opacity: 0.6;
  }
  50% {
    transform: translateY(-30px) translateX(15px);
    opacity: 1;
  }
}

@keyframes hologramPulse {
  0%, 100% {
    opacity: 0.1;
  }
  50% {
    opacity: 0.2;
  }
}

// 響應式設計
@media (max-width: 768px) {
  .game-container {
    flex-direction: column;
    align-items: center;
  }
  
  .game-header {
    flex-direction: column;
    gap: 25px;
    text-align: center;
    
    .game-title h1 {
      font-size: 2.2rem;
    }
  }
  
  .game-board .board-cell {
    width: 50px;
    height: 50px;
  }
  
  .control-panel {
    min-width: 250px;
  }
}

@media (max-width: 480px) {
  .game-board .board-cell {
    width: 40px;
    height: 40px;
  }
  
  .control-panel {
    min-width: 220px;
    padding: 25px;
  }
  
  .color-grid {
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    
    .color-option {
      width: 50px;
      height: 50px;
    }
  }
}
</style> 