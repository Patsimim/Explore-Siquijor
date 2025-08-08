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
            <v-img :src="item.img_banner" height="400" cover>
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
                    {{ item.rating }} / 5 ({{ item.review_count }} reviews)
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
              <p class="text-body-1 ml-8">{{ item.long_description }}</p>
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
                  v-for="amenity in item.amenities"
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
                Based on {{ item.review_count }} customer reviews
              </p>
            </v-card-text>

            <v-card-text>
              <user-review-card
                v-for="(user, i) in item.reviews"
                :key="'user-' + i"
                :user="user"
                class="mt-2"
              />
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
                :src="item.map"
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
import { useRouter, useRoute } from "vue-router";
import itemData from "../../data/itemData.json";
import UserReviewCard from "@/components/UserReviewCard.vue";

const router = useRouter();
const route = useRoute();

const item = itemData.data.find((item) => item.id == route.params.id);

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
