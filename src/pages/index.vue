<template>
  <v-carousel height="400" show-arrows="hover" cycle hide-delimiter-background>
    <v-carousel-item v-for="(slide, i) in slides" :key="i">
      <v-sheet :color="colors[i]" height="100%">
        <div class="d-flex fill-height justify-center align-center">
          <div class="text-h2">{{ slide }} Slide</div>
        </div>
      </v-sheet>
    </v-carousel-item>
  </v-carousel>

  <v-container class="full-width">
    <v-row class="mt-6 mx-auto">
      <v-col>
        <v-text-field
          placeholder="Search"
          type="text"
          variant="solo"
          prepend-inner-icon="mdi-magnify"
        ></v-text-field>
      </v-col>
    </v-row>

    <v-row>
      <v-col v-for="(event, i) in itemData.data" :key="'event-' + i">
        <item-card :item="event" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import ItemCard from "@/components/ItemCard.vue";
import itemData from "../data/itemData.json";

const colors = [
  "indigo",
  "warning",
  "pink darken-2",
  "red lighten-1",
  "deep-purple accent-4",
];
const slides = ["First", "Second", "Third", "Fourth", "Fifth"];
</script>
