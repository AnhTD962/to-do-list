<template>
  <div class="container">
    <div class="task">
      <!-- title -->
      <div class="title">
        <h1>To Do List</h1>
      </div>
      <!-- form -->
      <div class="form">
        <input
            type="text"
            placeholder="New Task"
            v-model="newTask"
            @keyup.enter="addTask"
        />
        <button @click="addTask"><i class="fas fa-plus"></i></button>
      </div>
      <!-- task lists -->
      <div class="taskItems">
        <ul>
          <task-item
              v-bind:task="task"
              v-for="(task, index) in tasks"
              :key="task.id"
              @remove="removeTask(index)"
              @complete="completeTask(task)"
          ></task-item>
        </ul>
      </div>
      <!-- buttons -->
      <div class="clearBtns">
        <button @click="clearCompleted">Clear completed</button>
        <button @click="clearAll">Clear all</button>
      </div>
      <!-- pending task -->
      <div class="pendingTasks">
        <span>Pending Tasks: {{ incomplete }}</span>
      </div>
    </div>
  </div>
</template>

<script>
import TaskItem from "./Task-item.vue";

export default {
  name: "Task",
  props: ['tasks'],
  components: {
    TaskItem,
  },
  data() {
    return {
      newTask: "",
    };
  },
  computed: {
    incomplete() {
      return this.tasks.filter(this.inProgress).length;
    },
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        this.$emit('add-task', {
          id: Date.now(),
          title: this.newTask,
          completed: false,
        });
        this.newTask = "";
      }
    },
    inProgress(task) {
      return !this.isCompleted(task);
    },
    isCompleted(task) {
      return task.completed;
    },
    clearCompleted() {
      this.$emit('clear-completed');
    },
    clearAll() {
      this.$emit('clear-all');
    },
    completeTask(task) {
      this.$emit('complete-task', task);
    },
    removeTask(index) {
      this.$emit('remove-task', index);
    },
  },
};
</script>

<style scoped>
.task {
  padding: 30px;
}

.title h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 2rem;
  font-weight: 300;
}

.form {
  display: flex;
  margin-bottom: 30px;
  gap: 10px;
}

.form input {
  flex: 1;
  padding: 12px 15px;
  border: 2px solid #eee;
  border-radius: 5px;
  font-size: 16px;
  outline: none;
  transition: border-color 0.3s;
}

.form input:focus {
  border-color: #667eea;
}

.form button {
  padding: 12px 20px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  transition: background 0.3s;
}

.form button:hover {
  background: #5a6fd8;
}

.taskItems ul {
  list-style: none;
  margin-bottom: 20px;
}

.clearBtns {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.clearBtns button {
  flex: 1;
  padding: 10px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.3s;
}

.clearBtns button:first-child {
  background: #ffc107;
  color: #212529;
}

.clearBtns button:first-child:hover {
  background: #e0a800;
}

.clearBtns button:last-child {
  background: #dc3545;
  color: white;
}

.clearBtns button:last-child:hover {
  background: #c82333;
}

.pendingTasks {
  text-align: center;
  color: #666;
  font-size: 14px;
  padding: 10px;
  background: #f8f9fa;
  border-radius: 5px;
}
</style>