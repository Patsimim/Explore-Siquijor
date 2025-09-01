<template>
  <v-footer color="primary" class="py-6">
    <v-container>
      <v-row>
        <v-col cols="12" md="4" class="mb-4">
          <div class="d-flex align-center mb-3">
            <v-icon icon="mdi-map-marker-star" size="28" class="mr-2"></v-icon>
            <span class="text-h6 font-weight-bold">{{ appName }}</span>
          </div>
          <p class="text-body-2 mb-3">
            Discover the mystical island of Siquijor - your guide to hidden
            beaches, enchanting waterfalls, and authentic local experiences.
          </p>
          <p class="text-body-2 mb-3">Share your experience!</p>
          <div class="d-flex">
            <v-btn
              icon
              variant="text"
              size="small"
              href="https://facebook.com/yourbrand"
              target="_blank"
              rel="noopener noreferrer"
              class="mr-2"
            >
              <v-icon>mdi-facebook</v-icon>
            </v-btn>
            <v-btn
              icon
              variant="text"
              size="small"
              href="https://instagram.com/yourbrand"
              target="_blank"
              rel="noopener noreferrer"
              class="mr-2"
            >
              <v-icon>mdi-instagram</v-icon>
            </v-btn>
            <v-btn
              icon
              variant="text"
              size="small"
              href="mailto:hello@yourbrand.com"
              class="mr-2"
            >
              <v-icon>mdi-email</v-icon>
            </v-btn>
          </div>
        </v-col>

        <v-col cols="12" md="8" class="d-md-none"> </v-col>

        <v-col cols="12" sm="6" md="2" class="mb-4 d-none d-md-block">
          <h3 class="text-subtitle-1 font-weight-bold mb-3">Explore</h3>
          <div class="d-flex flex-column">
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/')"
            >
              Home
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/explore/explore')"
            >
              All Spots
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/header/map-view')"
            >
              Map View
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/add-spot')"
            >
              Add a Spot
            </v-btn>
          </div>
        </v-col>

        <v-col cols="12" sm="6" md="2" class="mb-4 d-none d-md-block">
          <h3 class="text-subtitle-1 font-weight-bold mb-3">Categories</h3>
          <div class="d-flex flex-column">
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/category/beaches')"
            >
              Beaches
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/category/waterfalls')"
            >
              Waterfalls
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/category/restaurants')"
            >
              Restaurants
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/category/heritage')"
            >
              Heritage Sites
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/category/accommodations')"
            >
              Hotels & Resorts
            </v-btn>
          </div>
        </v-col>

        <v-col cols="12" sm="6" md="2" class="mb-4 d-none d-md-block">
          <h3 class="text-subtitle-1 font-weight-bold mb-3">Visit Siquijor</h3>
          <div class="d-flex flex-column">
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/travel-guide')"
            >
              Travel Guide
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/getting-there')"
            >
              Getting There
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/local-tips')"
            >
              Local Tips
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/weather')"
            >
              Weather Info
            </v-btn>
          </div>
        </v-col>

        <v-col cols="12" sm="6" md="2" class="mb-4 d-none d-md-block">
          <h3 class="text-subtitle-1 font-weight-bold mb-3">Support</h3>
          <div class="d-flex flex-column">
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/about')"
            >
              About Us
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/contact')"
            >
              Contact
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/faq')"
            >
              FAQ
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/privacy')"
            >
              Privacy Policy
            </v-btn>
            <v-btn
              variant="text"
              size="small"
              class="justify-start pa-0 mb-1"
              @click="navigateTo('/terms')"
            >
              Terms of Service
            </v-btn>
          </div>
        </v-col>
      </v-row>

      <v-divider class="my-4"></v-divider>
      <v-row align="center">
        <v-col cols="12" md="6">
          <p class="text-caption mb-0">
            &copy; {{ new Date().getFullYear() }} {{ appName }}. Made with ❤️
            for Siquijor Island.
          </p>
        </v-col>
        <v-col cols="12" md="6" class="text-md-right">
          <div
            class="d-flex justify-md-end justify-start align-center flex-wrap"
          >
            <v-btn
              variant="text"
              size="small"
              href="https://siquijorprovince.com/"
              target="_blank"
              rel="noopener noreferrer"
              class="text-caption"
            >
              Official Siquijor Tourism
            </v-btn>
          </div>
        </v-col>
      </v-row>
    </v-container>
  </v-footer>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();
const appName = ref(import.meta.env.VITE_APP_NAME);

const navigateTo = (path) => {
  router.push(path);
};
</script>

<style scoped>
.v-btn--variant-text {
  color: rgba(255, 255, 255, 0.8) !important;
}

.v-btn--variant-text:hover {
  color: rgba(255, 255, 255, 1) !important;
  background-color: rgba(255, 255, 255, 0.1) !important;
}

.mobile-nav-sections {
  max-width: 100%;
}

.v-chip {
  color: rgba(255, 255, 255, 0.8) !important;
  border-color: rgba(255, 255, 255, 0.3) !important;
}

.v-chip:hover {
  background-color: rgba(255, 255, 255, 0.1) !important;
  color: rgba(255, 255, 255, 1) !important;
}

@media (max-width: 959px) {
  .mobile-nav-sections {
    padding: 0;
  }
}
</style>
