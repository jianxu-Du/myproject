<script setup>
// import HelloWorld from './components/HelloWorld.vue'
// import TheWelcome from './components/TheWelcome.vue'
import GameStarts from './components/GameStarts.vue'
import GameBoard from './components/GameBoard.vue'
import GameControls from './components/GameControls.vue'
import Instructions from './components/Instructions.vue'
import { ref, reactive, computed, watch, onUnmounted } from 'vue'
import { loadHighScore, saveHighScore} from './untils/storage.js'
// 当前数据
const currentScore = ref(0)
// 最高数据
const highScore = ref(loadHighScore() || 0)
// 游戏状态 (状态/时长/难度)
const GameState = reactive({
	isPlaying: false,
	timeLeft: 30,
	difficulty: 'medium',
	isLast10Seconds: false
})
const gameTimers = reactive({
	gameTimer: null,  //游戏计时器
	moleTimer: null  //地鼠出现时间
})
const holes = reactive(
  Array(9).fill().map(() => ({   //创建，填充，处理
	active: false,  //是否出现
	hit: false   //是否打中
 }))
 )
 
 // 游戏难度
const difficultySettings = {
	easy: { interval: 1500, points: 1, showTime: 1000},
	medium: {interval: 1000, points: 2, showTime: 750},
	hard: { interval: 500, points: 5, showTime: 500}
 }
 
// 根据难度计算得分
const scoreMultiper = computed(() => {
	return difficultySettings[GameState.difficulty].points
 })
// 游戏是否进行中
const startGame = () => {
	if(GameState.isPlaying) return
	// 重置
	resetGame()
	GameState.isPlaying = true
	// 倒计时开始，setInterval每隔一段时间执行一次
	gameTimers.gameTimer = setInterval(() => {
		GameState.timeLeft--    //--递减
		if (GameState.timeLeft <=10 && GameState.timeLeft > 0)
		    GameState.isLast10Seconds = true
		// 时间结束
		if (GameState.timeLeft <= 0) {
			// 结束游戏
			endGame()
			// GameState.timeLeft = 30
		}
	}, 1000)//一秒执行一次
	
	// 计时开始
	startMoleTimer() 
}

const startMoleTimer = () => {
	// 出现时间的间隔
	const interval = difficultySettings[GameState.difficulty].interval
	if (gameTimers.moleTimer) {
		clearInterval(gameTimers.moleTimer)
	}
	// 每隔interval秒执行一次
	gameTimers.moleTimer =setInterval(() => {
		if (GameState.isPlaying) {
			showRandomMole()
		}
	}, interval)
}
// 随机出现的老鼠
const showRandomMole = () => {
	holes.forEach((hole) => {
		hole.active = false
		hole.hit = false
	})
	// 随机生成，向下取整数/生成（0-1）*地鼠盒子长度
	const randomIndex = Math.floor(Math.random() * holes.length)
	holes[randomIndex].active = true
	
	// setTimeout,官方延迟指定时间后执行一次函数
	const showTime = difficultySettings[GameState.difficulty].showTime
	setTimeout(() => {
		if (holes[randomIndex].active) {
			holes[randomIndex].active = false
		} 
	},showTime)
}

// 打地鼠的方法
const whackMole = (index) => {
	if (!GameState.isPlaying) return
	if (holes[index].active && !holes[index].hit) {
		holes[index].hit = true
		
		const points = difficultySettings[GameState.difficulty].points
		currentScore.value += points
		if (currentScore.value > highScore.value) {
			highScore.value = currentScore.value
			saveHighScore(highScore.value)
		}
		setTimeout(() => {
			holes[index].hit = false
		}, 350)
	}
	
}
// 结束游戏
const endGame = () => {
	// 设置游戏状态为非进行
	GameState.isPlaying = false
	GameState.isLast10Seconds =false
	// 清除定时器（倒计时，老鼠出现时间）
	clearInterval(gameTimers.gameTimer)
	clearInterval(gameTimers.moleTimer)
	gameTimers.gameTimer = null
	gameTimers.moleTimer = null
	// 隐藏所有老鼠
	holes.forEach(hole => {
		hole.active = false
		hole.hit = false
	})
	// 延迟触发游戏结束，确保ui更新完成
	setTimeout(() => {
		alert(`得分是: ${currentScore.value}`)
		// GameState.timeLeft = 30
	},250)
}

// 重置游戏
const resetGame = () => {
	currentScore.value = 0
	GameState.timeLeft = 30
	// 隐藏
	holes.forEach((hole) => {
		hole.active = false
		hole.hit = false
	})
	// 清理计时器
	if (gameTimers.gameTimer) {
		gameTimers.gameTimer = null
	}
	
	if (gameTimers.moleTimer) {
		gameTimers.moleTimer = null
	}
	
}
// 更改游戏难度
const updateDifficulty = (newDifficulty) => {
	GameState.difficulty = newDifficulty
	
	if (GameState.isPlaying) {
		startMoleTimer()
	}
}
watch(GameState.difficulty,(newValue, oldValue) => {
	console.log(`难度已更改为${newValue}`)
	
	if (GameState.isPlaying) {
		startMoleTimer()
	}
})






</script>

<template>
	<div id="app">
		<div class="game-container">
			<header class="game-header">
				<h1><i class="fas fa-gamepad"></i>打地鼠</h1>
				<p class="game-author">小杜的尝试</p>
			</header>
			<!-- 主要内容，包括得分，玩法，说明等 -->
			<main class="game-main">
				
				<!-- 状态，得分，时间等 -->
				<GameStarts 
				:current-score="currentScore"
				:high-score="highScore"
				:time-left="GameState.timeLeft"
				:is-playing="GameState.isPlaying"
				:is-last-10-seconds="GameState.isLast10Seconds"
				></GameStarts>
				<!-- 游戏控制 -->
				<GameControls
				:is-playing="GameState.isPlaying"
				@start-game="startGame"
				:difficulty="GameState.difficulty"
				@update-difficulty="updateDifficulty"
				@reset-game="resetGame"
				></GameControls>
				<!-- 游戏模板 -->
				<GameBoard 
				:holes="holes"
				@whack="whackMole"
				></GameBoard>
				<!-- 游戏说明 -->
				<Instructions></Instructions>
			</main>
			<!-- 游戏尾页 -->
			<footer class="game-footer">
				<!-- 页脚文本 -->
				<p>合作联系邮箱：<a style="color: red;" href="mailto:someone@example.com">1324352339@qq.com</a></p>
			</footer>
		</div>
	</div>
</template>

<style scoped>
#app {
	min-height: 100vh;
	display: flex;
	justify-content: center;
	align-items: center;
	padding: 20px;
	background-color: burlywood;
	/* background: linear-gradient(155deg, #1a1a2e 0%, #16213e 100%); */
}

.game-container {
	max-width: 1000;
	width: 100%;
	background: rgba(0, 0, 0, 0.3);
	border-radius: 20px;
	padding: 20px;
	box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}
.game-header {
	text-align: center;
	margin-bottom: 30px;
}
.game-header h1 {
	font-size: 3rem;
	margin-bottom: 8px;
	color: hotpink;
	text-shadow: 1px 2px 5px rgba(0, 0, 0, 0.7);
}
.game-author {
	font-size: 1rem;
	color: #b0b0b0;
	font-style: italic;
}

.game-footer {
	text-align: center;
	padding: 20px;
	font-size: 1rem;
	border-top: 15px;
}

/* 适应平板css查询 */
@media (max-width: 768px) {
	.game-header h1{
		font-size: 2rem;
	}
	.game-container {
		padding: 20px;
	}
}

@media (max-width: 480px) {
	#app{
		padding: 10px;
	}
	.game-container {
		padding: 15px;
	}
	.game-header h1 {
		font-size: 1.8rem;
	}
}
</style>
