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
          <!-- Info + Amenities (unchanged) -->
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
            <v-card-title
              class="text-primary d-flex justify-space-between align-center"
            >
              <div>
                <v-icon class="mr-2">mdi-camera</v-icon>
                Visitor Photos
              </div>
              <v-btn
                color="primary"
                variant="outlined"
                prepend-icon="mdi-plus"
                @click="openAddPhotoDialog"
              >
                Add Photo
              </v-btn>
            </v-card-title>

            <v-card-text>
              <div v-if="visitorPhotos.length === 0" class="text-center py-8">
                <v-icon size="64" color="grey-lighten-2">mdi-camera-off</v-icon>
                <p class="text-body-1 text-grey mt-2">
                  No visitor photos yet. Be the first to share!
                </p>
              </div>

              <v-row v-else>
                <v-col
                  v-for="(photo, index) in visitorPhotos.slice(0, 3)"
                  :key="index"
                  cols="12"
                  sm="6"
                  md="4"
                  class="d-flex"
                >
                  <!-- Force equal height with d-flex -->
                  <v-card elevation="2" class="photo-card flex-grow-1">
                    <div class="fixed-photo-container">
                      <v-img
                        :src="photo.url"
                        cover
                        class="cursor-pointer"
                        @click="openPhotoDialog(photo, index)"
                      />
                    </div>
                    <v-card-text class="pb-2 flex-grow-1 d-flex flex-column">
                      <div class="d-flex align-center mb-2">
                        <v-avatar size="32" class="mr-2">
                          <v-img :src="photo.userAvatar" />
                        </v-avatar>
                        <div>
                          <div class="text-body-2 font-weight-medium">
                            {{ photo.userName }}
                          </div>
                          <div class="text-caption text-grey">
                            {{ photo.date }}
                          </div>
                        </div>
                      </div>
                      <!-- Push caption to bottom so heights match -->
                      <p v-if="photo.caption" class="text-body-2 mt-auto mb-0">
                        {{ photo.caption }}
                      </p>
                    </v-card-text>
                  </v-card>
                </v-col>
              </v-row>

              <!-- Expand/Collapse via Modal -->
              <div v-if="visitorPhotos.length > 3" class="text-center mt-4">
                <v-btn
                  variant="outlined"
                  color="primary"
                  @click="allPhotosDialog = true"
                >
                  View All ({{ visitorPhotos.length }})
                </v-btn>
              </div>
            </v-card-text>
          </v-card>

          <!-- Reviews Section (unchanged) -->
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

        <!-- Right Side -->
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

    <!-- Add Photo Dialog -->
    <v-dialog v-model="addPhotoDialog" max-width="600px">
      <v-card>
        <v-card-title class="text-primary">
          <v-icon class="mr-2">mdi-camera-plus</v-icon>
          Add Your Photo
        </v-card-title>
        <v-card-text>
          <v-form ref="photoForm" v-model="photoFormValid">
            <v-text-field
              v-model="newPhoto.userName"
              label="Your Name"
              prepend-inner-icon="mdi-account"
              :rules="[(v) => !!v || 'Name is required']"
              required
            />
            <v-text-field
              v-model="newPhoto.url"
              label="Photo URL"
              prepend-inner-icon="mdi-link"
              :rules="[
                (v) => !!v || 'Photo URL is required',
                (v) => isValidUrl(v) || 'Please enter a valid URL',
              ]"
              required
            />
            <v-text-field
              v-model="newPhoto.userAvatar"
              label="Your Avatar URL (optional)"
              prepend-inner-icon="mdi-account-circle"
            />
            <v-textarea
              v-model="newPhoto.caption"
              label="Caption (optional)"
              prepend-inner-icon="mdi-text"
              rows="3"
              no-resize
            />
          </v-form>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn color="grey" variant="text" @click="cancelAddPhoto">
            Cancel
          </v-btn>
          <v-btn
            color="primary"
            variant="flat"
            @click="addPhoto"
            :disabled="!photoFormValid"
          >
            Add Photo
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Photo View Dialog -->
    <v-dialog v-model="photoDialog" max-width="800px">
      <v-card v-if="selectedPhoto">
        <v-img :src="selectedPhoto.url" max-height="500" contain />
        <v-card-text>
          <div class="d-flex align-center mb-2">
            <v-avatar size="40" class="mr-3">
              <v-img :src="selectedPhoto.userAvatar" />
            </v-avatar>
            <div>
              <div class="text-h6">{{ selectedPhoto.userName }}</div>
              <div class="text-caption text-grey">{{ selectedPhoto.date }}</div>
            </div>
          </div>
          <p v-if="selectedPhoto.caption" class="text-body-1">
            {{ selectedPhoto.caption }}
          </p>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn color="primary" variant="text" @click="photoDialog = false">
            Close
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- All Photos Dialog -->
    <v-dialog v-model="allPhotosDialog" fullscreen>
      <v-card>
        <v-toolbar color="primary" dark>
          <v-btn icon @click="allPhotosDialog = false">
            <v-icon>mdi-close</v-icon>
          </v-btn>
          <v-toolbar-title>All Visitor Photos</v-toolbar-title>
        </v-toolbar>

        <v-container fluid>
          <v-row>
            <v-col
              v-for="(photo, index) in visitorPhotos"
              :key="'gallery-' + index"
              cols="12"
              sm="6"
              md="4"
              lg="3"
            >
              <v-card elevation="2" class="photo-card">
                <v-img
                  :src="photo.url"
                  height="200"
                  cover
                  class="cursor-pointer"
                  @click="openPhotoDialog(photo, index)"
                />
                <v-card-text>
                  <div class="d-flex align-center">
                    <v-avatar size="32" class="mr-2">
                      <v-img :src="photo.userAvatar" />
                    </v-avatar>
                    <div>
                      <div class="text-body-2 font-weight-medium">
                        {{ photo.userName }}
                      </div>
                      <div class="text-caption text-grey">
                        {{ photo.date }}
                      </div>
                    </div>
                  </div>
                  <p v-if="photo.caption" class="text-body-2 mt-2 mb-0">
                    {{ photo.caption }}
                  </p>
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </v-container>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref } from "vue";
import { useRouter, useRoute } from "vue-router";
import itemData from "../../data/itemData.json";
import UserReviewCard from "@/components/UserReviewCard.vue";

const router = useRouter();
const route = useRoute();

const item = itemData.data.find((item) => item.id == route.params.id);

// --- Photo Gallery functionality ---
const visitorPhotos = ref([
  {
    url: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400",
    userName: "John Doe",
    userAvatar:
      "https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=100",
    caption:
      "Amazing view from the top! Highly recommend visiting during sunset.",
    date: "March 15, 2024",
  },
  {
    url: "https://images.unsplash.com/photo-1501594907352-04cda38ebc29?w=400",
    userName: "Sarah Johnson",
    userAvatar:
      "https://images.unsplash.com/photo-1494790108755-2616b612b02c?w=100",
    caption: "Perfect spot for photography enthusiasts!",
    date: "March 10, 2024",
  },
  {
    url: "https://images.unsplash.com/photo-1464822759844-d150baec3e5d?w=400",
    userName: "Mike Chen",
    userAvatar:
      "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100",
    caption: "Great experience with friends and family.",
    date: "March 8, 2024",
  },
  {
    url: "https://images.unsplash.com/photo-1519817650390-64a93db511aa?w=400",
    userName: "Emily Carter",
    userAvatar:
      "https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=100",
    caption: "Such a peaceful and relaxing atmosphere.",
    date: "March 18, 2024",
  },
]);

const addPhotoDialog = ref(false);
const photoDialog = ref(false);
const allPhotosDialog = ref(false);

const selectedPhoto = ref(null);
const photoFormValid = ref(false);

const newPhoto = ref({
  userName: "",
  url: "",
  userAvatar:
    "https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=100",
  caption: "",
});

const goBack = () => {
  router.go(-1);
};

const openAddPhotoDialog = () => {
  addPhotoDialog.value = true;
};

const cancelAddPhoto = () => {
  addPhotoDialog.value = false;
  resetPhotoForm();
};

const addPhoto = () => {
  if (photoFormValid.value) {
    const photoToAdd = {
      ...newPhoto.value,
      date: new Date().toLocaleDateString("en-US", {
        year: "numeric",
        month: "long",
        day: "numeric",
      }),
      userAvatar:
        newPhoto.value.userAvatar ||
        "https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=100",
    };

    visitorPhotos.value.unshift(photoToAdd);
    addPhotoDialog.value = false;
    resetPhotoForm();
  }
};

const resetPhotoForm = () => {
  newPhoto.value = {
    userName: "",
    url: "",
    userAvatar:
      "https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=100",
    caption: "",
  };
};

const openPhotoDialog = (photo, index) => {
  selectedPhoto.value = photo;
  photoDialog.value = true;
};

const isValidUrl = (string) => {
  try {
    new URL(string);
    return true;
  } catch (_) {
    return false;
  }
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

.photo-card {
  transition: transform 0.2s ease-in-out;
}

.fixed-photo-container {
  width: 100%;
  height: 200px;
  border-radius: 8px;
  overflow: hidden;
}

.photo-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  transition: transform 0.2s ease-in-out;
}
.photo-card:hover {
  transform: translateY(-2px);
}

@media (max-width: 960px) {
  .sticky-card {
    position: static;
  }
}
</style>
