<template>
  <v-container fluid class="categories-page">
    <!-- Search Header -->
    <v-row class="mb-6">
      <v-col cols="12">
        <v-card class="search-header" elevation="4">
          <v-card-text class="pa-6">
            <div class="text-center mb-4">
              <h1 class="text-h3 font-weight-bold text-primary mb-2">
                Explore by Category
              </h1>
              <p class="text-h6 text-grey">
                Discover Siquijor's attractions organized by type
              </p>
            </div>

            <v-text-field
              v-model="searchQuery"
              placeholder="Search for places, restaurants, activities..."
              prepend-inner-icon="mdi-magnify"
              variant="outlined"
              density="comfortable"
              class="search-field"
              clearable
              @input="handleSearch"
              @keyup.enter="performSearch"
            >
              <template #append>
                <v-btn
                  color="primary"
                  variant="flat"
                  @click="performSearch"
                  :disabled="!searchQuery"
                >
                  Search
                </v-btn>
              </template>
            </v-text-field>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- Show Search Results if searching -->
    <div v-if="isSearching && searchResults.length > 0">
      <v-row class="mb-4">
        <v-col cols="12">
          <div class="d-flex align-center justify-space-between">
            <h2 class="text-h5 font-weight-bold text-primary">
              Search Results for "{{ searchQuery }}"
            </h2>
            <v-btn variant="text" color="primary" @click="clearSearch">
              <v-icon class="mr-2">mdi-close</v-icon>
              Clear Search
            </v-btn>
          </div>
        </v-col>
      </v-row>

      <v-row class="mb-6">
        <v-col
          v-for="result in searchResults"
          :key="'search-' + result.id"
          cols="12"
          sm="6"
          md="4"
          lg="3"
        >
          <place-card :place="result" @click="openPlace(result)" />
        </v-col>
      </v-row>

      <v-divider class="mb-6" />
    </div>

    <!-- Category View (when no specific category selected) -->
    <div v-if="!selectedCategory">
      <v-row class="mb-4">
        <v-col cols="12">
          <h2 class="text-h4 font-weight-bold text-primary mb-2">
            <v-icon class="mr-3" color="primary">mdi-view-grid</v-icon>
            Browse Categories
          </h2>
          <p class="text-h6 text-grey">Choose a category to explore</p>
        </v-col>
      </v-row>

      <v-row>
        <v-col
          v-for="(category, index) in categories"
          :key="'category-' + index"
          cols="12"
          sm="6"
          md="4"
          lg="3"
        >
          <v-card
            class="category-card"
            elevation="6"
            @click="selectCategory(category)"
          >
            <v-img :src="category.image" height="180" cover>
              <div class="category-overlay">
                <div class="category-icon">
                  {{ category.emoji }}
                </div>
                <div class="category-count">{{ category.count }} places</div>
              </div>
            </v-img>
            <v-card-text class="pa-4">
              <h3 class="text-h6 font-weight-bold mb-2">{{ category.name }}</h3>
              <p class="text-body-2 text-grey">{{ category.description }}</p>
            </v-card-text>
          </v-card>
        </v-col>
      </v-row>
    </div>

    <!-- Category Results View (when category selected) -->
    <div v-else>
      <!-- Category Header -->
      <v-row class="mb-6">
        <v-col cols="12">
          <v-card class="category-header" elevation="6">
            <v-img :src="selectedCategory.image" height="200" cover>
              <div class="category-header-overlay">
                <v-container>
                  <div class="d-flex align-items-center">
                    <v-btn
                      icon
                      variant="text"
                      color="white"
                      size="large"
                      @click="goBackToCategories"
                      class="mr-4"
                    >
                      <v-icon>mdi-arrow-left</v-icon>
                    </v-btn>
                    <div>
                      <h1 class="text-h3 font-weight-bold text-white mb-2">
                        {{ selectedCategory.name }}
                      </h1>
                      <p class="text-h6 text-white">
                        {{ filteredPlaces.length }} places found
                      </p>
                    </div>
                  </div>
                </v-container>
              </div>
            </v-img>
          </v-card>
        </v-col>
      </v-row>

      <!-- Subcategories (if available) -->
      <v-row v-if="selectedCategory.subcategories" class="mb-6">
        <v-col cols="12">
          <h3 class="text-h6 font-weight-bold text-primary mb-3">
            <v-icon class="mr-2">mdi-filter</v-icon>
            Filter by Type
          </h3>
          <v-chip-group v-model="selectedSubcategory" mandatory>
            <v-chip value="all" color="primary" variant="outlined">
              All {{ selectedCategory.name }}
            </v-chip>
            <v-chip
              v-for="sub in selectedCategory.subcategories"
              :key="sub"
              :value="sub"
              color="primary"
              variant="outlined"
            >
              {{ sub }}
            </v-chip>
          </v-chip-group>
        </v-col>
      </v-row>

      <!-- Filters & Sorting -->
      <v-row class="mb-6">
        <v-col cols="12">
          <v-card class="filters-card" elevation="2">
            <v-card-text class="pa-4">
              <v-row align="center">
                <v-col cols="12" sm="6" md="3">
                  <v-select
                    v-model="sortBy"
                    :items="sortOptions"
                    label="Sort by"
                    prepend-inner-icon="mdi-sort"
                    variant="outlined"
                    density="compact"
                    hide-details
                  />
                </v-col>
                <v-col cols="12" sm="6" md="3">
                  <v-select
                    v-model="ratingFilter"
                    :items="ratingOptions"
                    label="Rating"
                    prepend-inner-icon="mdi-star"
                    variant="outlined"
                    density="compact"
                    hide-details
                  />
                </v-col>
                <v-col cols="12" sm="6" md="3">
                  <v-select
                    v-model="priceFilter"
                    :items="priceOptions"
                    label="Price Range"
                    prepend-inner-icon="mdi-currency-php"
                    variant="outlined"
                    density="compact"
                    hide-details
                  />
                </v-col>
                <v-col cols="12" sm="6" md="3">
                  <v-select
                    v-model="distanceFilter"
                    :items="distanceOptions"
                    label="Distance"
                    prepend-inner-icon="mdi-map-marker-distance"
                    variant="outlined"
                    density="compact"
                    hide-details
                  />
                </v-col>
              </v-row>
            </v-card-text>
          </v-card>
        </v-col>
      </v-row>

      <!-- Results Grid -->
      <v-row>
        <v-col
          v-for="place in paginatedPlaces"
          :key="'place-' + place.id"
          cols="12"
          sm="6"
          md="4"
          lg="3"
        >
          <place-card :place="place" @click="openPlace(place)" />
        </v-col>
      </v-row>

      <!-- No Results -->
      <v-row v-if="filteredPlaces.length === 0">
        <v-col cols="12" class="text-center py-8">
          <v-icon size="80" color="grey-lighten-2">mdi-map-search</v-icon>
          <h3 class="text-h5 text-grey mt-4 mb-2">No places found</h3>
          <p class="text-body-1 text-grey">
            Try adjusting your filters or search for something else.
          </p>
        </v-col>
      </v-row>

      <!-- Pagination -->
      <v-row v-if="filteredPlaces.length > placesPerPage" class="mt-6">
        <v-col cols="12" class="d-flex justify-center">
          <v-pagination
            v-model="currentPage"
            :length="totalPages"
            :total-visible="5"
            color="primary"
          />
        </v-col>
      </v-row>
    </div>

    <!-- Place Detail Dialog -->
    <v-dialog v-model="placeDialog" max-width="600px">
      <v-card v-if="selectedPlace">
        <v-img :src="selectedPlace.image" height="250" cover />
        <v-card-title class="text-primary">{{
          selectedPlace.name
        }}</v-card-title>
        <v-card-text>
          <div class="mb-3">
            <v-icon class="mr-2">mdi-map-marker</v-icon>
            {{ selectedPlace.location }}
          </div>
          <div class="mb-3">
            <v-rating
              :model-value="selectedPlace.rating"
              color="amber"
              density="compact"
              readonly
            />
            <span class="ml-2"
              >{{ selectedPlace.rating }} / 5 ({{
                selectedPlace.reviewCount
              }}
              reviews)</span
            >
          </div>
          <div class="mb-3">
            <v-icon class="mr-2">mdi-currency-php</v-icon>
            <v-chip
              size="small"
              :color="getPriceColor(selectedPlace.priceRange)"
            >
              {{ selectedPlace.priceRange }}
            </v-chip>
          </div>
          <p>{{ selectedPlace.description }}</p>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn color="grey" variant="text" @click="placeDialog = false"
            >Close</v-btn
          >
          <v-btn color="primary" variant="flat">View Full Details</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, computed, watch } from "vue";

// Component for place cards
const PlaceCard = {
  props: ["place"],
  template: `
    <v-card class="place-card" elevation="4" @click="$emit('click', place)">
      <v-img :src="place.image" height="180" cover>
        <div class="place-badge">
          <v-chip size="small" color="white" class="font-weight-bold">
            {{ place.category }}
          </v-chip>
        </div>
      </v-img>
      <v-card-text class="pa-4">
        <h4 class="text-h6 font-weight-bold mb-2">{{ place.name }}</h4>
        <div class="d-flex align-center mb-2">
          <v-icon class="mr-1" size="small">mdi-map-marker</v-icon>
          <span class="text-body-2 text-grey">{{ place.location }}</span>
        </div>
        <div class="d-flex align-center justify-space-between mb-2">
          <v-rating
            :model-value="place.rating"
            color="amber"
            density="compact"
            readonly
            size="small"
          />
          <v-chip size="small" :color="getPriceColor(place.priceRange)">
            {{ place.priceRange }}
          </v-chip>
        </div>
        <p class="text-body-2 text-grey line-clamp-2">{{ place.description }}</p>
      </v-card-text>
    </v-card>
  `,
  methods: {
    getPriceColor(price) {
      const colors = {
        Free: "green",
        Budget: "blue",
        Mid: "orange",
        Premium: "red",
      };
      return colors[price] || "grey";
    },
  },
};

// Reactive data
const searchQuery = ref("");
const isSearching = ref(false);
const selectedCategory = ref(null);
const selectedSubcategory = ref("all");
const selectedPlace = ref(null);
const placeDialog = ref(false);
const currentPage = ref(1);
const placesPerPage = 12;

// Filters
const sortBy = ref("rating");
const ratingFilter = ref("all");
const priceFilter = ref("all");
const distanceFilter = ref("all");

// Sample categories data
const categories = ref([
  {
    name: "Beaches",
    description: "Crystal clear waters and pristine white sand beaches",
    image: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=600",
    count: 12,
    subcategories: ["Swimming", "Cliff Diving", "Snorkeling", "Hidden Beaches"],
  },
  {
    name: "Waterfalls",
    description: "Magnificent cascading waterfalls and natural pools",
    image: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=600",
    count: 8,
    subcategories: ["Swimming", "Photography", "Trekking", "Natural Pools"],
  },
  {
    name: "Restaurants & Cafés",
    description: "Local delicacies and international cuisine",
    image: "https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=600",
    count: 25,
    subcategories: [
      "Filipino Food",
      "Seafood",
      "Vegan",
      "International",
      "Coffee Shops",
    ],
  },
  {
    name: "Hotels & Resorts",
    description: "Comfortable accommodations from budget to luxury",
    image: "https://images.unsplash.com/photo-1566073771259-6a8506099945?w=600",
    count: 18,
    subcategories: ["Budget", "Mid-range", "Luxury", "Beachfront", "Boutique"],
  },
  {
    name: "Caves",
    description: "Mysterious underground formations and cave systems",
    image: "https://images.unsplash.com/photo-1551698618-1dfe5d97d256?w=600",
    count: 6,
    subcategories: [
      "Spelunking",
      "Underground Lakes",
      "Rock Formations",
      "Adventure",
    ],
  },
  {
    name: "Historical & Cultural Sites",
    description: "Rich heritage and cultural landmarks",
    image: "https://images.unsplash.com/photo-1518684079-3c830dcef090?w=600",
    count: 15,
    subcategories: ["Churches", "Museums", "Heritage Houses", "Monuments"],
  },
  {
    name: "Viewpoints / Sunset Spots",
    description: "Breathtaking panoramic views and sunset locations",
    image: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=600",
    count: 10,
    subcategories: [
      "Mountain Views",
      "Ocean Views",
      "Sunset Points",
      "Lookouts",
    ],
  },
]);

// Sample places data
const allPlaces = ref([
  {
    id: 1,
    name: "Salagdoong Beach",
    category: "Beaches",
    subcategory: "Cliff Diving",
    location: "Maria, Siquijor",
    image: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=400",
    rating: 4.8,
    reviewCount: 156,
    priceRange: "Free",
    distance: 2.5,
    description:
      "Beautiful beach with crystal clear waters and exciting cliff jumping opportunities.",
  },
  {
    id: 2,
    name: "Cambugahay Falls",
    category: "Waterfalls",
    subcategory: "Swimming",
    location: "Lazi, Siquijor",
    image: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=400",
    rating: 4.9,
    reviewCount: 203,
    priceRange: "Budget",
    distance: 5.2,
    description:
      "Multi-tiered turquoise waterfalls perfect for swimming and rope swinging.",
  },
  {
    id: 3,
    name: "Coco Grove Beach Resort",
    category: "Hotels & Resorts",
    subcategory: "Beachfront",
    location: "San Juan, Siquijor",
    image: "https://images.unsplash.com/photo-1566073771259-6a8506099945?w=400",
    rating: 4.6,
    reviewCount: 89,
    priceRange: "Premium",
    distance: 3.8,
    description:
      "Luxury beachfront resort with world-class amenities and stunning ocean views.",
  },
  {
    id: 4,
    name: "Laki Beach",
    category: "Beaches",
    subcategory: "Hidden Beaches",
    location: "San Juan, Siquijor",
    image: "https://images.unsplash.com/photo-1559827260-dc66d52bef19?w=400",
    rating: 4.7,
    reviewCount: 67,
    priceRange: "Free",
    distance: 4.1,
    description:
      "Secluded white sand beach with minimal crowds and pristine waters.",
  },
  {
    id: 5,
    name: "Baha Bar",
    category: "Restaurants & Cafés",
    subcategory: "Seafood",
    location: "Siquijor, Siquijor",
    image: "https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=400",
    rating: 4.5,
    reviewCount: 112,
    priceRange: "Mid",
    distance: 1.2,
    description:
      "Oceanfront restaurant serving fresh seafood and local specialties.",
  },
  {
    id: 6,
    name: "Cantabon Cave",
    category: "Caves",
    subcategory: "Underground Lakes",
    location: "Siquijor, Siquijor",
    image: "https://images.unsplash.com/photo-1551698618-1dfe5d97d256?w=400",
    rating: 4.3,
    reviewCount: 78,
    priceRange: "Budget",
    distance: 6.5,
    description:
      "Underground cave system with stunning stalactite and stalagmite formations.",
  },
]);

// Filter options
const sortOptions = [
  { title: "Highest Rated", value: "rating" },
  { title: "Most Reviews", value: "reviews" },
  { title: "Nearest", value: "distance" },
  { title: "Name A-Z", value: "name" },
];

const ratingOptions = [
  { title: "All Ratings", value: "all" },
  { title: "4+ Stars", value: "4+" },
  { title: "4.5+ Stars", value: "4.5+" },
];

const priceOptions = [
  { title: "All Prices", value: "all" },
  { title: "Free", value: "Free" },
  { title: "Budget", value: "Budget" },
  { title: "Mid-range", value: "Mid" },
  { title: "Premium", value: "Premium" },
];

const distanceOptions = [
  { title: "Any Distance", value: "all" },
  { title: "Within 2km", value: "2km" },
  { title: "Within 5km", value: "5km" },
  { title: "Within 10km", value: "10km" },
];

// Computed properties
const searchResults = computed(() => {
  if (!searchQuery.value) return [];
  return allPlaces.value.filter(
    (place) =>
      place.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      place.category.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      place.location.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});

const filteredPlaces = computed(() => {
  if (!selectedCategory.value) return [];

  let places = allPlaces.value.filter(
    (place) => place.category === selectedCategory.value.name
  );

  // Apply subcategory filter
  if (selectedSubcategory.value !== "all") {
    places = places.filter(
      (place) => place.subcategory === selectedSubcategory.value
    );
  }

  // Apply rating filter
  if (ratingFilter.value !== "all") {
    const minRating = parseFloat(ratingFilter.value.replace("+", ""));
    places = places.filter((place) => place.rating >= minRating);
  }

  // Apply price filter
  if (priceFilter.value !== "all") {
    places = places.filter((place) => place.priceRange === priceFilter.value);
  }

  // Apply distance filter
  if (distanceFilter.value !== "all") {
    const maxDistance = parseFloat(distanceFilter.value.replace("km", ""));
    places = places.filter((place) => place.distance <= maxDistance);
  }

  // Apply sorting
  switch (sortBy.value) {
    case "rating":
      places.sort((a, b) => b.rating - a.rating);
      break;
    case "reviews":
      places.sort((a, b) => b.reviewCount - a.reviewCount);
      break;
    case "distance":
      places.sort((a, b) => a.distance - b.distance);
      break;
    case "name":
      places.sort((a, b) => a.name.localeCompare(b.name));
      break;
  }

  return places;
});

const totalPages = computed(() => {
  return Math.ceil(filteredPlaces.value.length / placesPerPage);
});

const paginatedPlaces = computed(() => {
  const start = (currentPage.value - 1) * placesPerPage;
  const end = start + placesPerPage;
  return filteredPlaces.value.slice(start, end);
});

// Methods
const selectCategory = (category) => {
  selectedCategory.value = category;
  selectedSubcategory.value = "all";
  currentPage.value = 1;
};

const goBackToCategories = () => {
  selectedCategory.value = null;
  selectedSubcategory.value = "all";
  currentPage.value = 1;
};

const openPlace = (place) => {
  selectedPlace.value = place;
  placeDialog.value = true;
};

const handleSearch = () => {
  isSearching.value = searchQuery.value.length > 0;
};

const performSearch = () => {
  if (searchQuery.value.trim()) {
    isSearching.value = true;
  }
};

const clearSearch = () => {
  searchQuery.value = "";
  isSearching.value = false;
};

const getPriceColor = (price) => {
  const colors = {
    Free: "green",
    Budget: "blue",
    Mid: "orange",
    Premium: "red",
  };
  return colors[price] || "grey";
};

// Watch for filter changes to reset pagination
watch([ratingFilter, priceFilter, distanceFilter, selectedSubcategory], () => {
  currentPage.value = 1;
});
</script>

<style scoped>
.categories-page {
  min-height: 100vh;
  padding-top: 20px;
}

.search-header {
  border-radius: 16px;
  background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
}

.search-field {
  max-width: 600px;
  margin: 0 auto;
}

.category-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
  position: relative;
}

.category-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.category-overlay {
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
  justify-content: space-between;
  align-items: center;
  padding: 20px;
}

.category-icon {
  font-size: 4rem;
  filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.3));
}

.category-count {
  background: rgba(255, 255, 255, 0.9);
  color: #333;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
}

.category-header {
  border-radius: 16px;
  position: relative;
  overflow: hidden;
}

.category-header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(0, 0, 0, 0.6) 0%,
    rgba(0, 0, 0, 0.3) 100%
  );
  display: flex;
  align-items: center;
}

.category-emoji {
  font-size: 3rem;
  filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.3));
}

.filters-card {
  border-radius: 12px;
}

.place-card {
  transition: all 0.3s ease;
  cursor: pointer;
  border-radius: 12px;
  height: 100%;
}

.place-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.place-badge {
  position: absolute;
  top: 12px;
  left: 12px;
}

.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

@media (max-width: 960px) {
  .category-emoji {
    font-size: 2.5rem;
  }
}
</style>
