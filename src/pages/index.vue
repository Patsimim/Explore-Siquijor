<template>
  <!-- Moving Zigzag Slides Display - Right to Left -->
  <div class="zigzag-slides-container">
    <div class="slides-row moving-slides">
      <!-- First set of slides -->
      <v-sheet
        v-for="(slide, i) in slidesData.slides"
        :key="'set1-' + slide.id"
        :color="slide.color"
        class="zigzag-slide"
        :class="i % 2 === 0 ? 'slide-high' : 'slide-low'"
      >
        <div
          class="slide-background"
          :style="`background-image: url(${slide.image})`"
        ></div>
        <div class="slide-overlay"></div>
        <div class="slide-content">
          <div class="text-h6 font-weight-bold text-white mb-2">
            {{ slide.title }}
          </div>
          <div class="text-caption text-white opacity-90 mb-1">
            {{ slide.location }}
          </div>
        </div>
      </v-sheet>

      <!-- Duplicate set for seamless loop -->
      <v-sheet
        v-for="(slide, i) in slidesData.slides"
        :key="'set2-' + slide.id"
        :color="slide.color"
        class="zigzag-slide"
        :class="i % 2 === 0 ? 'slide-high' : 'slide-low'"
      >
        <div
          class="slide-background"
          :style="`background-image: url(${slide.image})`"
        ></div>
        <div class="slide-overlay"></div>
        <div class="slide-content">
          <div class="text-h6 font-weight-bold text-white mb-2">
            {{ slide.title }}
          </div>
          <div class="text-caption text-white opacity-90 mb-1">
            {{ slide.location }}
          </div>
          <div class="text-body-2 text-white opacity-80">
            {{ slide.description }}
          </div>
        </div>
      </v-sheet>
    </div>
  </div>

  <v-container class="full-width">
    <v-row class="mt-6 mx-auto">
      <v-col>
        <v-text-field
          placeholder="Search"
          type="text"
          variant="solo"
          prepend-inner-icon="mdi-magnify"
        ></v-text-field>
      </v-col>
    </v-row>

    <v-row>
      <v-col v-for="(event, i) in itemData.data" :key="'event-' + i">
        <item-card :item="event" />
      </v-col>
    </v-row>
  </v-container>

  <FloatingChatBot
    bot-name="Event Assistant"
    :is-online="true"
    :response-handler="handleChatMessage"
    :external-notifications="true"
  />
</template>

<script setup>
import { ref } from "vue";
import ItemCard from "@/components/ItemCard.vue";
import FloatingChatBot from "../components/FloatingChatBor.vue";
import itemData from "../data/itemData.json";
import slidesData from "../data/slidesData.json";

const handleChatMessage = async (userMessage) => {
  const message = userMessage.toLowerCase();
  await new Promise((resolve) => setTimeout(resolve, 500));

  if (message.includes("music") || message.includes("concert")) {
    const musicEvents = itemData.data.filter(
      (event) =>
        event.category?.toLowerCase().includes("music") ||
        event.title?.toLowerCase().includes("concert")
    );

    if (musicEvents.length > 0) {
      return `I found ${musicEvents.length} music events! Check out "${musicEvents[0].title}" - it looks amazing!`;
    }
    return "Let me help you find some great music events happening soon!";
  }

  if (message.includes("food") || message.includes("restaurant")) {
    return "Looking for food events? I can recommend some fantastic culinary experiences and restaurant showcases!";
  }

  if (message.includes("art") || message.includes("gallery")) {
    return "Art enthusiast? There are some wonderful gallery exhibitions and art shows coming up that might interest you!";
  }

  if (message.includes("location") || message.includes("where")) {
    return "Most of our events are located in the city center and popular venues. Would you like me to help you find events in a specific area?";
  }

  if (
    message.includes("price") ||
    message.includes("cost") ||
    message.includes("ticket")
  ) {
    return "Event prices vary depending on the type and venue. Would you like me to help you find events within a specific budget range?";
  }

  if (
    message.includes("date") ||
    message.includes("when") ||
    message.includes("time")
  ) {
    return "I can help you find events happening today, this weekend, or on specific dates. When are you looking to attend?";
  }

  if (message.includes("recommend") || message.includes("suggest")) {
    const randomEvent =
      itemData.data[Math.floor(Math.random() * itemData.data.length)];
    return `I'd recommend "${randomEvent.title}"! It's happening ${
      randomEvent.location || "at a great venue"
    } and looks like it'll be fantastic.`;
  }

  return "I'm here to help you discover amazing events! You can ask me about music, food, art, locations, dates, or just ask for recommendations!";
};
</script>

<style scoped>
/* Moving Zigzag Slides Layout */
.zigzag-slides-container {
  height: 500px;
  background: white;
  padding: 80px 0 40px 0;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  overflow: hidden;
  margin-top: 20px;
  position: relative;
}

.slides-row {
  display: flex;
  gap: 120px;
  align-items: center;
  flex-wrap: nowrap;
  width: fit-content;
}

.moving-slides {
  animation: moveRightToLeft 20s linear infinite;
}

@keyframes moveRightToLeft {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.zigzag-slide {
  width: 260px;
  height: 300px;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  flex-shrink: 0;
  overflow: hidden;
}

/* Zigzag positioning */
.slide-high {
  transform: translateY(-60px);
}

.slide-low {
  transform: translateY(60px);
}

/* Hover effects - pause animation on hover */
.moving-slides:hover {
  animation-play-state: paused;
}

.zigzag-slide:hover {
  transform: translateY(-20px) scale(1.08);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  z-index: 10;
}

.slide-low:hover {
  transform: translateY(20px) scale(1.08);
}

/* Slide content styling */
.slide-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  border-radius: 16px;
}

.slide-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(0, 0, 0, 0.3) 0%,
    rgba(0, 0, 0, 0.5) 100%
  );
  border-radius: 16px;
}

.slide-content {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 20px;
  text-align: left;
  z-index: 2;
}

/* Responsive design */
@media (max-width: 768px) {
  .slides-row {
    gap: 60px;
  }

  .zigzag-slide {
    width: 150px;
    height: 200px;
  }

  .moving-slides {
    animation-duration: 15s;
  }

  .slide-high,
  .slide-low {
    transform: translateY(0) !important;
  }

  .zigzag-slide:hover {
    transform: scale(1.05) !important;
  }

  .slide-content {
    padding: 10px;
  }

  .slide-content .text-h6 {
    font-size: 0.9rem !important;
  }

  .slide-content .text-body-2 {
    font-size: 0.7rem !important;
  }
}

/* Fade edges for smooth appearance */
.zigzag-slides-container::before,
.zigzag-slides-container::after {
  content: "";
  position: absolute;
  top: 0;
  bottom: 0;
  width: 50px;
  z-index: 5;
  pointer-events: none;
}

.zigzag-slides-container::before {
  left: 0;
  background: linear-gradient(to right, white, transparent);
}

.zigzag-slides-container::after {
  right: 0;
  background: linear-gradient(to left, white, transparent);
}
</style>
