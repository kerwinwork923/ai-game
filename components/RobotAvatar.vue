<template>
  <div class="robot-avatar" :class="[`size-${size}`, `mood-${mood}`]">
    <div class="robot-head">
      <div class="robot-face">
        <div class="robot-eyes">
          <div class="eye left-eye"></div>
          <div class="eye right-eye"></div>
        </div>
        <div class="robot-mouth"></div>
      </div>
      <div class="robot-antenna left-antenna"></div>
      <div class="robot-antenna right-antenna"></div>
    </div>
    <div class="robot-body" v-if="showBody">
      <div class="robot-chest">
        <div class="chest-light"></div>
      </div>
      <div class="robot-arms">
        <div class="arm left-arm"></div>
        <div class="arm right-arm"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  size: {
    type: String,
    default: 'medium',
    validator: (value) => ['small', 'medium', 'large'].includes(value)
  },
  mood: {
    type: String,
    default: 'happy',
    validator: (value) => ['happy', 'neutral', 'sad', 'excited'].includes(value)
  },
  showBody: {
    type: Boolean,
    default: false
  }
})
</script>

<style lang="scss" scoped>
.robot-avatar {
  display: inline-block;
  position: relative;
  
  &.size-small {
    transform: scale(0.6);
  }
  
  &.size-medium {
    transform: scale(1);
  }
  
  &.size-large {
    transform: scale(1.4);
  }
}

.robot-head {
  width: 60px;
  height: 60px;
  background: linear-gradient(145deg, #4a90e2, #357abd);
  border-radius: 15px;
  position: relative;
  border: 3px solid #2c5aa0;
  box-shadow: 
    0 4px 8px rgba(0, 0, 0, 0.3),
    inset 0 2px 4px rgba(255, 255, 255, 0.2);
  
  &::before {
    content: '';
    position: absolute;
    top: 5px;
    left: 5px;
    right: 5px;
    bottom: 5px;
    background: linear-gradient(145deg, #5ba0f2, #4a90e2);
    border-radius: 10px;
    border: 1px solid rgba(255, 255, 255, 0.3);
  }
}

.robot-face {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40px;
  height: 30px;
}

.robot-eyes {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.eye {
  width: 12px;
  height: 12px;
  background: #00ff88;
  border-radius: 50%;
  position: relative;
  box-shadow: 0 0 10px #00ff88;
  animation: blink 3s infinite;
  
  &::before {
    content: '';
    position: absolute;
    top: 2px;
    left: 2px;
    width: 4px;
    height: 4px;
    background: #fff;
    border-radius: 50%;
  }
  
  &.left-eye {
    animation-delay: 0s;
  }
  
  &.right-eye {
    animation-delay: 0.5s;
  }
}

.robot-mouth {
  width: 20px;
  height: 8px;
  background: #ff6b6b;
  border-radius: 0 0 10px 10px;
  margin: 0 auto;
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: 2px;
    left: 4px;
    right: 4px;
    height: 2px;
    background: #fff;
    border-radius: 1px;
  }
}

.robot-antenna {
  position: absolute;
  top: -8px;
  width: 3px;
  height: 12px;
  background: #ffd700;
  border-radius: 2px;
  
  &::after {
    content: '';
    position: absolute;
    top: -3px;
    left: -1px;
    width: 5px;
    height: 5px;
    background: #ff6b6b;
    border-radius: 50%;
    animation: pulse 2s infinite;
  }
  
  &.left-antenna {
    left: 15px;
    transform: rotate(-15deg);
  }
  
  &.right-antenna {
    right: 15px;
    transform: rotate(15deg);
  }
}

.robot-body {
  margin-top: 5px;
}

.robot-chest {
  width: 50px;
  height: 40px;
  background: linear-gradient(145deg, #3a7bd5, #2c5aa0);
  border-radius: 10px;
  margin: 0 auto;
  position: relative;
  border: 2px solid #1e3a8a;
  
  .chest-light {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 8px;
    height: 8px;
    background: #00ff88;
    border-radius: 50%;
    animation: pulse 1.5s infinite;
  }
}

.robot-arms {
  display: flex;
  justify-content: space-between;
  margin-top: 5px;
}

.arm {
  width: 6px;
  height: 25px;
  background: linear-gradient(145deg, #4a90e2, #357abd);
  border-radius: 3px;
  border: 1px solid #2c5aa0;
  
  &.left-arm {
    transform: rotate(-20deg);
  }
  
  &.right-arm {
    transform: rotate(20deg);
  }
}

// 心情變化
.mood-happy .robot-mouth {
  background: #00ff88;
  border-radius: 10px 10px 20px 20px;
  height: 10px;
}

.mood-sad .robot-mouth {
  background: #ff6b6b;
  border-radius: 20px 20px 10px 10px;
  height: 6px;
}

.mood-excited .eye {
  background: #ffd700;
  box-shadow: 0 0 15px #ffd700;
  animation: excited 0.5s infinite;
}

.mood-neutral .eye {
  background: #00bfff;
  box-shadow: 0 0 8px #00bfff;
}

// 動畫
@keyframes blink {
  0%, 90%, 100% {
    opacity: 1;
  }
  95% {
    opacity: 0.3;
  }
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.7;
    transform: scale(1.1);
  }
}

@keyframes excited {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
}

// 響應式設計
@media (max-width: 768px) {
  .robot-avatar.size-large {
    transform: scale(1.2);
  }
}
</style> 