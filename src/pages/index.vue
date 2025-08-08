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
        ></v-text-field>
      </v-col>
    </v-row>

    <v-row>
      <v-col class="text-center">
        <hr />
        <h1>Events</h1>
        <hr />
      </v-col>
    </v-row>

    <v-row>
      <v-col v-for="(event, i) in eventsCount" :key="i">
        <item-card card-type="events" />
      </v-col>
    </v-row>

    <v-row>
      <v-col class="text-center">
        <hr />
        <h1>Hotels</h1>
        <hr />
      </v-col>
    </v-row>

    <v-row>
      <v-col v-for="(hotel, i) in hotelsCount" :key="i">
        <item-card card-type="hotels" />
      </v-col>
    </v-row>

    <v-row>
      <v-col class="text-center">
        <hr />
        <h1>Restaurants</h1>
        <hr />
      </v-col>
    </v-row>

    <v-row>
      <v-col v-for="(restaurant, i) in restaurantsCount" :key="i">
        <item-card card-type="restaurants" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
const colors = [
  "indigo",
  "warning",
  "pink darken-2",
  "red lighten-1",
  "deep-purple accent-4",
];
const slides = ["First", "Second", "Third", "Fourth", "Fifth"];

const restaurantsCount = 8;
const hotelsCount = 8;
const eventsCount = 4;
</script>
