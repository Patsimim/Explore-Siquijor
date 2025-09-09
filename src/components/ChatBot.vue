<template>
  <div class="chatbot-container">
    <div class="chatbot-header">
      <div class="header-content">
        <div class="bot-avatar">
          <svg viewBox="0 0 24 24" fill="currentColor" class="bot-icon">
            <path
              d="M12 2C13.1 2 14 2.9 14 4C14 5.1 13.1 6 12 6C10.9 6 10 5.1 10 4C10 2.9 10.9 2 12 2ZM21 9V7L15 1H5C3.89 1 3 1.89 3 3V7H1V9H3V19C3 20.1 3.9 21 5 21H19C20.1 21 21 20.1 21 19V9H21ZM19 19H5V3H14.17L19 7.83V19ZM12 15C10.34 15 9 13.66 9 12C9 10.34 10.34 9 12 9C13.66 9 15 10.34 15 12C15 13.66 13.66 15 12 15Z"
            />
          </svg>
        </div>
        <div class="bot-info">
          <h3>{{ botName }}</h3>
          <p class="status" :class="{ online: isOnline }">
            {{ isOnline ? "Online" : "Offline" }}
          </p>
        </div>
        <button @click="toggleChat" class="minimize-btn">
          <svg viewBox="0 0 24 24" fill="currentColor">
            <path d="M19,13H5V11H19V13Z" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Messages Area -->
    <div
      class="messages-container"
      ref="messagesContainer"
      v-show="!isMinimized"
    >
      <div class="messages-list">
        <div
          v-for="message in messages"
          :key="message.id"
          class="message"
          :class="{
            'user-message': message.isUser,
            'bot-message': !message.isUser,
          }"
        >
          <div class="message-avatar" v-if="!message.isUser">
            <svg viewBox="0 0 24 24" fill="currentColor">
              <path
                d="M12 2C13.1 2 14 2.9 14 4C14 5.1 13.1 6 12 6C10.9 6 10 5.1 10 4C10 2.9 10.9 2 12 2ZM21 9V7L15 1H5C3.89 1 3 1.89 3 3V7H1V9H3V19C3 20.1 3.9 21 5 21H19C20.1 21 21 20.1 21 19V9H21ZM19 19H5V3H14.17L19 7.83V19ZM12 15C10.34 15 9 13.66 9 12C9 10.34 10.34 9 12 9C13.66 9 15 10.34 15 12C15 13.66 13.66 15 12 15Z"
              />
            </svg>
          </div>
          <div class="message-content">
            <div class="message-bubble">
              {{ message.text }}
            </div>
            <div class="message-time">
              {{ formatTime(message.timestamp) }}
            </div>
          </div>
        </div>

        <div v-if="isTyping" class="message bot-message typing-message">
          <div class="message-avatar">
            <svg viewBox="0 0 24 24" fill="currentColor">
              <path
                d="M12 2C13.1 2 14 2.9 14 4C14 5.1 13.1 6 12 6C10.9 6 10 5.1 10 4C10 2.9 10.9 2 12 2ZM21 9V7L15 1H5C3.89 1 3 1.89 3 3V7H1V9H3V19C3 20.1 3.9 21 5 21H19C20.1 21 21 20.1 21 19V9H21ZM19 19H5V3H14.17L19 7.83V19ZM12 15C10.34 15 9 13.66 9 12C9 10.34 10.34 9 12 9C13.66 9 15 10.34 15 12C15 13.66 13.66 15 12 15Z"
              />
            </svg>
          </div>
          <div class="message-content">
            <div class="message-bubble typing-bubble">
              <div class="typing-dots">
                <span></span>
                <span></span>
                <span></span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Input Area -->
    <div class="input-container" v-show="!isMinimized">
      <div class="input-wrapper">
        <input
          v-model="currentMessage"
          @keypress.enter="sendMessage"
          placeholder="Type your message..."
          class="message-input"
          :disabled="!isOnline"
        />
        <button
          @click="sendMessage"
          class="send-button"
          :disabled="!currentMessage.trim() || !isOnline"
        >
          <svg viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21L23,12L2,3V10L17,12L2,14V21Z" />
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ChatBot",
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
  },
  data() {
    return {
      messages: [],
      currentMessage: "",
      isTyping: false,
      isMinimized: false,
      messageIdCounter: 1,
      defaultResponses: [
        "I'd be happy to help you find events!",
        "What type of event are you looking for?",
        "I can help you with event recommendations, locations, and more details.",
        "Is there a specific date or location you're interested in?",
        "Let me know if you need information about any of the events displayed!",
      ],
    };
  },
  mounted() {
    this.messages = [
      {
        id: this.messageIdCounter++,
        text: `Hello! I'm ${this.botName}. How can I help you find the perfect event today?`,
        isUser: false,
        timestamp: new Date(),
      },
    ];
    this.scrollToBottom();
  },
  methods: {
    sendMessage() {
      if (!this.currentMessage.trim() || !this.isOnline) return;

      const userMessage = {
        id: this.messageIdCounter++,
        text: this.currentMessage,
        isUser: true,
        timestamp: new Date(),
      };

      this.messages.push(userMessage);

      this.$emit("message-sent", {
        message: this.currentMessage,
        messageData: userMessage,
      });

      const messageToProcess = this.currentMessage;
      this.currentMessage = "";
      this.scrollToBottom();

      this.generateBotResponse(messageToProcess);
    },

    generateBotResponse(userMessage) {
      this.isTyping = true;
      this.scrollToBottom();

      const responsePromise = this.responseHandler
        ? this.responseHandler(userMessage)
        : this.getDefaultResponse(userMessage);

      Promise.resolve(responsePromise)
        .then((response) => {
          setTimeout(() => {
            this.isTyping = false;
            this.addBotMessage(response);
          }, 800 + Math.random() * 1200);
        })
        .catch(() => {
          setTimeout(() => {
            this.isTyping = false;
            this.addBotMessage(this.getDefaultResponse(userMessage));
          }, 1000);
        });
    },

    getDefaultResponse(userMessage) {
      const message = userMessage.toLowerCase();

      if (message.includes("event") || message.includes("show")) {
        return "I can help you discover amazing events! What type of experience are you looking for - music, art, food, or something else?";
      } else if (message.includes("location") || message.includes("where")) {
        return "I can help you find events in your area. What location are you interested in?";
      } else if (message.includes("date") || message.includes("when")) {
        return "Looking for events on a specific date? I can help you find what's happening when you're available!";
      } else if (message.includes("help")) {
        return "I'm here to help you discover the perfect events! You can ask me about locations, dates, event types, or anything else related to our events.";
      } else {
        // Random fallback response
        return this.defaultResponses[
          Math.floor(Math.random() * this.defaultResponses.length)
        ];
      }
    },

    addBotMessage(text) {
      const botMessage = {
        id: this.messageIdCounter++,
        text: text,
        isUser: false,
        timestamp: new Date(),
      };
      this.messages.push(botMessage);
      this.scrollToBottom();
    },

    toggleChat() {
      this.isMinimized = !this.isMinimized;
      this.$emit("chat-toggled", this.isMinimized);
    },

    formatTime(timestamp) {
      return timestamp.toLocaleTimeString("en-US", {
        hour: "2-digit",
        minute: "2-digit",
      });
    },

    scrollToBottom() {
      this.$nextTick(() => {
        const container = this.$refs.messagesContainer;
        if (container) {
          container.scrollTop = container.scrollHeight;
        }
      });
    },
  },
  watch: {
    messages: {
      handler() {
        this.scrollToBottom();
      },
      deep: true,
    },
  },
};
</script>

<style scoped>
.chatbot-container {
  width: 100%;
  max-width: 400px;
  height: 500px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  overflow: hidden;
}

.chatbot-header {
  background: #1867c0;
  color: white;
  padding: 16px;
  border-radius: 12px 12px 0 0;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 12px;
}

.bot-avatar {
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.bot-icon {
  width: 20px;
  height: 20px;
}

.bot-info {
  flex: 1;
}

.bot-info h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
}

.status {
  margin: 2px 0 0 0;
  font-size: 12px;
  opacity: 0.8;
}

.status.online::before {
  content: "●";
  color: #4ade80;
  margin-right: 4px;
}

.minimize-btn {
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  width: 24px;
  height: 24px;
  opacity: 0.8;
  transition: opacity 0.2s;
}

.minimize-btn:hover {
  opacity: 1;
}

/* Messages */
.messages-container {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
  background: #f8fafc;
}

.messages-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message {
  display: flex;
  align-items: flex-end;
  gap: 8px;
}

.user-message {
  flex-direction: row-reverse;
}

.message-avatar {
  width: 32px;
  height: 32px;
  background: #667eea;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.message-avatar svg {
  width: 16px;
  height: 16px;
  color: white;
}

.message-content {
  max-width: 70%;
}

.message-bubble {
  padding: 8px 12px;
  border-radius: 18px;
  word-wrap: break-word;
  line-height: 1.4;
}

.bot-message .message-bubble {
  background: white;
  color: #374151;
  border-bottom-left-radius: 6px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

.user-message .message-bubble {
  background: #1867c0;
  color: white;
  border-bottom-right-radius: 6px;
}

.message-time {
  font-size: 11px;
  color: #333337;
  margin-top: 4px;
  text-align: center;
}

/* Typing indicator */
.typing-bubble {
  background: white !important;
  padding: 12px 16px !important;
}

.typing-dots {
  display: flex;
  gap: 4px;
}

.typing-dots span {
  width: 8px;
  height: 8px;
  background: #9ca3af;
  border-radius: 50%;
  animation: typing 1.4s infinite;
}

.typing-dots span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-dots span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%,
  60%,
  100% {
    transform: translateY(0);
  }
  30% {
    transform: translateY(-10px);
  }
}

/* Input */
.input-container {
  padding: 16px;
  background: white;
  border-top: 1px solid #e5e7eb;
}

.input-wrapper {
  display: flex;
  gap: 8px;
  align-items: center;
}

.message-input {
  flex: 1;
  padding: 10px 16px;
  border: 1px solid #d1d5db;
  border-radius: 20px;
  outline: none;
  font-size: 14px;
  transition: border-color 0.2s;
}

.message-input:focus {
  border-color: #667eea;
}

.message-input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.send-button {
  width: 40px;
  height: 40px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s;
}

.send-button:hover:not(:disabled) {
  background: #5a67d8;
}

.send-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.send-button svg {
  width: 16px;
  height: 16px;
}

/* Scroll*/
.messages-container::-webkit-scrollbar {
  width: 4px;
}

.messages-container::-webkit-scrollbar-track {
  background: transparent;
}

.messages-container::-webkit-scrollbar-thumb {
  background: #d1d5db;
  border-radius: 2px;
}

.messages-container::-webkit-scrollbar-thumb:hover {
  background: #9ca3af;
}
</style>
