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
const selection = ref(0);

function showComponent(name) {
  let components = [];

  switch (props.cardType) {
    case "restaurants":
      components = ["ratings", "hours"];
      break;
    case "hotels":
      components = ["ratings"];
      break;
    case "events":
      components = ["ratings"];
      break;
    default:
      components = [];
      break;
  }

  return components.includes(name);
}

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

    <v-img
      height="250"
      src="https://cdn.vuetifyjs.com/images/cards/cooking.png"
      cover
    ></v-img>

    <v-card-item>
      <v-card-title>Cafe Badilico</v-card-title>

      <v-card-subtitle>
        <span class="me-1">Local Favorite</span>

        <v-icon color="error" icon="mdi-fire-circle" size="small"></v-icon>
      </v-card-subtitle>
    </v-card-item>

    <v-card-text>
      <v-row align="center" class="mx-0" v-if="showComponent('ratings')">
        <v-rating
          :model-value="4.5"
          color="amber"
          density="compact"
          size="small"
          half-increments
          readonly
        ></v-rating>

        <div class="text-grey ms-4">4.5 (413)</div>
      </v-row>

      <div class="my-4 text-subtitle-1">$ • Italian, Cafe | Event Date</div>

      <div>
        Small plates, salads & sandwiches - an intimate setting with 12 indoor
        seats plus patio seating.
      </div>
    </v-card-text>

    <v-divider class="mx-4 mb-1" v-if="showComponent('hours')"></v-divider>

    <v-card-title v-if="showComponent('hours')"
      >Opening & Closing Hours</v-card-title
    >

    <div class="px-4 mb-2" v-if="showComponent('hours')">
      <v-chip-group v-model="selection" selected-class="bg-green-lighten-2">
        <v-chip>5:30AM</v-chip>
        <v-chip>9:00PM</v-chip>
      </v-chip-group>
    </div>

    <!-- <v-card-actions>
      <v-btn
        color="deep-purple-lighten-2"
        text="Reserve"
        block
        border
        @click="reserve"
      ></v-btn>
    </v-card-actions> -->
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
