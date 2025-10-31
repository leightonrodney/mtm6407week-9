<script setup>
import { ref, onUnmounted, onBeforeUnmount, watch } from 'vue';

const count = ref(0);

onUnmounted(() => {
  console.log("count unmounted");
});

onBeforeUnmount(() => {
  console.log("about to be unmounted");
});

watch(count, (n, o) => {
  console.log(`The old value was ${o}, your new value is ${n}`);
});
</script>

<template>
  <div>
    <p v-if="count > 0">{{ count }}</p>
    <button @click="count++">Increment</button>
    <button @click="count--">Decrement</button>
  </div>
</template>

