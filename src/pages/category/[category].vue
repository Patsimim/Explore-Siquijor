<template>
  <v-container fluid class="categories-page">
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

            <!-- <v-text-field
              v-model="searchQuery"
              placeholder="Search for places, restaurants, activities..."
              prepend-inner-icon="mdi-magnify"
              variant="outlined"
              density="comfortable"
              class="search-field"
              clearable
              @input="handleSearch"
              @keyup.enter="performSearch"
            > -->
            <!-- <template #append>
                <v-btn
                  color="primary"
                  variant="flat"
                  @click="performSearch"
                  :disabled="!searchQuery"
                >
                  Search
                </v-btn>
              </template>
            </v-text-field> -->
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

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

    <div v-if="isSearching && searchResults.length === 0 && searchQuery">
      <v-row class="mb-6">
        <v-col cols="12" class="text-center py-8">
          <v-icon size="80" color="grey-lighten-2">mdi-magnify</v-icon>
          <h3 class="text-h5 text-grey mt-4 mb-2">No results found</h3>
          <p class="text-body-1 text-grey">
            Try different keywords or browse categories below.
          </p>
        </v-col>
      </v-row>
    </div>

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
                <div class="category-icon"></div>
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

    <div v-else>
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
                      <div class="category-emoji mb-2"></div>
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

      <v-row v-if="paginatedPlaces.length > 0">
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

      <v-row v-if="filteredPlaces.length === 0">
        <v-col cols="12" class="text-center py-8">
          <v-icon size="80" color="grey-lighten-2">mdi-map-search</v-icon>
          <h3 class="text-h5 text-grey mt-4 mb-2">No places found</h3>
          <p class="text-body-1 text-grey">
            Try adjusting your filters or search for something else.
          </p>
        </v-col>
      </v-row>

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
import { ref, computed, watch, onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";

const PlaceCard = {
  name: "PlaceCard",
  props: {
    place: {
      type: Object,
      required: true,
    },
  },
  emits: ["click"],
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

const route = useRoute();
const router = useRouter();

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

// Categories data matching your navigation structure
const categories = ref([
  {
    name: "Restaurants",
    value: "restaurants",
    label: "Restaurants", // Added to match navigation
    icon: "mdi-silverware-fork-knife",
    description: "Local delicacies and authentic Filipino cuisine",
    image:
      "https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=600&h=400&fit=crop",
    count: 25,
    subcategories: [
      "Filipino Food",
      "Seafood",
      "Local Specialties",
      "Fine Dining",
    ],
  },
  {
    name: "Cafes",
    value: "cafes",
    label: "Cafes",
    icon: "mdi-coffee",
    description: "Cozy coffee shops and specialty cafes",
    image:
      "https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=600&h=400&fit=crop",
    count: 15,
    subcategories: ["Coffee Shops", "Breakfast", "Desserts", "Local Brews"],
  },
  {
    name: "Bars & Pubs",
    value: "bars",
    label: "Bars & Pubs",
    icon: "mdi-glass-cocktail",
    description: "Nightlife spots and beachside bars",
    image:
      "https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?w=600&h=400&fit=crop",
    count: 8,
    subcategories: [
      "Beach Bars",
      "Cocktail Lounges",
      "Local Bars",
      "Live Music",
    ],
  },
  {
    name: "Hotels",
    value: "hotels",
    label: "Hotels",
    icon: "mdi-bed",
    description: "Comfortable accommodations from budget to luxury",
    image:
      "https://images.unsplash.com/photo-1566073771259-6a8506099945?w=600&h=400&fit=crop",
    count: 18,
    subcategories: ["Budget", "Mid-range", "Luxury", "Beachfront", "Boutique"],
  },
  {
    name: "Attractions",
    value: "attractions",
    label: "Attractions",
    icon: "mdi-camera",
    description: "Must-see destinations and natural wonders",
    image:
      "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=600&h=400&fit=crop",
    count: 32,
    subcategories: [
      "Beaches",
      "Waterfalls",
      "Caves",
      "Viewpoints",
      "Historical Sites",
    ],
  },
  {
    name: "Entertainment",
    value: "entertainment",
    label: "Entertainment",
    icon: "mdi-movie",
    description: "Cultural shows and recreational activities",
    image:
      "https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?w=600&h=400&fit=crop",
    count: 12,
    subcategories: ["Cultural Shows", "Water Sports", "Tours", "Festivals"],
  },
]);

const allPlaces = ref([
  {
    id: 1,
    name: "Baha Bar",
    category: "Restaurants",
    subcategory: "Seafood",
    location: "Siquijor, Siquijor",
    image:
      "https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=400&h=300&fit=crop",
    rating: 4.5,
    reviewCount: 112,
    priceRange: "Mid",
    distance: 1.2,
    description:
      "Oceanfront restaurant serving fresh seafood and local specialties with stunning sunset views.",
  },
  {
    id: 2,
    name: "Dagsa Restaurant",
    category: "Restaurants",
    subcategory: "Filipino Food",
    location: "San Juan, Siquijor",
    image:
      "https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=400&h=300&fit=crop",
    rating: 4.3,
    reviewCount: 89,
    priceRange: "Budget",
    distance: 2.8,
    description:
      "Authentic Filipino cuisine featuring traditional Siquijor dishes and fresh ingredients.",
  },

  {
    id: 3,
    name: "Monkey Business Cafe",
    category: "Cafes",
    subcategory: "Coffee Shops",
    location: "Larena, Siquijor",
    image:
      "https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=400&h=300&fit=crop",
    rating: 4.7,
    reviewCount: 156,
    priceRange: "Budget",
    distance: 3.5,
    description:
      "Cozy beachside cafe with excellent coffee, healthy meals, and a relaxed atmosphere.",
  },
  {
    id: 4,
    name: "Island Brew Coffee",
    category: "Cafes",
    subcategory: "Local Brews",
    location: "Siquijor, Siquijor",
    image:
      "https://images.unsplash.com/photo-1559056199-641a0ac8b55e?w=400&h=300&fit=crop",
    rating: 4.4,
    reviewCount: 67,
    priceRange: "Budget",
    distance: 1.8,
    description:
      "Local coffee roastery featuring beans from nearby islands and homemade pastries.",
  },

  {
    id: 5,
    name: "Coco Grove Beach Resort",
    category: "Hotels",
    subcategory: "Luxury",
    location: "San Juan, Siquijor",
    image:
      "https://images.unsplash.com/photo-1566073771259-6a8506099945?w=400&h=300&fit=crop",
    rating: 4.6,
    reviewCount: 203,
    priceRange: "Premium",
    distance: 3.8,
    description:
      "Luxury beachfront resort with world-class amenities, spa services, and stunning ocean views.",
  },
  {
    id: 6,
    name: "Villa Marmarine",
    category: "Hotels",
    subcategory: "Boutique",
    location: "San Juan, Siquijor",
    image:
      "https://images.unsplash.com/photo-1571003123894-1f0594d2b5d9?w=400&h=300&fit=crop",
    rating: 4.8,
    reviewCount: 145,
    priceRange: "Mid",
    distance: 4.2,
    description:
      "Charming boutique hotel with personalized service and beautiful garden setting.",
  },

  {
    id: 7,
    name: "Salagdoong Beach",
    category: "Attractions",
    subcategory: "Beaches",
    location: "Maria, Siquijor",
    image:
      "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=400&h=300&fit=crop",
    rating: 4.8,
    reviewCount: 456,
    priceRange: "Free",
    distance: 2.5,
    description:
      "Beautiful beach with crystal clear waters and exciting cliff jumping opportunities.",
  },
  {
    id: 8,
    name: "Cambugahay Falls",
    category: "Attractions",
    subcategory: "Waterfalls",
    location: "Lazi, Siquijor",
    image:
      "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=400&h=300&fit=crop",
    rating: 4.9,
    reviewCount: 623,
    priceRange: "Budget",
    distance: 5.2,
    description:
      "Multi-tiered turquoise waterfalls perfect for swimming and rope swinging adventures.",
  },
]);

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

// Initialize category based on route parameter
onMounted(() => {
  console.log("Component mounted");
  console.log("Current route:", route.path);
  console.log("Route params:", route.params);

  if (route.params.category) {
    const categoryValue = route.params.category;
    console.log("Looking for category with value:", categoryValue);

    const category = categories.value.find((c) => c.value === categoryValue);
    console.log("Found category:", category);

    if (category) {
      selectedCategory.value = category;
      console.log("Selected category set to:", category.name);
    } else {
      console.warn("Category not found:", categoryValue);
    }
  } else {
    console.log("No category parameter found, showing all categories");
  }
});

// Computed properties
const searchResults = computed(() => {
  if (!searchQuery.value) return [];
  const query = searchQuery.value.toLowerCase();
  return allPlaces.value.filter(
    (place) =>
      place.name.toLowerCase().includes(query) ||
      place.category.toLowerCase().includes(query) ||
      place.subcategory?.toLowerCase().includes(query) ||
      place.location.toLowerCase().includes(query) ||
      place.description.toLowerCase().includes(query)
  );
});

const filteredPlaces = computed(() => {
  if (!selectedCategory.value) return [];

  let places = allPlaces.value.filter(
    (place) => place.category === selectedCategory.value.name
  );

  if (selectedSubcategory.value !== "all") {
    places = places.filter(
      (place) => place.subcategory === selectedSubcategory.value
    );
  }

  if (ratingFilter.value !== "all") {
    const minRating = parseFloat(ratingFilter.value.replace("+", ""));
    places = places.filter((place) => place.rating >= minRating);
  }

  if (priceFilter.value !== "all") {
    places = places.filter((place) => place.priceRange === priceFilter.value);
  }

  if (distanceFilter.value !== "all") {
    const maxDistance = parseFloat(distanceFilter.value.replace("km", ""));
    places = places.filter((place) => place.distance <= maxDistance);
  }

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

const selectCategory = (category) => {
  console.log("Selecting category:", category);
  selectedCategory.value = category;
  selectedSubcategory.value = "all";
  currentPage.value = 1;

  searchQuery.value = "";
  isSearching.value = false;

  router.push(`/category/${category.value}`);
};

const goBackToCategories = () => {
  selectedCategory.value = null;
  selectedSubcategory.value = "all";
  currentPage.value = 1;

  searchQuery.value = "";
  isSearching.value = false;

  // Navigate back to categories page
  // router.push("/categories").catch((err) => {
  //   console.log("Navigation to /categories failed, trying alternative routes");
  //   // Fallback routes if /categories doesn't exist
  //   router.push("/").catch(() => {
  //     console.error("Failed to navigate anywhere");
  //   });
  // });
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

watch([ratingFilter, priceFilter, distanceFilter, selectedSubcategory], () => {
  currentPage.value = 1;
});

watch(
  () => route.params.category,
  (newCategory) => {
    console.log("Route category changed:", newCategory);
    if (newCategory) {
      const category = categories.value.find((c) => c.value === newCategory);
      if (category) {
        selectedCategory.value = category;
      }
    } else {
      selectedCategory.value = null;
    }
  }
);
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
  .category-icon {
    font-size: 3rem;
  }

  .category-emoji {
    font-size: 2.5rem;
  }
}
</style>
