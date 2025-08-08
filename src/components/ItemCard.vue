<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const props = defineProps({
  item: {
    type: Object,
    required: true,
  },
  cardType: {
    type: String,
    default: "event",
  },
});

const router = useRouter();
const loading = ref(false);

const viewItem = () => {
  router.push(`/item/${props.item.id}`);
};
</script>

<template>
  <v-card
    :disabled="loading"
    :loading="loading"
    class="mx-auto my-12 item-card"
    width="374"
    @click="viewItem"
    hover
  >
    <template v-slot:loader="{ isActive }">
      <v-progress-linear
        :active="isActive"
        color="deep-purple"
        height="4"
        indeterminate
      ></v-progress-linear>
    </template>

    <v-img height="250" :src="item.img_cover" cover></v-img>

    <v-card-item>
      <v-card-title>{{ item.name }}</v-card-title>

      <v-card-subtitle>
        <span class="me-1">{{ item.subtitle }}</span>

        <v-icon color="error" icon="mdi-fire-circle" size="small"></v-icon>
      </v-card-subtitle>
    </v-card-item>

    <v-card-text>
      <v-row align="center" class="mx-0">
        <v-rating
          :model-value="4.5"
          color="amber"
          density="compact"
          size="small"
          half-increments
          readonly
        ></v-rating>

        <div class="text-grey ms-4">
          {{ item.rating }} ({{ item.review_count }})
        </div>
      </v-row>

      <div class="my-4 text-subtitle-1">{{ item.subtitle2 }}</div>

      <div>
        {{ item.short_description }}
      </div>
    </v-card-text>
  </v-card>
</template>

<style scoped>
.item-card {
  cursor: pointer;
  transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
}

.item-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}
</style>
