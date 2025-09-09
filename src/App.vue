<template>
  <div class="container">
    <h1>Список задач</h1>

    <div class="add-task">
      <input
        v-model="newTask"
        @keyup.enter="addTask"
        placeholder="Новая задача..."
      />
      <button @click="addTask">Добавить</button>
    </div>

    <div class="filters">
      <button @click="setFilter(null)" :class="{ active: filter === null }">Все</button>
      <button @click="setFilter('pending')" :class="{ active: filter === 'pending' }">В процессе</button>
      <button @click="setFilter('ready')" :class="{ active: filter === 'ready' }">Готовые</button>
    </div>

    <ul class="tasks">
      <li
        v-for="task in filteredTasks"
        :key="task.id"
        :class="{ done: task.status === 'ready' }"
      >
        <span @click="toggleTask(task)">
          {{ task.title }}
        </span>
        <button class="delete" @click="deleteTask(task)">✕</button>
      </li>
    </ul>
  </div>
</template>

<script>
const API = "http://localhost/todo_plain_php/public/api.php";

export default {
  data() {
    return {
      tasks: [],
      newTask: "",
      filter: null,
    };
  },
  computed: {
    filteredTasks() {
      if (!this.filter) return this.tasks;
      return this.tasks.filter((t) => t.status === this.filter);
    },
  },
  methods: {
    async loadTasks() {
      const res = await fetch(API);
      this.tasks = await res.json();
    },
    async addTask() {
      if (!this.newTask.trim()) return;
      const res = await fetch(API, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ title: this.newTask }),
      });
      const task = await res.json();
      this.tasks.unshift(task);
      this.newTask = "";
    },
    async toggleTask(task) {
      const res = await fetch(`${API}?id=${task.id}`, { method: "PUT" });
      const updated = await res.json();
      task.status = updated.status;
    },
    async deleteTask(task) {
      await fetch(`${API}?id=${task.id}`, { method: "DELETE" });
      this.tasks = this.tasks.filter((t) => t.id !== task.id);
    },
    setFilter(f) {
      this.filter = f;
    },
  },
  mounted() {
    this.loadTasks();
  },
};
</script>

<style>
.container {
  max-width: 500px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}
h1 {
  text-align: center;
}
.add-task {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.add-task input {
  flex: 1;
  padding: 8px;
}
.add-task button {
  padding: 8px 12px;
}
.filters {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  gap: 10px;
}
.filters button {
  padding: 5px 10px;
}
.filters .active {
  font-weight: bold;
  text-decoration: underline;
}
.tasks {
  list-style: none;
  padding: 0;
}
.tasks li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  border-bottom: 1px solid #ccc;
  cursor: pointer;
}
.tasks li.done span {
  text-decoration: line-through;
  color: gray;
}
.tasks li .delete {
  background: transparent;
  border: none;
  color: red;
  cursor: pointer;
}
</style>
