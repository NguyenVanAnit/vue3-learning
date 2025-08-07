<script setup lang="ts">
import { reactive, ref } from 'vue'

defineProps<{ msg: string }>()

const obj = reactive({
  count: 2,
  user: {
    age: 30
  },
  arr: [1, 2, 3]
})

const handleIncrement = () => {
  obj.count++
  obj.user.age++
  obj.arr.push(obj.arr.length + 1)
}

</script>

<template>
  <h1>{{ msg }}</h1>

  <p>Count: {{ obj.count }}</p>
  <p>User Age: {{ obj.user.age }}</p>
  <p>Array: {{ obj.arr.join(', ') }}</p>
  <button @click="handleIncrement">Increment Count</button>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
