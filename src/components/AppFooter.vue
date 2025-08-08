<template>
  <v-footer height="40" app>
    <a
      class="d-inline-block mx-2 social-link"
      rel="noopener noreferrer"
      target="_blank"
    >
      <span class="d-none d-sm-inline-block">{{ appName }}</span>
    </a>

    <div
      class="text-caption text-disabled"
      style="position: absolute; right: 16px"
    >
      &copy; 2016-{{ new Date().getFullYear() }}
      <span class="d-none d-sm-inline-block">{{ appName }}</span>
    </div>
  </v-footer>
</template>

<script setup>
import { ref } from "vue";

const appName = ref(import.meta.env.VITE_APP_NAME);
</script>

<style scoped lang="sass">
.social-link :deep(.v-icon)
  color: rgba(var(--v-theme-on-background), var(--v-disabled-opacity))
  text-decoration: none
  transition: .2s ease-in-out

  &:hover
    color: rgba(25, 118, 210, 1)
</style>
