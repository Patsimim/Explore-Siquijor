<template>
  <v-container fluid class="explore-page">
    <!-- Hero / Spotlight Section -->
    <v-row class="mb-8">
      <v-col cols="12">
        <v-card class="hero-card" elevation="12">
          <v-img
            src="https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1200&h=600&fit=crop"
            height="500"
            cover
            class="hero-image"
          >
            <div class="hero-overlay">
              <v-container>
                <v-row align="center" justify="center" class="fill-height">
                  <v-col cols="12" md="8" class="text-center">
                    <h1 class="display-1 font-weight-bold text-white mb-4">
                      Discover Siquijor's Best Spots
                    </h1>
                    <p class="text-h6 text-white mb-6 text-center">
                      Uncover the mystical island's hidden treasures and popular
                      destinations
                    </p>
                    <v-btn
                      size="x-large"
                      color="primary"
                      class="mr-4 mb-2"
                      prepend-icon="mdi-compass"
                      @click="scrollToTrending"
                    >
                      Start Exploring
                    </v-btn>
                    <v-btn
                      size="x-large"
                      variant="outlined"
                      color="white"
                      class="mb-2"
                      prepend-icon="mdi-map"
                    >
                      Plan Your Trip
                    </v-btn>
                  </v-col>
                </v-row>
              </v-container>

              <!-- Featured Destination Badge -->
              <v-card class="featured-badge" elevation="8">
                <v-card-text class="pa-4">
                  <div class="d-flex align-center">
                    <v-icon color="amber" class="mr-2">mdi-star</v-icon>
                    <span class="text-caption text-grey"
                      >FEATURED THIS WEEK</span
                    >
                  </div>
                  <h3 class="text-h6 font-weight-bold mt-1">
                    Cambugahay Falls
                  </h3>
                  <p class="text-body-2 mb-2">
                    Multi-tiered turquoise waterfalls perfect for swimming
                  </p>
                  <v-btn size="small" color="primary" variant="text">
                    Learn More
                    <v-icon size="small" class="ml-1">mdi-arrow-right</v-icon>
                  </v-btn>
                </v-card-text>
              </v-card>
            </div>
          </v-img>
        </v-card>
      </v-col>
    </v-row>

    <!-- Trending Now / Popular Spots -->
    <v-row class="mb-8" ref="trendingSection">
      <v-col cols="12">
        <div class="d-flex align-center justify-space-between mb-6">
          <div>
            <h2 class="text-h4 font-weight-bold text-primary mb-2">
              <v-icon class="mr-3" color="primary">mdi-trending-up</v-icon>
              Trending Now
            </h2>
            <p class="text-h6 text-grey">Most visited spots this month</p>
          </div>
          <v-btn variant="outlined" color="primary">View All</v-btn>
        </div>

        <v-row>
          <v-col
            v-for="(spot, index) in trendingSpots"
            :key="'trending-' + index"
            cols="12"
            sm="6"
            md="4"
            lg="2.4"
          >
            <v-card class="trending-card" elevation="4" @click="openSpot(spot)">
              <v-img :src="spot.image" height="200" cover>
                <div class="trending-badge">
                  <v-chip color="error" size="small" class="font-weight-bold">
                    #{{ index + 1 }}
                  </v-chip>
                </div>
              </v-img>
              <v-card-text class="pb-2">
                <h4 class="text-h6 font-weight-bold mb-1">{{ spot.name }}</h4>
                <p class="text-body-2 text-grey mb-2">{{ spot.location }}</p>
                <div class="d-flex align-center justify-space-between">
                  <v-rating
                    :model-value="spot.rating"
                    color="amber"
                    density="compact"
                    readonly
                    size="small"
                  />
                  <span class="text-body-2 text-grey"
                    >{{ spot.visits }}k visits</span
                  >
                </div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>

    <!-- Hidden Gems -->
    <v-row class="mb-8">
      <v-col cols="12">
        <div class="d-flex align-center mb-6">
          <v-icon class="mr-3" color="primary" size="large"
            >mdi-treasure-chest</v-icon
          >
          <div>
            <h2 class="text-h4 font-weight-bold text-primary mb-1">
              Hidden Gems
            </h2>
            <p class="text-h6 text-grey">Secret spots only locals know</p>
          </div>
        </div>

        <v-row>
          <v-col
            v-for="(gem, index) in hiddenGems"
            :key="'gem-' + index"
            cols="12"
            md="6"
          >
            <v-card class="gem-card" elevation="6" @click="openSpot(gem)">
              <div class="d-flex">
                <v-img :src="gem.image" width="200" height="150" cover />
                <div class="flex-grow-1 pa-4">
                  <div class="d-flex align-center mb-2">
                    <v-icon color="amber" size="small" class="mr-1"
                      >mdi-diamond-stone</v-icon
                    >
                    <span class="text-caption text-grey font-weight-bold"
                      >HIDDEN GEM</span
                    >
                  </div>
                  <h4 class="text-h5 font-weight-bold mb-2">{{ gem.name }}</h4>
                  <p class="text-body-1 text-grey mb-3">
                    {{ gem.description }}
                  </p>
                  <div class="d-flex align-center">
                    <v-rating
                      :model-value="gem.rating"
                      color="amber"
                      density="compact"
                      readonly
                      size="small"
                    />
                    <span class="text-body-2 text-grey ml-2">{{
                      gem.rating
                    }}</span>
                  </div>
                </div>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>

    <!-- Curated Collections / Themes -->
    <v-row class="mb-8">
      <v-col cols="12">
        <div class="d-flex align-center mb-6">
          <v-icon class="mr-3" color="primary" size="large"
            >mdi-playlist-music</v-icon
          >
          <div>
            <h2 class="text-h4 font-weight-bold text-primary mb-1">
              Curated Collections
            </h2>
            <p class="text-h6 text-grey">
              Themed travel playlists for your adventure
            </p>
          </div>
        </div>

        <v-row>
          <v-col
            v-for="(collection, index) in collections"
            :key="'collection-' + index"
            cols="12"
            sm="6"
            md="3"
          >
            <v-card
              class="collection-card"
              elevation="6"
              @click="openCollection(collection)"
            >
              <v-img :src="collection.image" height="180" cover>
                <div class="collection-overlay">
                  <div class="collection-icon">
                    {{ collection.emoji }}
                  </div>
                </div>
              </v-img>
              <v-card-text class="pa-4">
                <h4 class="text-h6 font-weight-bold mb-2">
                  {{ collection.title }}
                </h4>
                <p class="text-body-2 text-grey mb-3">
                  {{ collection.description }}
                </p>
                <v-chip size="small" color="primary" variant="outlined">
                  {{ collection.count }} spots
                </v-chip>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>

    <!-- Top Reviews This Week -->
    <v-row class="mb-8">
      <v-col cols="12">
        <div class="d-flex align-center mb-6">
          <v-icon class="mr-3" color="primary" size="large"
            >mdi-comment-text</v-icon
          >
          <div>
            <h2 class="text-h4 font-weight-bold text-primary mb-1">
              Top Reviews This Week
            </h2>
            <p class="text-h6 text-grey">Fresh community insights and photos</p>
          </div>
        </div>

        <v-row>
          <v-col
            v-for="(review, index) in topReviews"
            :key="'review-' + index"
            cols="12"
            md="4"
          >
            <v-card class="review-card" elevation="4">
              <v-img :src="review.photo" height="200" cover />
              <v-card-text class="pa-4">
                <div class="d-flex align-center mb-3">
                  <v-avatar size="40" class="mr-3">
                    <v-img :src="review.userAvatar" />
                  </v-avatar>
                  <div class="flex-grow-1">
                    <h5 class="text-subtitle-1 font-weight-bold">
                      {{ review.userName }}
                    </h5>
                    <p class="text-caption text-grey mb-1">
                      {{ review.spotName }}
                    </p>
                    <v-rating
                      :model-value="review.rating"
                      color="amber"
                      density="compact"
                      readonly
                      size="small"
                    />
                  </div>
                </div>
                <p class="text-body-2 font-italic">"{{ review.comment }}"</p>
                <p class="text-caption text-grey mt-2">{{ review.date }}</p>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>

    <!-- Plan Your Trip (Mini Itinerary Teaser) -->
    <v-row class="mb-8">
      <v-col cols="12">
        <v-card class="itinerary-section" color="primary" elevation="8">
          <v-card-text class="pa-8">
            <v-row align="center">
              <v-col cols="12" md="6">
                <div class="d-flex align-center mb-4">
                  <v-icon class="mr-3" color="white" size="large"
                    >mdi-map-outline</v-icon
                  >
                  <h2 class="text-h4 font-weight-bold text-white">
                    Plan Your Perfect Trip
                  </h2>
                </div>
                <p class="text-h6 text-white mb-6">
                  Ready-made itineraries crafted by local experts
                </p>
                <v-btn
                  size="large"
                  color="white"
                  class="mr-4 mb-2"
                  prepend-icon="mdi-route"
                >
                  Create Custom Route
                </v-btn>
              </v-col>
              <v-col cols="12" md="6">
                <v-row>
                  <v-col
                    v-for="(itinerary, index) in sampleItineraries"
                    :key="'itinerary-' + index"
                    cols="12"
                    sm="6"
                  >
                    <v-card
                      class="itinerary-card"
                      elevation="4"
                      @click="openItinerary(itinerary)"
                    >
                      <v-card-text class="pa-4">
                        <div class="d-flex align-center mb-2">
                          <v-icon :color="itinerary.color" class="mr-2">{{
                            itinerary.icon
                          }}</v-icon>
                          <h4 class="text-h6 font-weight-bold">
                            {{ itinerary.title }}
                          </h4>
                        </div>
                        <p class="text-body-2 text-grey mb-3">
                          {{ itinerary.description }}
                        </p>
                        <div class="d-flex align-center justify-space-between">
                          <v-chip
                            size="small"
                            :color="itinerary.color"
                            variant="outlined"
                          >
                            {{ itinerary.duration }}
                          </v-chip>
                          <span class="text-caption text-grey"
                            >{{ itinerary.spots }} spots</span
                          >
                        </div>
                      </v-card-text>
                    </v-card>
                  </v-col>
                </v-row>
              </v-col>
            </v-row>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- Spot Detail Dialog -->
    <v-dialog v-model="spotDialog" max-width="600px">
      <v-card v-if="selectedSpot">
        <v-img :src="selectedSpot.image" height="250" cover />
        <v-card-title class="text-primary">{{
          selectedSpot.name
        }}</v-card-title>
        <v-card-text>
          <div class="mb-3">
            <v-icon class="mr-2">mdi-map-marker</v-icon>
            {{ selectedSpot.location }}
          </div>
          <div class="mb-3">
            <v-rating
              :model-value="selectedSpot.rating"
              color="amber"
              density="compact"
              readonly
            />
            <span class="ml-2">{{ selectedSpot.rating }} / 5</span>
          </div>
          <p>{{ selectedSpot.description }}</p>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn color="grey" variant="text" @click="spotDialog = false"
            >Close</v-btn
          >
          <v-btn color="primary" variant="flat">View Details</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref } from "vue";

// Reactive data
const spotDialog = ref(false);
const selectedSpot = ref(null);

// Sample data
const trendingSpots = ref([
  {
    name: "Salagdoong Beach",
    location: "Maria, Siquijor",
    image: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=400",
    rating: 4.8,
    visits: 12.3,
    description: "Crystal clear waters and cliff jumping spot",
  },
  {
    name: "Cambugahay Falls",
    location: "Lazi, Siquijor",
    image: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=400",
    rating: 4.9,
    visits: 15.7,
    description: "Multi-tiered turquoise waterfalls",
  },
  {
    name: "Cang-isok House",
    location: "Larena, Siquijor",
    image: "https://images.unsplash.com/photo-1518684079-3c830dcef090?w=400",
    rating: 4.6,
    visits: 8.9,
    description: "Historic ancestral house with Spanish architecture",
  },
  {
    name: "Paliton Beach",
    location: "San Isidro, Siquijor",
    image: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400",
    rating: 4.7,
    visits: 10.2,
    description: "White sand beach perfect for relaxation",
  },
  {
    name: "Old Enchanted Balete Tree",
    location: "Lazi, Siquijor",
    image: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=400",
    rating: 4.5,
    visits: 7.8,
    description: "400-year-old tree with fish spa",
  },
]);

const hiddenGems = ref([
  {
    name: "Kagusuan Beach",
    description:
      "Pristine white sand beach with minimal crowds and crystal clear waters perfect for swimming and snorkeling.",
    image: "https://images.unsplash.com/photo-1559827260-dc66d52bef19?w=400",
    rating: 4.9,
  },
  {
    name: "Tubod Marine Sanctuary",
    description:
      "Protected coral reef area with diverse marine life, ideal for underwater photography and diving.",
    image: "https://images.unsplash.com/photo-1583212292454-1fe6229603b7?w=400",
    rating: 4.8,
  },
  {
    name: "Guiwanon Spring Park",
    description:
      "Natural spring with cool, refreshing waters surrounded by lush tropical vegetation.",
    image: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400",
    rating: 4.6,
  },
  {
    name: "Cantabon Cave",
    description:
      "Underground cave system with stunning rock formations and underground pools.",
    image: "https://images.unsplash.com/photo-1551698618-1dfe5d97d256?w=400",
    rating: 4.7,
  },
]);

const collections = ref([
  {
    title: "Best Sunset Spots",
    description: "Watch breathtaking sunsets at these magical locations",
    emoji: "🌅",
    image: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400",
    count: 8,
  },
  {
    title: "Motorbike Loop: 1-Day Itinerary",
    description: "Complete island tour on two wheels",
    emoji: "🛵",
    image: "https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400",
    count: 12,
  },
  {
    title: "Top Local Eats in Siquijor",
    description: "Authentic Filipino cuisine and local delicacies",
    emoji: "🍴",
    image: "https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=400",
    count: 15,
  },
  {
    title: "Adventure: Caves & Cliff Diving",
    description: "Thrill-seeking activities for adrenaline junkies",
    emoji: "🪨",
    image: "https://images.unsplash.com/photo-1551698618-1dfe5d97d256?w=400",
    count: 6,
  },
]);

const topReviews = ref([
  {
    userName: "Maria Santos",
    userAvatar:
      "https://images.unsplash.com/photo-1494790108755-2616b612b02c?w=100",
    spotName: "Cambugahay Falls",
    rating: 5,
    comment:
      "Absolutely stunning! The water is so clear and refreshing. Perfect for swimming and photography.",
    photo: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=400",
    date: "2 days ago",
  },
  {
    userName: "John Rivera",
    userAvatar:
      "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100",
    spotName: "Salagdoong Beach",
    rating: 5,
    comment:
      "Great spot for cliff jumping! The locals are very friendly and the beach is beautiful.",
    photo: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=400",
    date: "4 days ago",
  },
  {
    userName: "Lisa Chen",
    userAvatar:
      "https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=100",
    spotName: "Old Balete Tree",
    rating: 4,
    comment:
      "Unique experience! The fish spa was relaxing and the tree is truly magnificent.",
    photo: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=400",
    date: "1 week ago",
  },
]);

const sampleItineraries = ref([
  {
    title: "1 Day in Siquijor",
    description: "Essential highlights for first-time visitors",
    duration: "8 hours",
    spots: 5,
    icon: "mdi-clock-outline",
    color: "orange",
  },
  {
    title: "3-Day Relax & Explore",
    description: "Perfect balance of adventure and relaxation",
    duration: "3 days",
    spots: 15,
    icon: "mdi-calendar",
    color: "green",
  },
  {
    title: "Beach Hopper Weekend",
    description: "Best beaches and coastal attractions",
    duration: "2 days",
    spots: 8,
    icon: "mdi-beach",
    color: "blue",
  },
  {
    title: "Mystical Siquijor Tour",
    description: "Discover the island's spiritual heritage",
    duration: "4 hours",
    spots: 6,
    icon: "mdi-star-circle",
    color: "purple",
  },
]);

// Refs for scrolling
const trendingSection = ref(null);

// Methods
const scrollToTrending = () => {
  trendingSection.value?.scrollIntoView({ behavior: "smooth" });
};

const openSpot = (spot) => {
  selectedSpot.value = spot;
  spotDialog.value = true;
};

const openCollection = (collection) => {
  console.log("Opening collection:", collection.title);
  // Navigate to collection page or show collection details
};

const openItinerary = (itinerary) => {
  console.log("Opening itinerary:", itinerary.title);
  // Navigate to itinerary page or show itinerary details
};
</script>

<style scoped>
.explore-page {
  min-height: 100vh;
  padding-top: 20px;
}

.hero-card {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(0, 0, 0, 0.4) 0%,
    rgba(0, 0, 0, 0.2) 100%
  );
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.featured-badge {
  position: absolute;
  bottom: 20px;
  right: 20px;
  max-width: 280px;
  border-radius: 12px;
}

.trending-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
}

.trending-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.trending-badge {
  position: absolute;
  top: 12px;
  left: 12px;
}

.gem-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
}

.gem-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.collection-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
  position: relative;
}

.collection-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.collection-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(0, 0, 0, 0.3) 0%,
    rgba(0, 0, 0, 0.1) 100%
  );
  display: flex;
  align-items: center;
  justify-content: center;
}

.collection-icon {
  font-size: 3rem;
  filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.3));
}

.review-card {
  transition: all 0.3s ease;
  border-radius: 12px;
}

.review-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.itinerary-section {
  border-radius: 16px;
  background: linear-gradient(135deg, #1976d2 0%, #1565c0 100%);
}

.itinerary-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
}

.itinerary-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

@media (max-width: 960px) {
  .featured-badge {
    position: static;
    margin-top: 20px;
    max-width: 100%;
  }

  .hero-overlay {
    padding: 20px;
  }
}

@media (max-width: 600px) {
  .gem-card .d-flex {
    flex-direction: column;
  }

  .gem-card .v-img {
    width: 100% !important;
    height: 200px;
  }
}
</style>
