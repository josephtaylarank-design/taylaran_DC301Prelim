<script setup>
import LearnerProfile from './components/LearnerProfile.vue'
import LessonCounter from './components/LessonCounter.vue'
import CourseList from './components/CourseList.vue'

const learnerName = "Klint Joseph Taylaran"
const program = "BS Information Technology"
const track = "Web Development"
const studentID = "2024-0001"
</script>

<template>
  <LearnerProfile />

  <LessonCounter />

  <CourseList
    :learnerName="learnerName"
    :program="program"
    :track="track"
    :studentID="studentID"
  />
</template>

<style>
body{
  font-family: Arial;
  background:#f4f4f4;
  text-align:center;
}

.card{
  width:700px;
  margin:20px auto;
  padding:20px;
  background:white;
  border-radius:10px;
  box-shadow:0 0 10px gray;
}

button{
  margin:10px;
  padding:10px 20px;
}
</style>