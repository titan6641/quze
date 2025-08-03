<template>
  <div>
    <h2>🎉 Вы завершили квиз!</h2>
    <p style="text-align:center; font-size: 1.2rem;">Ваш результат: <strong>{{ score }}/10</strong></p>
    <button class="menu-button" @click="$emit('back')">⬅ Вернуться в меню</button>
  </div>
</template>

<script>
export default {
  props: {
    score: Number
  }
}
</script>
