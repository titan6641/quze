<template>
  <h2>
    Вопрос {{ currentIndex + 1 }} из {{ questions.length }}
    <span style="float: right; color: #00ffc6;">⏱️ {{ timeLeft }}с</span>
  </h2>
  <div>
    <h2>Вопрос {{ currentIndex + 1 }} из {{ questions.length }}</h2>
    <p style="font-size: 1.2rem; margin-bottom: 1.5rem;" v-html="typedQuestion"></p>

    <div v-for="(option, index) in current.options" :key="index">
      <button
        :class="buttonClass(index)"
        :disabled="answered"
        @click="selectAnswer(index)"
      >
        {{ option }}
      </button>
    </div>

    <button
      v-if="answered && currentIndex < questions.length - 1"
      class="menu-button"
      @click="nextQuestion"
    >
      ➡ Следующий
    </button>

    <button
      v-if="answered && currentIndex === questions.length - 1"
      class="menu-button"
      @click="finishQuiz"
    >
      ✅ Завершить
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      currentIndex: 0,
      selected: null,
      score: 0,
      answered: false,
      typedQuestion: '',
      typingInterval: null,
      timeLeft: 60,
      timerInterval: null,
      questions: [
        {
          question: 'Какая планета самая горячая в Солнечной системе?',
          options: ['Меркурий', 'Венера', 'Марс', 'Юпитер'],
          answer: 1
        },
        {
          question: 'Сколько хромосом у человека?',
          options: ['23', '46', '44', '48'],
          answer: 1
        },
        {
          question: 'Кто написал «1984»?',
          options: ['Джордж Оруэлл', 'Альдус Хаксли', 'Рэй Брэдбери', 'Фрэнц Кафка'],
          answer: 0
        },
        {
          question: 'Какой элемент обозначается символом "Fe"?',
          options: ['Фтор', 'Феррий', 'Железо', 'Фосфор'],
          answer: 2
        },
        {
          question: 'Что из этого не является языком программирования?',
          options: ['Python', 'HTML', 'Ruby', 'Java'],
          answer: 1
        },
        {
          question: 'Самая длинная река в мире?',
          options: ['Амазонка', 'Нил', 'Миссисипи', 'Янцзы'],
          answer: 0
        },
        {
          question: 'Сколько костей у взрослого человека?',
          options: ['196', '206', '201', '211'],
          answer: 1
        },
        {
          question: 'Какой газ мы вдыхаем для дыхания?',
          options: ['Азот', 'Углекислый газ', 'Кислород', 'Водород'],
          answer: 2
        },
        {
          question: 'Сколько будет 2 в степени 5?',
          options: ['10', '25', '16', '32'],
          answer: 3
        },
        {
          question: 'Какое животное самое большое на Земле?',
          options: ['Слон', 'Голубой кит', 'Жираф', 'Кашалот'],
          answer: 1
        }
      ]
    }
  },
  computed: {
    current() {
      return this.questions[this.currentIndex]
    }
  },
  methods: {
    typeText(text) {
      this.typedQuestion = ''
      let i = 0
      clearInterval(this.typingInterval)
      this.typingInterval = setInterval(() => {
        if (i < text.length) {
          this.typedQuestion += text[i]
          i++
        } else {
          clearInterval(this.typingInterval)
        }
      }, 20)
    },
    startTimer() {
    this.timeLeft = 60
    clearInterval(this.timerInterval)
    this.timerInterval = setInterval(() => {
      this.timeLeft--
      if (this.timeLeft <= 0) {
        clearInterval(this.timerInterval)
        alert('⏰ Время вышло! Попробуйте ещё раз.')
        this.resetQuiz()
      }
    }, 1000)
  },
   resetQuiz() {
    this.currentIndex = 0
    this.selected = null
    this.score = 0
    this.answered = false
    this.typedQuestion = ''
    this.typeText(this.questions[0].question)
    this.startTimer()
  },
    selectAnswer(index) {
      this.selected = index
      this.answered = true
      if (index === this.current.answer) {
        this.score++
      }
    },
    buttonClass(index) {
      if (!this.answered) return 'default'
      if (index === this.current.answer) return 'correct'
      if (index === this.selected) return 'incorrect'
      return 'default'
    },
    nextQuestion() {
      this.currentIndex++
      this.selected = null
      this.answered = false
      this.typeText(this.current.question)
    },
    finishQuiz() {
        clearInterval(this.timerInterval)
        this.$emit('finish', this.score)
    }
  },
  mounted() {
      this.typeText(this.current.question)
      this.startTimer()
  }
}
</script>
