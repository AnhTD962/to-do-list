<template>
  <li>
    <button @click="$emit('complete')" :class="className">
      {{ task.title }}
    </button>
    <button @click="$emit('remove')"><i class="far fa-trash-alt"></i></button>
  </li>
</template>

<script>
export default {
  name: "TaskItem",
  props: ["task"],
  computed: {
    className() {
      let classes = ['toggle'];
      if (this.task.completed) {
        classes.push('toggle-completed');
      }
      return classes.join(' ');
    }
  }
};
</script>

<style scoped>
li {
  display: flex;
  align-items: center;
  padding: 15px 0;
  border-bottom: 1px solid #eee;
  gap: 10px;
}

li:last-child {
  border-bottom: none;
}

.toggle {
  flex: 1;
  background: none;
  border: none;
  text-align: left;
  padding: 10px;
  cursor: pointer;
  font-size: 16px;
  border-radius: 5px;
  transition: background 0.3s;
  display: flex;
  align-items: center;
  gap: 10px;
}

.toggle:hover {
  background: #f8f9fa;
}

.toggle-completed {
  text-decoration: line-through;
  color: #999;
}

.toggle-completed i {
  color: #28a745;
}

li button:last-child {
  background: #dc3545;
  color: white;
  border: none;
  padding: 10px 12px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

li button:last-child:hover {
  background: #c82333;
}
</style>