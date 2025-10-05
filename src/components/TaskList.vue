<template>
  <ul class="task-list">
    <TaskItem v-for="task in tasks" :key="task.id" :task="task"
      @update-task="$emit('update-task', $event)"
      @delete-task="$emit('delete-task', $event)"
    />
  </ul>
</template>

<script>
import TaskItem from './TaskItem.vue'

export default {
  name: 'TaskList',
  components: { TaskItem },
  props: {
    tasks: Array
  },
  emits: ['update-task', 'delete-task']
}
</script>

<style scoped>
.task-list {
  list-style: none;
  padding: 0;
}

.task-list li {
  background: #fff;
  padding: 10px;
  margin-bottom: 8px;
  
}
</style>