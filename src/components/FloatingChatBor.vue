<template>
  <div class="floating-chatbot">
    <transition name="slide-up" mode="out-in">
      <div v-if="isOpen" class="chatbot-window">
        <ChatBot
          :bot-name="botName"
          :is-online="isOnline"
          :response-handler="responseHandler"
          @chat-toggled="handleChatToggle"
        />
      </div>
    </transition>

    <button
      v-if="!isOpen"
      @click="toggleChatbot"
      class="chat-toggle-btn"
      :class="{ pulse: hasNotification }"
      :aria-label="'Open chat with ' + botName"
    >
      <svg viewBox="0 0 24 24" fill="currentColor" class="chat-icon">
        <path
          d="M20,2H4A2,2 0 0,0 2,4V22L6,18H20A2,2 0 0,0 22,16V4C22,2.89 21.1,2 20,2Z"
        />
      </svg>
      <span v-if="notificationCount > 0" class="notification-badge">
        {{ notificationCount > 99 ? "99+" : notificationCount }}
      </span>
    </button>
  </div>
</template>

<script>
import ChatBot from "./ChatBot.vue";

export default {
  name: "FloatingChatBot",
  components: {
    ChatBot,
  },
  props: {
    botName: {
      type: String,
      default: "Event Assistant",
    },
    isOnline: {
      type: Boolean,
      default: true,
    },
    responseHandler: {
      type: Function,
      default: null,
    },

    externalNotifications: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return {
      isOpen: false,
      hasNotification: false,
      notificationCount: 0,
    };
  },
  methods: {
    toggleChatbot() {
      this.isOpen = !this.isOpen;
      if (this.isOpen) {
        this.clearNotifications();
      }
    },

    handleChatToggle(isMinimized) {
      if (isMinimized) {
        this.isOpen = false;
      }
    },

    addNotification() {
      if (!this.isOpen) {
        this.notificationCount++;
        this.hasNotification = true;

        setTimeout(() => {
          this.hasNotification = false;
        }, 3000);
      }
    },

    clearNotifications() {
      this.notificationCount = 0;
      this.hasNotification = false;
    },
  },
  mounted() {
    if (this.externalNotifications) {
      setInterval(() => {
        if (Math.random() > 0.8) {
          this.addNotification();
        }
      }, 15000);
    }
  },
};
</script>

<style scoped>
.floating-chatbot {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 1000;
}

.chatbot-window {
  margin-bottom: 16px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  border-radius: 12px;
}

.chat-toggle-btn {
  width: 64px;
  height: 64px;
  background: #1867c0;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  color: white;
}

.chat-toggle-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 30px rgba(102, 126, 234, 0.6);
}

.chat-toggle-btn:active {
  transform: scale(0.95);
}

.chat-icon {
  width: 24px;
  height: 24px;
}

.chat-toggle-btn.pulse {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
  }
  50% {
    box-shadow: 0 4px 20px rgba(102, 126, 234, 0.8),
      0 0 0 15px rgba(102, 126, 234, 0.1);
  }
  100% {
    box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
  }
}

.notification-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #ef4444;
  color: white;
  border-radius: 12px;
  min-width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
  border: 2px solid white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.slide-up-enter-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.slide-up-leave-active {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.slide-up-enter-from {
  transform: translateY(20px) scale(0.9);
  opacity: 0;
}

.slide-up-leave-to {
  transform: translateY(10px) scale(0.95);
  opacity: 0;
}

@media (max-width: 768px) {
  .floating-chatbot {
    bottom: 20px;
    right: 20px;
  }

  .chatbot-window {
    width: calc(100vw - 40px);
    max-width: 380px;
  }

  .chat-toggle-btn {
    width: 56px;
    height: 56px;
  }

  .chat-icon {
    width: 20px;
    height: 20px;
  }
}

@media (max-width: 480px) {
  .floating-chatbot {
    bottom: 16px;
    right: 16px;
  }

  .chatbot-window {
    width: calc(100vw - 32px);
    max-width: 100%;
  }
}
</style>
