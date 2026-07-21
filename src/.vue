<template>
  <div class="card">
    <h2>Online Course Enrollment System</h2>

    <p><strong>Learner Name:</strong> Klint Joseph Taylaran</p>
    <p><strong>Program:</strong> BS Information Technology</p>
    <p><strong>Learning Track:</strong> Web Development</p>
    <p><strong>Student ID:</strong> 2024-0001</p>

    <img :src="image" width="350">

    <h3>Status</h3>

    <p v-if="status">
      In Progress
    </p>

    <p v-else>
      Completed
    </p>
  </div>
</template>

<script setup>
import image from '../assets/online-course.jpg'

const status = true
</script>