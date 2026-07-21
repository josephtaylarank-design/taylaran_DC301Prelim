<script setup>
const status = true
</script>

<template>
  <div class="card">
    <h2>Online Course Enrollment System</h2>

    <img src="./onlinecourse.jpg" width="350" alt="Online Course">

    <p><strong>Learner Name:</strong> Klint Joseph Taylaran</p>
    <p><strong>Program:</strong> BS Information Technology</p>
    <p><strong>Learning Track:</strong> Web Development</p>
    <p><strong>Student ID:</strong> 2024-0001</p>

    <h3>Course Status</h3>

    <p :style="{ color: status ? 'green' : 'red' }">
      {{ status ? "In Progress" : "Completed" }}
    </p>
  </div>
</template>