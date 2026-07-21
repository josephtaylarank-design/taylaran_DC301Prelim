<script setup>

defineProps({
  learnerName: String,
  program: String,
  track: String,
  studentID: String
})

const courses = [
  "HTML",
  "CSS",
  "JavaScript",
  "Vue.js",
  "Database"
]

</script>

<template>

<div class="card">  
<h2>Learner Profile</h2>

<p>{{ learnerName }}</p>

<p>{{ program }}</p>

<p>{{ track }}</p>

<p>{{ studentID }}</p>

<hr>

<h2>Courses</h2>

<ul>

<li
v-for="course in courses"
:key="course">

{{ course }}

<h2>Classification</h2>

<p v-if="courses.length >= 5">
Advanced Learner
</p>

<p v-else>
Beginner Learner
</p>

</li>

</ul>

</div>

</template>