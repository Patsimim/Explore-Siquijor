<template>
  <v-app-bar :elevation="2" color="primary" height="64">
    <v-app-bar-title
      class="d-flex align-center font-weight-bold"
      style="white-space: nowrap; overflow: visible; text-overflow: unset"
    >
      <v-icon icon="mdi-map-marker-star" size="28" class="mr-2"></v-icon>
      Explore Siquijor
    </v-app-bar-title>

    <template v-if="!mobile">
      <v-spacer></v-spacer>

      <v-btn variant="text" @click="navigateTo('/')" class="mx-1">
        <v-icon icon="mdi-home" class="mr-1"></v-icon>
        Home
      </v-btn>

      <v-btn
        variant="text"
        @click="navigateTo('/explore/explore')"
        class="mx-1"
      >
        <v-icon icon="mdi-compass" class="mr-1"></v-icon>
        Explore
      </v-btn>

      <v-menu>
        <template v-slot:activator="{ props }">
          <v-btn variant="text" v-bind="props" class="mx-1">
            <v-icon icon="mdi-view-grid" class="mr-1"></v-icon>
            Categories
            <v-icon icon="mdi-chevron-down" class="ml-1"></v-icon>
          </v-btn>
        </template>
        <v-list>
          <v-list-item
            v-for="category in categories"
            :key="category.value"
            @click="navigateTo(`/category/${category.value}`)"
          >
            <v-list-item-title>
              <v-icon :icon="category.icon" class="mr-2"></v-icon>
              {{ category.label }}
            </v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>

      <v-btn
        variant="text"
        @click="navigateTo('/header/map-view')"
        class="mx-1"
      >
        <v-icon icon="mdi-map" class="mr-1"></v-icon>
        Map
      </v-btn>

      <!-- Replace the simple user button with UserMenu component -->
      <UserMenu
        :is-logged-in="isLoggedIn"
        :user="user"
        @navigate="navigateTo"
        @login="openLoginModal"
        @register="openRegisterModal"
        @logout="logout"
      />

      <!-- Optional: Add Spot button (uncommented if needed) -->
      <!-- <v-btn variant="elevated" @click="navigateTo('/add-spot')" class="ml-2">
        <v-icon icon="mdi-plus" class="mr-1"></v-icon>
        Add Spot
      </v-btn> -->
    </template>

    <template v-else>
      <v-spacer></v-spacer>

      <v-btn icon="mdi-menu" @click="showMobileMenu = true"></v-btn>
    </template>
  </v-app-bar>

  <v-navigation-drawer v-model="showMobileMenu" temporary>
    <v-list>
      <template v-if="isLoggedIn">
        <v-list-item @click="navigateTo('/profile')">
          <template v-slot:prepend>
            <v-avatar>
              <v-img :src="user.avatar" :alt="user.name"></v-img>
            </v-avatar>
          </template>
          <v-list-item-title>{{ user.name }}</v-list-item-title>
          <v-list-item-subtitle>View Profile</v-list-item-subtitle>
        </v-list-item>
        <v-divider></v-divider>
      </template>

      <v-list-item @click="navigateTo('/')">
        <template v-slot:prepend>
          <v-icon>mdi-home</v-icon>
        </template>
        <v-list-item-title>Home</v-list-item-title>
      </v-list-item>

      <v-list-item @click="navigateTo('/explore/explore')">
        <template v-slot:prepend>
          <v-icon>mdi-compass</v-icon>
        </template>
        <v-list-item-title>Explore</v-list-item-title>
      </v-list-item>

      <v-list-item @click="navigateTo('/header/map-view')">
        <template v-slot:prepend>
          <v-icon>mdi-map</v-icon>
        </template>
        <v-list-item-title>Map</v-list-item-title>
      </v-list-item>

      <v-list-group>
        <template v-slot:activator="{ props }">
          <v-list-item v-bind="props">
            <template v-slot:prepend>
              <v-icon>mdi-view-grid</v-icon>
            </template>
            <v-list-item-title>Categories</v-list-item-title>
          </v-list-item>
        </template>

        <v-list-item
          v-for="category in categories"
          :key="category.value"
          @click="navigateTo(`/category/${category.value}`)"
        >
          <template v-slot:prepend>
            <v-icon>{{ category.icon }}</v-icon>
          </template>
          <v-list-item-title>{{ category.label }}</v-list-item-title>
        </v-list-item>
      </v-list-group>

      <template v-if="isLoggedIn">
        <v-divider></v-divider>
        <v-list-item @click="navigateTo('/saved')">
          <template v-slot:prepend>
            <v-icon>mdi-heart</v-icon>
          </template>
          <v-list-item-title>Saved Spots</v-list-item-title>
        </v-list-item>

        <v-list-item @click="navigateTo('/my-reviews')">
          <template v-slot:prepend>
            <v-icon>mdi-star</v-icon>
          </template>
          <v-list-item-title>My Reviews</v-list-item-title>
        </v-list-item>

        <!-- <v-list-item @click="navigateTo('/add-spot')">
          <template v-slot:prepend>
            <v-icon>mdi-plus</v-icon>
          </template>
          <v-list-item-title>Add Spot</v-list-item-title>
        </v-list-item> -->

        <v-divider></v-divider>
        <v-list-item @click="logout">
          <template v-slot:prepend>
            <v-icon>mdi-logout</v-icon>
          </template>
          <v-list-item-title>Logout</v-list-item-title>
        </v-list-item>
      </template>

      <template v-else>
        <v-divider></v-divider>
        <v-list-item @click="openLoginModal">
          <template v-slot:prepend>
            <v-icon>mdi-login</v-icon>
          </template>
          <v-list-item-title>Login</v-list-item-title>
        </v-list-item>

        <v-list-item @click="openRegisterModal">
          <template v-slot:prepend>
            <v-icon>mdi-account-plus</v-icon>
          </template>
          <v-list-item-title>Sign Up</v-list-item-title>
        </v-list-item>
      </template>
    </v-list>
  </v-navigation-drawer>

  <v-main>
    <router-view />
  </v-main>

  <AppFooter />
</template>

<script setup>
import { ref } from "vue";
import { useDisplay } from "vuetify";
import { useRouter } from "vue-router";
import UserMenu from "@/components/UserMenu.vue";
const router = useRouter();
const { mobile } = useDisplay();

const appName = ref(import.meta.env.VITE_APP_NAME);

const showMobileMenu = ref(false);

const isLoggedIn = ref(true);
const user = ref({
  name: "John Doe",
  avatar: "https://via.placeholder.com/48",
  savedCount: 12,
  reviewCount: 8,
  photoCount: 24,
});

// Categories mock data
const categories = ref([
  {
    label: "Restaurants",
    value: "restaurants",
    icon: "mdi-silverware-fork-knife",
  },
  { label: "Cafes", value: "cafes", icon: "mdi-coffee" },
  { label: "Bars & Pubs", value: "bars", icon: "mdi-glass-cocktail" },
  { label: "Hotels", value: "hotels", icon: "mdi-bed" },
  { label: "Attractions", value: "attractions", icon: "mdi-camera" },
  { label: "Entertainment", value: "entertainment", icon: "mdi-movie" },
]);

const navigateTo = async (path) => {
  try {
    await router.push(path);
    // console.log(
    //   "✅ Navigation successful! New route:",
    //   router.currentRoute.value.path
    // );
  } catch (error) {
    console.error("❌ Navigation failed:", error);
  }

  showMobileMenu.value = false;
};

const openLoginModal = () => {
  console.log("Open login modal");
  showMobileMenu.value = false;
};

const openRegisterModal = () => {
  console.log("Open register modal");
  showMobileMenu.value = false;
};

const logout = () => {
  isLoggedIn.value = false;
  showMobileMenu.value = false;

  user.value = {
    name: "Guest User",
    avatar: "https://via.placeholder.com/48",
    savedCount: 0,
    reviewCount: 0,
    photoCount: 0,
  };
  console.log("User logged out");
  navigateTo("/");
};
</script>
