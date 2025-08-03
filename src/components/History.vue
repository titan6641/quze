<template>
  <div>
    <h2>📜 История прохождений</h2>
    <div v-if="history.length === 0">
      <p style="text-align:center;">История пуста.</p>
    </div>
    <div v-else>
      <div
        v-for="(item, index) in history"
        :key="index"
        class="history-item"
      >
        <p><strong>{{ item.date }}</strong></p>
        <p>Баллов: {{ item.score }} / 10</p>
      </div>
    </div>
    <button class="menu-button" @click="$emit('back')">⬅ Назад в меню</button>
  </div>
</template>

<script>
export default {
  props: {
    history: Array
  }
}
</script>
