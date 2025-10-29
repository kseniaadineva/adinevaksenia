<template>
  <div class="app">
    <h1>Мой список дел</h1>
    
    <div class="tasks-list">
      <TaskItem 
        v-for="task in tasks" 
        :task="task"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import TaskItem from './TaskItem.vue'

const tasks = [
  {
    title: "Зайти в игру",
    text: "Выполнить ежедневные задания"
  },
  {
    title: "Подготовиться к зачету", 
    text: "Выучить темы для зачета"
  },
  {
    title: "Покормить кота",
    text: "Померить у кота кровь и сделать укол, покормив его"
  }
]
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
}

.tasks-list {
  margin-top: 20px;
}
</style>