<script setup lang="ts">
import { ref } from 'vue'
import ShitComponent from './shitcomponent.vue'
import green_shade from '../App.vue'
  const message = 'Welcome to my app ✨'
  const viewers = ref(0)

</script>
<template>
    <p id="sof_title" style="display: grid; place-items: center;">Software & Hardware Developer 💻</p>
    <br id="brbr" style="display: none;">
    <p id="welcome-message" style="display: grid; place-items: center;">{{ message }}</p>
    <a id="support-button" href="https://www.buymeacoffee.com/jonahmarw" target="_blank">
        <button>Support my work or place a gig </button>
    </a>
    <p id="corner-p">{{ viewers }} are currently watching.. 👀</p>
</template>