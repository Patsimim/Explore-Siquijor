<template>
  <v-menu offset-y min-width="280">
    <template v-slot:activator="{ props }">
      <v-btn
        v-bind="props"
        :variant="isLoggedIn ? 'text' : 'outlined'"
        :class="{ 'mx-1': true, 'user-logged-in': isLoggedIn }"
        size="small"
      >
        <template v-if="isLoggedIn">
          <v-avatar size="28" class="mr-2">
            <v-img
              :src="user.avatar"
              :alt="user.name"
              :loading="avatarLoading ? 'lazy' : 'eager'"
            >
              <template v-slot:placeholder>
                <v-skeleton-loader type="avatar"></v-skeleton-loader>
              </template>
            </v-img>
          </v-avatar>
        </template>
        <template v-else>
          <v-icon icon="mdi-account" class="mr-1"></v-icon>
          Login
        </template>
      </v-btn>
    </template>

    <!-- User Menu Content -->
    <v-card class="user-menu-card" elevation="8">
      <template v-if="isLoggedIn">
        <!-- User Profile Header -->
        <div class="user-profile-header pa-4">
          <div class="d-flex align-center">
            <v-avatar size="48" class="mr-3">
              <v-img :src="user.avatar" :alt="user.name"></v-img>
            </v-avatar>
            <div class="flex-grow-1">
              <div class="text-h6 font-weight-medium">{{ user.name }}</div>
              <div class="text-caption text-medium-emphasis">
                {{ user.email }}
              </div>
              <div class="text-caption text-medium-emphasis">
                <v-icon size="12" class="mr-1">mdi-map-marker</v-icon>
                {{ user.location }}
              </div>
            </div>
          </div>
        </div>

        <v-divider></v-divider>

        <!-- User Menu Items -->
        <v-list class="pa-0" density="compact">
          <v-list-item
            @click="navigateTo('/profile')"
            prepend-icon="mdi-account-circle"
            class="menu-item"
          >
            <v-list-item-title>My Profile</v-list-item-title>
            <v-list-item-subtitle>View and edit profile</v-list-item-subtitle>
          </v-list-item>

          <v-list-item
            @click="navigateTo('/saved')"
            prepend-icon="mdi-heart"
            class="menu-item"
          >
            <v-list-item-title>Saved Spots</v-list-item-title>
            <v-list-item-subtitle
              >{{ user.savedCount }} saved places</v-list-item-subtitle
            >
          </v-list-item>

          <v-list-item
            @click="navigateTo('/my-reviews')"
            prepend-icon="mdi-star"
            class="menu-item"
          >
            <v-list-item-title>My Reviews</v-list-item-title>
            <v-list-item-subtitle
              >{{ user.reviewCount }} reviews written</v-list-item-subtitle
            >
          </v-list-item>

          <v-list-item
            @click="navigateTo('/my-photos')"
            prepend-icon="mdi-camera"
            class="menu-item"
          >
            <v-list-item-title>My Photos</v-list-item-title>
            <v-list-item-subtitle
              >{{ user.photoCount }} photos shared</v-list-item-subtitle
            >
          </v-list-item>

          <v-divider class="my-2"></v-divider>

          <v-list-item
            @click="navigateTo('/settings')"
            prepend-icon="mdi-cog"
            class="menu-item"
          >
            <v-list-item-title>Settings</v-list-item-title>
            <v-list-item-subtitle>Preferences & privacy</v-list-item-subtitle>
          </v-list-item>

          <v-list-item
            @click="navigateTo('/help')"
            prepend-icon="mdi-help-circle"
            class="menu-item"
          >
            <v-list-item-title>Help & Support</v-list-item-title>
          </v-list-item>

          <v-divider class="my-2"></v-divider>

          <v-list-item
            @click="handleLogout"
            prepend-icon="mdi-logout"
            class="menu-item logout-item"
          >
            <v-list-item-title class="text-error">Logout</v-list-item-title>
          </v-list-item>
        </v-list>
      </template>

      <!-- Not Logged In State -->
      <template v-else>
        <div class="login-prompt pa-4">
          <div class="text-center mb-3">
            <v-icon size="48" color="primary" class="mb-2"
              >mdi-account-circle</v-icon
            >
            <div class="text-h6 mb-1">Welcome to Explore Siquijor</div>
            <div class="text-body-2 text-medium-emphasis">
              Sign in to save your favorite spots and share reviews
            </div>
          </div>

          <v-btn
            @click="handleLogin"
            color="primary"
            variant="flat"
            block
            class="mb-2"
            prepend-icon="mdi-login"
          >
            Login
          </v-btn>

          <v-btn
            @click="handleRegister"
            color="primary"
            variant="outlined"
            block
            prepend-icon="mdi-account-plus"
          >
            Create Account
          </v-btn>

          <v-divider class="my-3"></v-divider>

          <v-list density="compact" class="pa-0">
            <v-list-item
              @click="navigateTo('/about')"
              prepend-icon="mdi-information"
              class="menu-item"
            >
              <v-list-item-title>About Us</v-list-item-title>
            </v-list-item>

            <v-list-item
              @click="navigateTo('/help')"
              prepend-icon="mdi-help-circle"
              class="menu-item"
            >
              <v-list-item-title>Help & Support</v-list-item-title>
            </v-list-item>
          </v-list>
        </div>
      </template>
    </v-card>
  </v-menu>
</template>

<script>
export default {
  name: "UserMenu",
  props: {
    isLoggedIn: {
      type: Boolean,
      default: false,
    },
    user: {
      type: Object,
      default: () => ({
        name: "Guest User",
        email: "guest@example.com",
        location: "Siquijor, Philippines",
        avatar: "https://via.placeholder.com/48",
        savedCount: 0,
        reviewCount: 0,
        photoCount: 0,
      }),
    },
  },
  data() {
    return {
      avatarLoading: true,
    };
  },
  methods: {
    navigateTo(path) {
      this.$emit("navigate", path);
    },

    handleLogin() {
      this.$emit("login");
    },

    handleRegister() {
      this.$emit("register");
    },

    handleLogout() {
      this.$emit("logout");
    },
  },
  mounted() {
    // Simulate avatar loading
    if (this.user.avatar) {
      const img = new Image();
      img.onload = () => {
        this.avatarLoading = false;
      };
      img.src = this.user.avatar;
    }
  },
};
</script>

<style scoped>
.user-menu-card {
  border-radius: 12px;
  overflow: hidden;
}

.user-profile-header {
  background: linear-gradient(135deg, #1976d2 0%, #1565c0 100%);
  color: white;
}

.user-profile-header .text-caption {
  opacity: 0.9;
}

.menu-item {
  border-radius: 8px;
  margin: 2px 8px;
  transition: all 0.2s ease;
}

.menu-item:hover {
  background: rgba(25, 118, 210, 0.08);
}

.logout-item:hover {
  background: rgba(244, 67, 54, 0.08);
}

.user-logged-in {
  max-width: 140px;
}

.login-prompt {
  min-width: 280px;
}

/* Dark mode support */
.v-theme--dark .user-profile-header {
  background: linear-gradient(135deg, #1976d2 0%, #0d47a1 100%);
}

.v-theme--dark .menu-item:hover {
  background: rgba(25, 118, 210, 0.12);
}

.v-theme--dark .logout-item:hover {
  background: rgba(244, 67, 54, 0.12);
}

/* Animation for smooth interactions */
.v-btn {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.v-list-item {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

@media (max-width: 600px) {
  .user-logged-in {
    max-width: 120px;
  }

  .user-menu-card {
    min-width: 260px;
  }
}

:deep(.user-logged-in.v-btn:hover::before) {
  background-color: transparent !important;
}
</style>
