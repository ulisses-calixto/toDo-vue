<template>
  <li class="task-item">
    <label>
      <input type="checkbox" :checked="task.done" @change="toggleDone"/>
      <span :class="{ done: task.done }">{{ task.text }}</span>
    </label>
    <button class="delete-btn" @click="$emit('delete-task', task.id)">Excluir</button>
  </li>
</template>

<script>
export default {
  name: 'TaskItem',
  props: { task: Object },
  emits: ['update-task', 'delete-task'],
  methods: {
    toggleDone() {
      const updatedTask = { ...this.task, done: !this.task.done }
      this.$emit('update-task', updatedTask)
    }
  }
}
</script>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #fff;
  padding: 10px;
  margin-bottom: 8px;
  border-left: solid #007bff;
}

.done {
  text-decoration: line-through;
  color: #9ca3af;
}

.delete-btn {
  background: none;
  border: none;
  color: #ef4444;
  cursor: pointer;
  font-weight: bold;
}

.delete-btn:hover {
  color: #b91c1c;
}
</style>
