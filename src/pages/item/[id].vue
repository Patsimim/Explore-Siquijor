<template>
  <v-container fluid class="item-view">
    <v-row>
      <v-col cols="12">
        <v-btn
          variant="text"
          prepend-icon="mdi-arrow-left"
          @click="goBack"
          color="primary"
          class="mb-4"
        >
          Back to List
        </v-btn>
      </v-col>
    </v-row>

    <div v-if="item">
      <!-- Hero Image Section -->
      <v-row>
        <v-col cols="12">
          <v-card class="item-hero" elevation="8">
            <v-img :src="item.image" height="400" cover>
              <div class="hero-overlay">
                <v-card-title class="text-h3 text-white font-weight-bold">
                  {{ item.name }}
                </v-card-title>
                <v-card-subtitle class="text-h6 text-white mb-2">
                  {{ item.subtitle }}
                </v-card-subtitle>
                <div class="d-flex align-center mt-2">
                  <v-rating
                    :model-value="item.rating"
                    color="amber"
                    density="compact"
                    readonly
                  />
                  <span class="text-white ml-2 text-h6">
                    {{ item.rating }} / 5 ({{ item.reviewCount }} reviews)
                  </span>
                </div>
              </div>
            </v-img>
          </v-card>
        </v-col>
      </v-row>

      <v-row class="mt-6">
        <!-- Left Content -->
        <v-col cols="12" md="8">
          <v-card class="mb-4" elevation="2">
            <v-card-title class="text-primary">
              <v-icon class="mr-2">mdi-information</v-icon>
              Information
            </v-card-title>
            <v-card-text>
              <div class="mb-3">
                <v-icon class="mr-2">mdi-tag</v-icon>
                <strong>Category:</strong> {{ item.category }}
              </div>
              <div class="mb-3">
                <v-icon class="mr-2">mdi-map-marker</v-icon>
                <strong>Location:</strong> {{ item.location }}
              </div>
              <div class="mb-3">
                <v-icon class="mr-2">mdi-text</v-icon>
                <strong>Description:</strong>
              </div>
              <p class="text-body-1 ml-8">{{ item.description }}</p>
            </v-card-text>
          </v-card>

          <v-card class="mb-4" elevation="2">
            <v-card-title class="text-primary">
              <v-icon class="mr-2">mdi-star</v-icon>
              Features & Amenities
            </v-card-title>
            <v-card-text>
              <v-chip-group>
                <v-chip
                  v-for="amenity in amenities"
                  :key="amenity"
                  color="primary"
                  variant="outlined"
                  class="ma-1"
                >
                  {{ amenity }}
                </v-chip>
              </v-chip-group>
            </v-card-text>
          </v-card>

          <v-card class="mb-4" elevation="2">
            <v-card-title class="text-primary">
              <v-icon class="mr-2">mdi-comment-text</v-icon>
              Customer Reviews
            </v-card-title>
            <v-card-text>
              <div class="d-flex align-center mb-3">
                <v-rating
                  :model-value="item.rating"
                  color="amber"
                  density="comfortable"
                  readonly
                />
                <span class="ml-3 text-h6">{{ item.rating }} out of 5</span>
              </div>
              <p class="text-body-2">
                Based on {{ item.reviewCount }} customer reviews
              </p>
            </v-card-text>
          </v-card>
        </v-col>

        <v-col cols="12" md="4">
          <v-card elevation="2" class="sticky-card">
            <v-card-title class="text-primary">
              <v-icon class="mr-2">mdi-map</v-icon>
              Location Map
            </v-card-title>
            <v-card-text>
              <iframe
                :src="googleMapEmbedUrl"
                width="100%"
                height="400"
                style="border: 0; border-radius: 12px"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </v-card-text>
          </v-card>
        </v-col>
      </v-row>
    </div>
  </v-container>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();

// sample data
const item = ref({
  name: "Sample Item",
  subtitle: "Subtitle Example",
  image:
    "https://lh3.googleusercontent.com/gps-cs-s/AC9h4npMw3r5WMnT5YaSCatIfbVxP1UUZDhpel9R6Ie7gv2oFYVkAE3XjjcGgtjG58IrNfjsnBOkcp20iEOIKZxC_o3nRgj0SiJVShy0-T5H6PHdD0hUoi8ebwQMl7nr9PmmURKxYp0oDA=s1360-w1360-h1020-rw",
  rating: 5,
  reviewCount: 69,
  category: "Category Example",
  location: "SM City Cebu, Cebu City, Philippines",
  description: "This is a sample description for preview purposes.",
});

const amenities = ["Free WiFi", "Parking Available", "Customer Service"];

const googleMapEmbedUrl =
  "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3926.6155228116496!2d123.91961417504669!3d10.312268789867021!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x33a9992e8a4f9fd5%3A0x6c64e7cce38afcb4!2sSM%20City%20Cebu!5e0!3m2!1sen!2sph!4v1733736281432!5m2!1sen!2sph";

const goBack = () => {
  router.go(-1);
};
</script>

<style scoped>
.item-view {
  min-height: 100vh;
  padding-top: 20px;
}

.item-hero {
  position: relative;
  overflow: hidden;
}

.hero-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
  padding: 40px 20px 20px;
}

.sticky-card {
  position: sticky;
  top: 20px;
}

@media (max-width: 960px) {
  .sticky-card {
    position: static;
  }
}
</style>
