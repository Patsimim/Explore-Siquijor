<script setup>
defineProps({
  user: {
    type: Object,
    default: () => {},
  },
});
</script>

<template>
  <div>
    <v-card
      class="mx-auto"
      prepend-icon="mdi-account"
      :subtitle="user.email"
      :title="user.name"
    >
      <v-card-text>{{ user.comment }}</v-card-text>
    </v-card>
  </div>
</template>

<style scoped></style>
