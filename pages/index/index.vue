<template>
  <view class="container">
    <view class="game-header">
      <text class="score">分数: {{score}}</text>
      <text class="high-score">最高分: {{highScore}}</text>
    </view>
    
    <canvas 
      canvas-id="gameCanvas" 
      class="game-canvas"
      :style="{ width: canvasSize + 'rpx', height: canvasSize + 'rpx' }">
    </canvas>
    
    <view class="game-controls">
      <button 
        class="control-btn" 
        @tap="toggleGame"
        :class="{ 'btn-pause': gameRunning, 'btn-start': !gameRunning }">
        {{gameRunning ? '暂停' : '开始'}}
      </button>
      <button class="control-btn btn-reset" @tap="resetGame">重新开始</button>
    </view>
    
    <!-- 摇杆控制区域 -->
    <view class="joystick-container">
      <view class="joystick-base" 
            @touchstart="onJoystickStart" 
            @touchmove="onJoystickMove" 
            @touchend="onJoystickEnd">
        <view class="joystick-stick" 
              :style="{ transform: 'translate(' + joystickX + 'rpx, ' + joystickY + 'rpx)' }">
        </view>
      </view>
      <text class="joystick-text">滑动控制方向</text>
    </view>
    
    <view class="direction-controls" v-if="!gameRunning && gameOver">
      <text class="game-over-text">游戏结束!</text>
      <text class="final-score">最终分数: {{score}}</text>
    </view>
    
    <view class="instructions">
      <text class="instruction-text">使用摇杆控制蛇的移动方向</text>
      <text class="instruction-text">食物可以出现在蛇身上，增加挑战性！</text>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      // 游戏状态
      gameRunning: false,
      gameOver: false,
      
      // 画布配置
      canvas: null,
      ctx: null,
      tileCount: 20, // 格子数量
      canvasSize: 400, // rpx单位(用于样式)
      canvasSizePx: 200, // px单位(用于绘制，400rpx ≈ 200px)
      
      // 蛇的数据
      snake: [
        { x: 10, y: 10 }
      ],
      dx: 0,
      dy: 0,
      
      // 食物位置
      foodX: 15,
      foodY: 15,
      
      // 分数
      score: 0,
      highScore: 0,
      
      // 摇杆控制
      joystickBase: null,
      joystickBaseRect: null, // 缓存摇杆基座位置
      joystickX: 0,
      joystickY: 0,
      joystickMaxDistance: 40, // rpx单位
      isJoystickActive: false,

      // 游戏循环
      gameLoop: null,

      // 缓存计算值
      tileSize: 0 // 每个格子的像素大小
    }
  },
  
  onReady() {
    // 在onReady中初始化canvas，确保DOM已经渲染完成
    this.initGame();
    this.loadHighScore();
  },
  
  onUnload() {
    if (this.gameLoop) {
      clearInterval(this.gameLoop);
    }
  },
  
  methods: {
    // 初始化游戏
    initGame() {
      this.ctx = uni.createCanvasContext('gameCanvas', this);

      // 缓存tile大小计算
      this.tileSize = this.canvasSizePx / this.tileCount;

      // 生成初始食物
      this.generateFood();

      // 缓存摇杆基座位置
      this.cacheJoystickPosition();

      // 延迟绘制，确保canvas初始化完成
      setTimeout(() => {
        this.drawGame();
      }, 100);
    },

    // 缓存摇杆基座位置
    cacheJoystickPosition() {
      const query = uni.createSelectorQuery().in(this);
      query.select('.joystick-base').boundingClientRect(rect => {
        if (rect) {
          this.joystickBaseRect = {
            centerX: rect.left + rect.width / 2,
            centerY: rect.top + rect.height / 2
          };
        }
      }).exec();
    },
    
    // 绘制游戏
    drawGame() {
      if (!this.ctx) return;

      try {
        // 清空画布 - 使用px单位
        this.ctx.fillStyle = '#2c3e50';
        this.ctx.fillRect(0, 0, this.canvasSizePx, this.canvasSizePx);

        // 绘制蛇
        const size = this.tileSize - 1;
        this.snake.forEach((segment, index) => {
          if (index === 0) {
            // 蛇头用不同颜色
            this.ctx.fillStyle = '#2ecc71';
          } else {
            this.ctx.fillStyle = '#27ae60';
          }

          const x = segment.x * this.tileSize;
          const y = segment.y * this.tileSize;

          this.ctx.fillRect(x, y, size, size);
        });

        // 绘制食物 - 允许出现在蛇身上，使用特殊颜色区分
        let foodColor = '#e74c3c'; // 默认红色

        // 检查食物是否在蛇身上，如果在则使用不同的颜色
        const onSnakeBody = this.snake.some(segment =>
          segment.x === this.foodX && segment.y === this.foodY
        );

        if (onSnakeBody) {
          foodColor = '#f39c12'; // 橙色，表示在蛇身上的食物
        }

        this.ctx.fillStyle = foodColor;
        this.ctx.fillRect(
          this.foodX * this.tileSize,
          this.foodY * this.tileSize,
          size,
          size
        );

        // 重要：调用draw()方法将绘制内容显示到canvas
        this.ctx.draw();

      } catch (error) {
        console.error('绘制游戏失败:', error);
      }
    },
    
    // 移动蛇
    moveSnake() {
      if (this.dx === 0 && this.dy === 0) return;

      const head = { x: this.snake[0].x + this.dx, y: this.snake[0].y + this.dy };

      // 穿墙处理 - 从对面边界出现
      if (head.x < 0) {
        head.x = this.tileCount - 1;
      } else if (head.x >= this.tileCount) {
        head.x = 0;
      }

      if (head.y < 0) {
        head.y = this.tileCount - 1;
      } else if (head.y >= this.tileCount) {
        head.y = 0;
      }

      // 检查碰撞自己
      for (let segment of this.snake) {
        if (head.x === segment.x && head.y === segment.y) {
          this.endGame();
          return;
        }
      }

      this.snake.unshift(head);

      // 检查吃到食物 - 允许食物出现在蛇身上
      if (head.x === this.foodX && head.y === this.foodY) {
        this.score += 10;
        // 重要：生成新食物（允许出现在蛇身上）
        this.generateFood();
      } else {
        this.snake.pop();
      }

      this.drawGame();
    },
    
    // 生成食物 - 允许出现在蛇身上，使用简单随机生成
    generateFood() {
      // 简单随机生成，允许出现在蛇身上
      this.foodX = Math.floor(Math.random() * this.tileCount);
      this.foodY = Math.floor(Math.random() * this.tileCount);

      // 边界检查，确保食物在有效范围内
      this.foodX = Math.max(0, Math.min(this.foodX, this.tileCount - 1));
      this.foodY = Math.max(0, Math.min(this.foodY, this.tileCount - 1));
    },
    
    // 摇杆控制事件
    onJoystickStart(e) {
      if (!this.gameRunning) return;
      this.isJoystickActive = true;
      // 如果还没有缓存摇杆位置，现在缓存一次
      if (!this.joystickBaseRect) {
        this.cacheJoystickPosition();
      }
    },

    onJoystickMove(e) {
      if (!this.gameRunning || !this.isJoystickActive || !this.joystickBaseRect) return;

      const touch = e.touches[0];

      // 使用缓存的摇杆基座位置，避免频繁DOM查询
      const centerX = this.joystickBaseRect.centerX;
      const centerY = this.joystickBaseRect.centerY;

      // 计算相对于中心的偏移(px单位)
      let deltaX = touch.clientX - centerX;
      let deltaY = touch.clientY - centerY;

      // 计算距离
      const distance = Math.sqrt(deltaX * deltaX + deltaY * deltaY);

      // 转换最大距离为px (40rpx ≈ 20px)
      const maxDistancePx = this.joystickMaxDistance / 2;

      // 限制最大距离
      if (distance > maxDistancePx) {
        deltaX = (deltaX / distance) * maxDistancePx;
        deltaY = (deltaY / distance) * maxDistancePx;
      }

      // 转换回rpx用于显示
      this.joystickX = deltaX * 2;
      this.joystickY = deltaY * 2;

      // 根据摇杆位置更新蛇的方向(使用px单位的偏移)
      this.updateSnakeDirection(deltaX, deltaY);
    },
    
    onJoystickEnd() {
      this.isJoystickActive = false;
      // 摇杆回中
      this.joystickX = 0;
      this.joystickY = 0;
      // 注意：蛇的方向保持不变，不会重置为0
    },

    // 根据摇杆偏移更新蛇的方向
    updateSnakeDirection(deltaX, deltaY) {
      // 设置阈值，避免微小移动导致方向变化(px单位)
      const threshold = 5;

      if (Math.abs(deltaX) < threshold && Math.abs(deltaY) < threshold) {
        return;
      }

      // 判断主要方向
      if (Math.abs(deltaX) > Math.abs(deltaY)) {
        // 水平方向
        if (deltaX > 0 && this.dx !== -1) {
          // 向右，且当前不是向左
          this.dx = 1;
          this.dy = 0;
        } else if (deltaX < 0 && this.dx !== 1) {
          // 向左，且当前不是向右
          this.dx = -1;
          this.dy = 0;
        }
      } else {
        // 垂直方向
        if (deltaY > 0 && this.dy !== -1) {
          // 向下，且当前不是向上
          this.dx = 0;
          this.dy = 1;
        } else if (deltaY < 0 && this.dy !== 1) {
          // 向上，且当前不是向下
          this.dx = 0;
          this.dy = -1;
        }
      }
    },
    
    // 游戏控制
    toggleGame() {
      if (this.gameOver) {
        this.resetGame();
        return;
      }
      
      if (this.gameRunning) {
        this.pauseGame();
      } else {
        this.startGame();
      }
    },
    
    startGame() {
      if (this.dx === 0 && this.dy === 0) {
        // 初始方向向右
        this.dx = 1;
        this.dy = 0;
      }

      this.gameRunning = true;
      this.gameLoop = setInterval(() => {
        this.moveSnake();
      }, 200);
    },

    pauseGame() {
      this.gameRunning = false;
      if (this.gameLoop) {
        clearInterval(this.gameLoop);
      }
      // 重置摇杆位置
      this.joystickX = 0;
      this.joystickY = 0;
      this.isJoystickActive = false;
    },

    endGame() {
      this.gameRunning = false;
      this.gameOver = true;
      if (this.gameLoop) {
        clearInterval(this.gameLoop);
      }
      // 重置摇杆位置
      this.joystickX = 0;
      this.joystickY = 0;
      this.isJoystickActive = false;

      if (this.score > this.highScore) {
        this.highScore = this.score;
        this.saveHighScore();
      }
    },

    resetGame() {
      this.gameRunning = false;
      this.gameOver = false;
      this.score = 0;
      this.snake = [{ x: 10, y: 10 }];
      this.dx = 0;
      this.dy = 0;
      // 重置摇杆位置
      this.joystickX = 0;
      this.joystickY = 0;
      this.isJoystickActive = false;
      this.generateFood();

      // 延迟绘制，确保重置完成
      setTimeout(() => {
        this.drawGame();
      }, 100);

      if (this.gameLoop) {
        clearInterval(this.gameLoop);
      }
    },

    // 本地存储
    saveHighScore() {
      uni.setStorageSync('snakeHighScore', this.highScore);
    },

    loadHighScore() {
      try {
        const score = uni.getStorageSync('snakeHighScore');
        if (score) {
          this.highScore = score;
        }
      } catch (error) {
        console.error('加载最高分失败:', error);
      }
    }
  }
}
</script>

<style>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20rpx;
  background-color: #34495e;
  min-height: 100vh;
}

.game-header {
  display: flex;
  justify-content: space-between;
  width: 400rpx;
  margin-bottom: 20rpx;
  color: #ecf0f1;
  font-size: 32rpx;
  font-weight: bold;
}

.game-canvas {
  border: 4rpx solid #ecf0f1;
  border-radius: 10rpx;
  background-color: #2c3e50;
}

.game-controls {
  display: flex;
  justify-content: space-between;
  width: 400rpx;
  margin-top: 30rpx;
}

.control-btn {
  padding: 20rpx 40rpx;
  border: none;
  border-radius: 10rpx;
  font-size: 28rpx;
  font-weight: bold;
  color: white;
}

.btn-start {
  background-color: #27ae60;
}

.btn-pause {
  background-color: #f39c12;
}

.btn-reset {
  background-color: #e74c3c;
}

/* 摇杆样式 */
.joystick-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 40rpx;
}

.joystick-base {
  width: 120rpx;
  height: 120rpx;
  border-radius: 60rpx;
  background-color: rgba(255, 255, 255, 0.2);
  border: 4rpx solid rgba(255, 255, 255, 0.4);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: none;
}

.joystick-stick {
  width: 50rpx;
  height: 50rpx;
  border-radius: 25rpx;
  background-color: #ecf0f1;
  position: absolute;
  transition: none;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.3);
}

.joystick-text {
  color: #bdc3c7;
  font-size: 24rpx;
  margin-top: 20rpx;
}

.direction-controls {
  margin-top: 20rpx;
  text-align: center;
}

.game-over-text {
  color: #e74c3c;
  font-size: 36rpx;
  font-weight: bold;
  display: block;
  margin-bottom: 10rpx;
}

.final-score {
  color: #f39c12;
  font-size: 28rpx;
  display: block;
}

.instructions {
  margin-top: 30rpx;
  text-align: center;
}

.instruction-text {
  color: #bdc3c7;
  font-size: 24rpx;
  display: block;
  margin-bottom: 10rpx;
}
</style>