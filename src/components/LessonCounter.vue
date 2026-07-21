<script setup>
import { ref } from 'vue'

const completedLessons = ref(0)

function complete() {
  completedLessons.value++
}

function undo() {
  if (completedLessons.value > 0) {
    completedLessons.value--
  }
}
</script>

<template>

<div class="card">

<h2>Completed Lessons</h2>

<h1>{{ completedLessons }}</h1>

<button @click="complete">
Complete
</button>

<button @click="undo">
Undo
</button>

</div>

</template>