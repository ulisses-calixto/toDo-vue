<template>
  <div class="container">
    <section class="input-section">
      <input class="input-task" v-model="novaTask" placeholder="Nova tarefa" />
      <button @click="addTask">+Adicionar</button>
    </section>

    <TaskList
      :tasks="tasks"
      @update-task="updateTask"
      @delete-task="deleteTask"
    />
  </div>
</template>

<script>
import TaskList from './components/TaskList.vue'

export default {
  name: 'App',
  components: { TaskList },
  data() {
    return {
      novaTask: '',
      tasks: []
    }
  },
  methods: {
    addTask() {
      if (!this.novaTask.trim()) return
      this.tasks.push({
        id: Date.now(),
        text: this.novaTask.trim(),
        done: false
      })
      this.newTask = ''
    },
    updateTask(updated) {
      const i = this.tasks.findIndex(t => t.id === updated.id)
      if (i !== -1) this.tasks[i] = updated
    },
    deleteTask(id) {
      this.tasks = this.tasks.filter(t => t.id !== id)
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 40px auto;
  padding: 20px;
  background: #dfe6e9;
  border-bottom: solid #007bff;
}

.input-section {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.input-task {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  outline: none;
  font-size: 16px;
}

.input-task:focus {
  border-color: #007bff;
}

button {
  background: #007bff;
  color: #fff;
  border: none;
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.2s;
}

button:hover {
  background: #0056b3;
}
</style>
