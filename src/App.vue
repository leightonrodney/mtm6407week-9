<script setup>

import { ref, reactive, computed, onMounted } from 'vue';
import CountComponent from './CountComponent.vue';

const message = ref('');

const showCount = ref(true);

const power = ref(0);

const formData = reactive({
  firstName: '',
  lastName: '',
  email: ''
})

const fullName = computed(() => {
  return `${formData.firstName} ${formData.lastName}`;
});

const showMessage = (e) => {
  e.preventDefault();
  message.value = 'Welcome back guys! :)'
}

const saveDocument = (e) => {
  console.log(e)
  if ((e.metaKey || e.ctrlKey) && e.key === "s") {
    e.preventDefault();
    console.log("Document saved!");
  }
}

const controlPower = (e) => {
  e.preventDefault();
  if (e.keyCode == 38) {
    console.log("Up arrow is pressed.")
    power.value += 1;
  } else if ( e.keyCode == 40) {
    power.value -= 1;
    console.log("down arrow is pressed.")
  }
  
}

const sendForm = (e) => {
  e.preventDefault();
  const firstName = formData.firstName;
  const lastName = formData.lastName;
  const email = formData.email;
  formData.firstName = '';
  formData.lastName = '';
  formData.email = '';
}

onMounted(() => {
  alert("Welcome back, user!")
})

</script>

<template>
  <div>
    <button @click="showCount = !showCount">
      {{ showCount ? 'Hide' : 'Show' }} Count
    </button>
    <CountComponent v-if="showCount" />
  </div>


  <div>
    <h2>{{ message }}</h2>
    <button @click="showMessage">Show message</button>
  </div>



  <div>
    <textarea @keydown="saveDocument" class="editor"></textarea>
  </div>



  <div>
    <input class="power-level" @keyup="controlPower" :value="power" />
  </div>



  <form @submit="sendForm">
    <input type="text" v-model="formData.firstName" placeholder="Enter your first name" />
    <input type="text" v-model="formData.lastName" placeholder="Enter your last name" />
    <input type="email" v-model="formData.email" placeholder="Enter your email address" />
    <button type="submit" @click="sendForm">Send</button>
  </form>


</template>

<style scoped>

button {
  font-size: 35px;
}

form button {
  font-size: 18px;
}

.editor {
  width: 1170px;
  height: 500px;
  margin: 20px;
  font-size: 24px;
}

.power-level {
  display: block;
  font-weight: bold;
  font-size: 60px;
  width: 100%;
  height: 500px;
}

</style>
