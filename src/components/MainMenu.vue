<template>
  <div>
    <h1>🧠 Квиз по интересным фактам</h1>
    <button class="menu-button" @click="$emit('start')">🚀 Начать квиз</button>
    <button class="menu-button" @click="$emit('backToHistory')">📜 История результатов</button>
  </div>
</template>
