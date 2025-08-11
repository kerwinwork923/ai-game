<template>
    <div class="game-page">
      <!--───────────────── 導航 ─────────────────-->
      <nav class="game-nav">
        <div class="container">
          <NuxtLink to="/" class="back-btn">← 返回首頁</NuxtLink>
          <h1 class="game-title">🐍 AI貪食蛇</h1>
          <div class="game-stats">
            <span class="stat">分數: {{ score }}</span>
            <span class="stat">狀態: {{ gameStatus }}</span>
          </div>
        </div>
      </nav>
  
      <!--──────────────── 主內容 ────────────────-->
      <div class="game-container">
        <div class="container">
          <!--──────── Intro 畫面 ────────-->
          <div v-if="!gameStarted" class="game-intro">
            <div class="intro-card card">
              <h2>🐍 AI貪食蛇</h2>
              <p>🤖 與 AI 蛇同場競速搶食物！撞牆或撞蛇即輸～</p>
  
              <!-- 難度選擇 -->
              <div class="difficulty-selection">
                <h3>🎯 選擇難度</h3>
                <div class="difficulty-options">
                  <button
                    v-for="opt in levels"
                    :key="opt.name"
                    class="difficulty-btn"
                    :class="{ active: opt.name === currentLevel.name }"
                    @click="selectLevel(opt)"
                  >
                    <span class="difficulty-name">{{ opt.label }}</span>
                    <span class="difficulty-desc">{{ opt.aiInterval }}ms AI速度</span>
                  </button>
                </div>
              </div>
  
              <!-- 四步驟 -->
              <div class="fun-instructions">
                <div class="instruction-item"><span class="step">1️⃣</span><span>選擇難度</span></div>
                <div class="instruction-item"><span class="step">2️⃣</span><span>WSAD / 方向鍵控制</span></div>
                <div class="instruction-item"><span class="step">3️⃣</span><span>吃🍎得10分並變長</span></div>
                <div class="instruction-item"><span class="step">4️⃣</span><span>避免撞牆或撞蛇</span></div>
              </div>
  
              <div class="ai-message">
                <p>🤖 AI：「我選擇了 {{ currentLevel.label }} 難度，準備好了嗎？」</p>
              </div>
              <button class="btn" @click="startGame">🚀 開始遊戲</button>
            </div>
          </div>
  
          <!--──────── 遊戲進行中 ────────-->
          <div v-else class="game-play">
            <!-- 狀態卡 -->
            <div class="game-status card">
              <div class="status-info">
                <div class="player-info">
                  <span class="player-name">😎 玩家蛇</span>
                  <span class="player-score">{{ score }}</span>
                </div>
                <div class="vs-indicator">VS</div>
                <div class="ai-info">
                  <span class="ai-name">🤖 AI蛇</span>
                  <span class="ai-score">{{ aiLength }}</span>
                </div>
              </div>
              <div class="game-controls">
                <button class="btn restart-btn" @click="restartGame">🔄 重新開始</button>
                <button class="btn" @click="newGame">🎮 新遊戲</button>
              </div>
            </div>
  
            <!-- 畫布 + 資訊 -->
            <div class="board-area">
              <!-- 畫布區 -->
              <div class="board-container card">
                <h3>🐍 貪食蛇競速</h3>
                <div class="board-wrapper">
                  <canvas
                    ref="canvas"
                    class="board-canvas"
                    :width="boardSize * cellSize"
                    :height="boardSize * cellSize"
                  />
                  <!-- 遮罩 -->
                  <div v-if="gameOver" class="game-overlay">
                    <div class="game-result">
                      <h2>{{ win ? '🎉 你贏了！' : '💀 遊戲結束' }}</h2>
                      <p>最終得分: {{ score }}</p>
                      <div class="result-actions">
                        <button class="btn" @click="restartGame">🔄 再來一局</button>
                        <button class="btn btn-secondary" @click="newGame">🎮 新遊戲</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
  
              <!-- 右側資訊欄 -->
              <div class="game-info card">
                <h3>📊 遊戲信息</h3>
                <div class="info-grid">
                  <div class="info-item"><span class="info-label">分數</span><span class="info-value">{{ score }}</span></div>
                  <div class="info-item"><span class="info-label">玩家長度</span><span class="info-value">{{ snakeLength }}</span></div>
                  <div class="info-item"><span class="info-label">AI 長度</span><span class="info-value">{{ aiLength }}</span></div>
                  <div class="info-item"><span class="info-label">AI 難度</span><span class="info-value">{{ currentLevel.label }}</span></div>
                </div>
              </div>
            </div>
          </div>
          <!--──────── END 遊戲畫面 ────────-->
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, computed, nextTick, onMounted, onUnmounted } from 'vue'
  
  /* ───────── 基本設定 ───────── */
  const boardSize = 20
  const cellSize  = 28
  
  /* ───────── 全局狀態 ───────── */
  const gameStarted = ref(false)
  const gameOver    = ref(false)
  const win         = ref(false)
  
  const canvas = ref(null)
  const ctx    = ref(null)
  
  /* ───────── 遊戲資料 ───────── */
  const snake      = ref([])
  const aiSnake    = ref([])
  const food       = ref({ x: 0, y: 0 })
  const score      = ref(0)
  
  let direction     = { x: 1, y: 0 }
  let nextDirection = { x: 1, y: 0 }
  let aiDirection   = { x: -1, y: 0 }
  
  const levels = [
    { name: 'easy',   label: '初級', aiInterval: 200 },
    { name: 'normal', label: '中級', aiInterval: 150 },
    { name: 'hard',   label: '高手', aiInterval: 110 },
    { name: 'master', label: '大師', aiInterval: 80 }
  ]
  let currentLevel = levels[1] // 預設中級
  
  let lastPlayerMove = 0
  let lastAiMove     = 0
  const baseSpeed    = 120
  
  /* ───────── 計算屬性 ───────── */
  const snakeLength = computed(() => snake.value.length)
  const aiLength    = computed(()   => aiSnake.value.length)
  const gameStatus  = computed(() =>
    gameOver.value ? (win.value ? '你贏了' : '已失敗') : '進行中'
  )
  
  /* ───────── 初始化遊戲 ───────── */
  function initGame () {
    snake.value   = [{ x: 5, y: 10 }, { x: 4, y: 10 }, { x: 3, y: 10 }]
    direction     = { x: 1,  y: 0 }
    nextDirection = { x: 1,  y: 0 }
  
    aiSnake.value = [{ x: 14, y: 10 }, { x: 15, y: 10 }, { x: 16, y: 10 }]
    aiDirection   = { x: -1, y: 0 }
  
    placeFood()
    score.value   = 0
    gameOver.value= false
    win.value     = false
  
    requestAnimationFrame(loop)
  }
  
  /* ───────── Start / Restart / New ───────── */
  function startGame () {
    gameStarted.value = true
    nextTick(() => {
      // 此時畫布已渲染到 DOM，ref 保證可用
      ctx.value = canvas.value.getContext('2d')
      initGame()
    })
  }
  function restartGame () { initGame() }
  function newGame () {
    gameStarted.value = false
    gameOver.value    = false
    win.value         = false
  }
  
  /* ───────── 食物 ───────── */
  function placeFood () {
    let pos
    const occupied = new Set([
      ...snake.value.map(s => `${s.x},${s.y}`),
      ...aiSnake.value.map(s => `${s.x},${s.y}`)
    ])
    do {
      pos = { x: Math.floor(Math.random() * boardSize),
              y: Math.floor(Math.random() * boardSize) }
    } while (occupied.has(`${pos.x},${pos.y}`))
    food.value = pos
  }
  
  /* ───────── 遊戲迴圈 ───────── */
  function loop (time) {
    if (!gameStarted.value) return
  
    if (time - lastPlayerMove > baseSpeed) {
      lastPlayerMove = time
      updatePlayer()
    }
    if (time - lastAiMove > currentLevel.aiInterval) {
      lastAiMove = time
      updateAI()
    }
    draw()
    requestAnimationFrame(loop)
  }
  
  /* ───────── 玩家邏輯 ───────── */
  function updatePlayer () {
    direction = { ...nextDirection }
    const head = { x: snake.value[0].x + direction.x,
                   y: snake.value[0].y + direction.y }
  
    if (hitWall(head) || hitSnake(head, snake.value) || hitSnake(head, aiSnake.value)) {
      endGame(false); return
    }
    snake.value.unshift(head)
  
    if (head.x === food.value.x && head.y === food.value.y) {
      score.value += 10
      placeFood()
    } else {
      snake.value.pop()
    }
  }
  
  /* ───────── AI 邏輯（簡易曼哈頓） ───────── */
  function updateAI () {
    const prefs = [
      { x: Math.sign(food.value.x - aiSnake.value[0].x), y: 0 },
      { x: 0, y: Math.sign(food.value.y - aiSnake.value[0].y) }
    ]
    const dirs = [ prefs[0], prefs[1],
                   { x:  prefs[0].y,       y:  prefs[0].x },
                   { x: -prefs[0].x,       y: -prefs[1].y } ]
  
    for (const d of dirs) {
      const nxt = { x: aiSnake.value[0].x + d.x, y: aiSnake.value[0].y + d.y }
      if (!hitWall(nxt) && !hitSnake(nxt, aiSnake.value) && !hitSnake(nxt, snake.value)) {
        aiDirection = d; break
      }
    }
  
    const head = { x: aiSnake.value[0].x + aiDirection.x,
                   y: aiSnake.value[0].y + aiDirection.y }
  
    if (hitWall(head) || hitSnake(head, aiSnake.value) || hitSnake(head, snake.value)) {
      endGame(true); return
    }
  
    aiSnake.value.unshift(head)
    if (head.x === food.value.x && head.y === food.value.y) {
      placeFood()
    } else {
      aiSnake.value.pop()
    }
  }
  
  /* ───────── 碰撞檢查 ───────── */
  const hitWall  = p => p.x < 0 || p.x >= boardSize || p.y < 0 || p.y >= boardSize
  const hitSnake = (p, body) => body.some(seg => seg.x === p.x && seg.y === p.y)
  
  /* ───────── 畫面繪製 ───────── */
  function drawGrid () {
    ctx.value.clearRect(0, 0, canvas.value.width, canvas.value.height)
    ctx.value.strokeStyle = 'rgba(255,255,255,0.04)'
    for (let x = 0; x < boardSize; x++) {
      for (let y = 0; y < boardSize; y++) {
        ctx.value.strokeRect(x * cellSize, y * cellSize, cellSize, cellSize)
      }
    }
  }
  function drawSnakeBody (body, color) {
    ctx.value.fillStyle   = color
    ctx.value.shadowColor = color
    ctx.value.shadowBlur  = 8
    body.slice(1).forEach(seg => {
      ctx.value.fillRect(seg.x * cellSize, seg.y * cellSize, cellSize, cellSize)
    })
    ctx.value.shadowBlur = 0
  }
  function drawSnakeHead (head, emoji) {
    ctx.value.font         = `${cellSize - 2}px serif`
    ctx.value.textAlign    = 'center'
    ctx.value.textBaseline = 'middle'
    ctx.value.fillText(emoji, head.x * cellSize + cellSize / 2,
                               head.y * cellSize + cellSize / 2)
  }
  function drawFood () {
    ctx.value.font         = `${cellSize - 4}px serif`
    ctx.value.textAlign    = 'center'
    ctx.value.textBaseline = 'middle'
    ctx.value.fillText('🍎', food.value.x * cellSize + cellSize / 2,
                              food.value.y * cellSize + cellSize / 2)
  }
  function draw () {
    drawGrid()
    drawSnakeBody(snake.value,   '#00ffea')
    drawSnakeHead(snake.value[0], '😎')
    drawSnakeBody(aiSnake.value, '#ff007a')
    drawSnakeHead(aiSnake.value[0], '🤖')
    drawFood()
  }
  
  /* ───────── 鍵盤 ───────── */
  function onKeyDown (e) {
    switch (e.key) {
      case 'ArrowUp': case 'w': case 'W': if (direction.y === 0) nextDirection = { x: 0,  y: -1 } ; break
      case 'ArrowDown': case 's': case 'S': if (direction.y === 0) nextDirection = { x: 0,  y:  1 } ; break
      case 'ArrowLeft': case 'a': case 'A': if (direction.x === 0) nextDirection = { x: -1, y:  0 } ; break
      case 'ArrowRight':case 'd': case 'D': if (direction.x === 0) nextDirection = { x: 1,  y:  0 } ; break
    }
  }
  
  /* ───────── 結束遊戲 ───────── */
  function endGame (playerWin) {
    gameOver.value = true
    win.value      = playerWin
    gameStarted.value = false
  }
  
  /* ───────── 選擇難度 ───────── */
  function selectLevel (lvl) { currentLevel = lvl }
  
  /* ───────── Life-cycle ───────── */
  onMounted(() => {
    window.addEventListener('keydown', onKeyDown)
  })
  onUnmounted(() => {
    window.removeEventListener('keydown', onKeyDown)
  })
  </script>

<style lang="scss" scoped>
/*****************
 * 全局背景與版面 *
 *****************/
.game-page {
  min-height: 100vh;
  background: linear-gradient(
    135deg,
    var(--bg-primary) 0%,
    var(--bg-secondary) 100%
  );
  padding-top: 80px;
}

/*****************
 *  導航列樣式   *
 *****************/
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
  transition: color 0.3s;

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

/*****************
 *    Intro 區   *
 *****************/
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
  transition: all 0.3s;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
  min-width: 140px;
  position: relative;
  overflow: hidden;

  &::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(0, 212, 255, 0.2),
      transparent
    );
    transition: left 0.5s;
  }

  &:hover {
    background: linear-gradient(
      135deg,
      var(--primary-color),
      var(--secondary-color)
    );
    color: var(--text-primary);
    border-color: var(--primary-color);
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 212, 255, 0.3);

    &::before {
      left: 100%;
    }
  }

  &.active {
    background: linear-gradient(
      135deg,
      var(--primary-color),
      var(--secondary-color)
    );
    color: var(--text-primary);
    font-weight: bold;
    border-color: var(--primary-color);
    box-shadow: 0 8px 25px rgba(0, 212, 255, 0.4);

    &::before {
      left: 100%;
    }
  }
}

.difficulty-name {
  font-size: 1.1rem;
  font-weight: bold;
}
.difficulty-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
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
  background: linear-gradient(
    45deg,
    var(--primary-color),
    var(--secondary-color)
  );
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 2rem;

  p {
    color: var(--text-primary);
    font-weight: bold;
  }
}

/*****************
 *  遊戲狀態卡片  *
 *****************/
.game-status {
  margin-bottom: 2rem;

  .status-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }

  .player-info,
  .ai-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .player-name,
  .ai-name {
    font-weight: bold;
    font-size: 1.1rem;
  }
  .player-score,
  .ai-score {
    font-size: 2rem;
    font-weight: bold;
    color: var(--primary-color);
  }
  .vs-indicator {
    font-size: 1.5rem;
    font-weight: bold;
    color: var(--secondary-color);
  }

  .game-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

/*****************
 *  棋盤與資訊區   *
 *****************/
.board-area {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2rem;
  align-items: start;
}

.board-container h3 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  text-align: center;
}

.board-wrapper {
  position: relative;
  display: inline-block;
}

.board-canvas {
  border: 3px solid #333;
  border-radius: 12px;
  background: radial-gradient(circle at center, #0d0d15 0%, #050508 100%);
  cursor: pointer;
  transition: border-color 0.3s;

  &:hover {
    border-color: #00d4ff;
  }
}

.game-overlay {
  position: absolute;
  inset: 0;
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
    margin-bottom: 1.5rem;
  }

  .result-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }
}

/*****************
 *  側欄資訊卡片  *
 *****************/
.game-info {
  min-width: 300px;

  h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
  }
}

.info-grid {
  display: grid;
  gap: 1rem;
  margin-bottom: 1rem;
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

/*****************
 *   響應式調整   *
 *****************/
@media (max-width: 768px) {
  .board-area {
    grid-template-columns: 1fr;
  }
  .board-canvas {
    width: 100%;
    max-width: 400px;
    height: auto;
  }
}

/* 覆寫特定配色 */
.board-canvas {
  border: 3px solid #333;
  border-radius: 12px;
  background: radial-gradient(circle at center, #0d0d15 0%, #050508 100%);
  transition: border-color 0.3s ease;
  &:hover {
    border-color: #00d4ff;
  }
}
</style>
