<template>
  <div class="container">
    <h1>L3SOD C Timetable</h1>

    <!-- Days Buttons -->
    <div class="days">
      <button
        v-for="day in days"
        :key="day"
        class="day-btn"
        :class="{ active: activeDay === day }"
        @click="activeDay = day"
      >
        {{ day }}
      </button>
    </div>

    <!-- Timetable Panel -->
    <div class="panel">
      <h2>{{ activeDay }} Lessons</h2>

      <table>
        <thead>
          <tr>
            <th>Time</th>
            <th>Lesson</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="(row, index) in schedule[activeDay]"
            :key="index"
            :class="{
              'break-row': row.type === 'break',
              'lunch-row': row.type === 'lunch'
            }"
          >
            <td class="time-cell">
              {{ row.time }}
            </td>

            <td class="lesson-cell">
              {{ row.lesson }}
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const days = [
  "Monday",
  "Tuesday",
  "Wednesday",
  "Thursday",
  "Friday",
];

const activeDay = ref("Monday");

const schedule = {
  Monday: [
    { time: "08:00 - 09:00", lesson: "DGV" },
    { time: "09:00 - 10:00", lesson: "DGV" },
    { time: "10:00 - 10:30", lesson: "BREAK", type: "break" },
    { time: "10:30 - 11:30", lesson: "PHY" },
    { time: "11:30 - 12:30", lesson: "PHY" },
    { time: "12:30 - 13:30", lesson: "LUNCH", type: "lunch" },
    { time: "13:30 - 14:30", lesson: "DJF prac 1" },
    { time: "14:30 - 15:30", lesson: "DJF prac 1" },
    { time: "15:30 - 16:00", lesson: "BREAK", type: "break" },
    { time: "16:00 - 17:00", lesson: "GO" },
  ],

  Tuesday: [
    { time: "08:00 - 09:00", lesson: "VC" },
    { time: "09:00 - 10:00", lesson: "VC" },
    { time: "10:00 - 10:30", lesson: "BREAK", type: "break" },
    { time: "10:30 - 11:30", lesson: "CL" },
    { time: "11:30 - 12:30", lesson: "CL" },
    { time: "12:30 - 13:30", lesson: "LUNCH", type: "lunch" },
    { time: "13:30 - 14:30", lesson: "VC Prac" },
    { time: "14:30 - 15:30", lesson: "DJF prac" },
    { time: "15:30 - 16:00", lesson: "BREAK", type: "break" },
    { time: "16:00 - 17:00", lesson: "DJF prac" },
  ],

  Wednesday: [
    { time: "08:00 - 09:00", lesson: "MATH" },
    { time: "09:00 - 10:00", lesson: "MATH" },
    { time: "10:00 - 10:30", lesson: "BREAK", type: "break" },
    { time: "10:30 - 11:30", lesson: "UI/UX" },
    { time: "11:30 - 12:30", lesson: "UI/UX" },
    { time: "12:30 - 13:30", lesson: "LUNCH", type: "lunch" },
    { time: "13:30 - 14:30", lesson: "DJF prac 1" },
    { time: "14:30 - 15:30", lesson: "DJF prac 1" },
    { time: "15:30 - 16:00", lesson: "BREAK", type: "break" },
    { time: "16:00 - 17:00", lesson: "DJF" },
  ],

  Thursday: [
    { time: "08:00 - 09:00", lesson: "DGV" },
    { time: "09:00 - 10:00", lesson: "DGV" },
    { time: "10:00 - 10:30", lesson: "BREAK", type: "break" },
    { time: "10:30 - 11:30", lesson: "UI/UX" },
    { time: "11:30 - 12:30", lesson: "UI/UX" },
    { time: "12:30 - 13:30", lesson: "LUNCH", type: "lunch" },
    { time: "13:30 - 14:30", lesson: "FR" },
    { time: "14:30 - 15:30", lesson: "FR" },
    { time: "15:30 - 16:00", lesson: "BREAK", type: "break" },
    { time: "16:00 - 17:00", lesson: "DJF" },
  ],

  Friday: [
    { time: "08:00 - 09:00", lesson: "DJF" },
    { time: "09:00 - 10:00", lesson: "DJF" },
    { time: "10:00 - 10:30", lesson: "BREAK", type: "break" },
    { time: "10:30 - 11:30", lesson: "DJF prac 1" },
    { time: "11:30 - 12:30", lesson: "MATH" },
    { time: "12:30 - 13:30", lesson: "LUNCH", type: "lunch" },
    { time: "13:30 - 14:30", lesson: "—" },
    { time: "14:30 - 15:30", lesson: "—" },
    { time: "15:30 - 16:00", lesson: "BREAK", type: "break" },
    { time: "16:00 - 17:00", lesson: "—" },
  ],
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.container {
  font-family: "Segoe UI", Arial, sans-serif;
  background: #e8edf7;
  min-height: 100vh;
  padding: 2rem 1rem;
}

h1 {
  text-align: center;
  font-size: 2.6rem;
  font-weight: 800;
  color: #1a3a6b;
  margin-bottom: 1.4rem;
}

.days {
  display: flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 2rem;
}

.day-btn {
  padding: 11px 26px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  font-size: 15px;
  font-weight: 700;
  background: #1e3a7a;
  color: white;
  transition: 0.2s;
}

.day-btn:hover {
  background: #2a52a8;
}

.day-btn.active {
  background: #f5a623;
}

.panel {
  background: white;
  border-radius: 16px;
  padding: 2rem;
  max-width: 860px;
  margin: auto;
  box-shadow: 0 4px 24px rgba(30, 58, 122, 0.09);
}

.panel h2 {
  text-align: center;
  font-size: 1.25rem;
  font-weight: 700;
  color: #1a3a6b;
  margin-bottom: 1.2rem;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead tr {
  background: #1e3a7a;
}

thead th {
  color: white;
  font-size: 15px;
  font-weight: 700;
  padding: 13px 20px;
  text-align: center;
}

thead th:first-child {
  border-radius: 8px 0 0 8px;
}

thead th:last-child {
  border-radius: 0 8px 8px 0;
}

tbody tr {
  border-bottom: 1px solid #e8edf7;
}

tbody td {
  padding: 14px 20px;
  text-align: center;
  font-size: 14px;
}

.time-cell {
  color: #6b7a9e;
  font-weight: 500;
}

.lesson-cell {
  color: #6b7a9e;
}

.break-row td {
  background: #f0f4ff;
}

.break-row .lesson-cell {
  color: #9ba8c5;
  font-style: italic;
  font-weight: 600;
}

.lunch-row td {
  background: #fff8ee;
}

.lunch-row .lesson-cell {
  color: #c97a00;
  font-style: italic;
  font-weight: 600;
}
</style>