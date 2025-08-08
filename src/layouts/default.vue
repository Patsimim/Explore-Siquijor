<template>
  <v-main>
    <v-app-bar :elevation="2">
      <!-- <template v-slot:prepend>
        <v-app-bar-nav-icon></v-app-bar-nav-icon>
      </template> -->

      <v-app-bar-title>{{ appName }}</v-app-bar-title>
    </v-app-bar>
    <router-view />
  </v-main>

  <AppFooter />
</template>

<script setup>
import { ref } from "vue";
const appName = ref(import.meta.env.VITE_APP_NAME);
</script>
