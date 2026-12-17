<script setup>
import CardItem from './Card.vue'

const cards = [
  {
    mainTitle: "Experience",
    title: "Software Developer Intern (Jun 2025 – Mar 2026)",
    location: "Robert Bosch Kft., Budapest",
    content: [
      "Worked in an agile enterprise team: regular team meetings, sprint planning and code reviews",
      "Refactored and optimized legacy code in active C# / .NET projects to improve performance and maintainability",
      "Implemented unit and integration tests using xUnit, following Test-Driven Development (TDD) practices",
      "Used Git for version control and Azure DevOps for agile task management",
      "Developed automated E2E API tests using Bruno to validate API workflows and endpoints",
      "Collaborated with developers on API design and the implementation of shared features",
    ]
  },
  {
    mainTitle: "Studies",
    title: "BSc, Computer Science Engineering (Sep 2023 – Feb 2027)",
    location: "Obuda University, Budapest",
    content: [
      "Final-semester student specializing in Software Design and Development, with a focus on full-stack .NET and Angular",
      { label: "Specialization", text: "backend and frontend development, modern software technologies, large-scale systems, parallel and distributed programming" },
      { label: "Software development", text: "C#, data structures and algorithms, databases, design patterns, software architecture, .NET MAUI, ASP.NET Core" },
      { label: "Networks and systems", text: "TCP/IP, Cisco Packet Tracer, Windows and Linux servers, Active Directory, IT security, firewalls, computer architecture" },
      { label: "AI", text: "data preparation, machine learning, neural networks and model training in Python" }
    ]
  }
]
</script>

<template>
    <div class="container">
        <CardItem
            v-for="(card, index) in cards"
            :key="index"
            :main-title="card.mainTitle"
            :title="card.title"
            :location="card.location"
            :content="card.content"
        />
    </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: row;
  justify-content: center;
  gap: 60px;
}

@media (max-width: 1100px) {
  .container {
    flex-direction: column;
    align-items: center;
    gap: 15px;
  }
}
</style>
