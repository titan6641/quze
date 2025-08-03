<template>
  <div class="container">
    <MainMenu
      v-if="screen === 'menu'"
      @start="startQuiz"
      @backToHistory="screen = 'history'"
    />
    <Quiz
      v-if="screen === 'quiz'"
      @finish="endQuiz"
    />
    <Result
      v-if="screen === 'result'"
      :score="score"
      @back="goToMenu"
    />
    <History
      v-if="screen === 'history'"
      :history="history"
      @back="goToMenu"
    />
  </div>
</template>

<script>
import MainMenu from './components/MainMenu.vue'
import Quiz from './components/Quiz.vue'
import Result from './components/Result.vue'
import History from './components/History.vue'

export default {
  components: { MainMenu, Quiz, Result, History },
  data() {
    return {
      screen: 'menu',
      score: 0,
      history: JSON.parse(localStorage.getItem('quizHistory')) || []
    }
  },
  methods: {
    startQuiz() {
      this.screen = 'quiz'
    },
    endQuiz(score) {
      this.score = score
      this.history.unshift({
        score,
        date: new Date().toLocaleString()
      })
      localStorage.setItem('quizHistory', JSON.stringify(this.history))
      this.screen = 'result'
    },
    goToMenu() {
      this.screen = 'menu'
    }
  }
}
</script>
