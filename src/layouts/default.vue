<template>
  <v-app-bar :elevation="2" color="primary">
    <v-app-bar-title>{{ appName }}</v-app-bar-title>
  </v-app-bar>

  <v-main>
    <router-view />
  </v-main>

  <AppFooter />
</template>

<script setup>
import { ref } from "vue";
const appName = ref(import.meta.env.VITE_APP_NAME);
</script>
