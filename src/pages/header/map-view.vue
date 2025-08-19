<template>
  <v-card>
    <v-card-title class="text-primary justify-center">
      Explore Siquijor Destination
    </v-card-title>
    <v-container fluid>
      <div id="map" style="height: 800px"></div>
    </v-container>
  </v-card>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

// Fix for default markers in Leaflet
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon-2x.png",
  iconUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon.png",
  shadowUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png",
});

const map = ref(null);

// Sample spots data
const spots = ref([
  {
    name: "Cambugahay Falls",
    lat: 9.1978,
    lng: 123.5275,
  },
  {
    name: "Salagdoong Beach",
    lat: 9.1653,
    lng: 123.5736,
  },
  {
    name: "Old Enchanted Balete Tree",
    lat: 9.2089,
    lng: 123.5069,
  },
]);

onMounted(() => {
  // Create map
  map.value = L.map("map").setView([9.214, 123.51], 12);

  // Add tile layer
  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution:
      '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  }).addTo(map.value);

  // Add markers for each spot
  spots.value.forEach((spot) => {
    L.marker([spot.lat, spot.lng])
      .addTo(map.value)
      .bindPopup(`<b>${spot.name}</b>`)
      .openPopup();
  });
});

onUnmounted(() => {
  // Cleanup map when component is destroyed
  if (map.value) {
    map.value.remove();
  }
});
</script>
