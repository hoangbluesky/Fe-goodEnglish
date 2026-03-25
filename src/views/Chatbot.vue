<script setup>
import { ref, nextTick, inject } from "vue";
import Sidebar from "@/components/Sidebar.vue";
import Header from "@/components/Header.vue";

const URL_API = inject("URL_API");
const props = defineProps(['user']);

const input = ref("");
const messages = ref([{ from: "bot", text: "Chào bạn! Tôi có thể giúp gì cho bạn?" }]);
const messagesContainer = ref(null);
const streamingReply = ref("");
const isStreaming = ref(false);

function scrollToBottom() {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
    }
  });
}

function addMessage(from, text) {
  messages.value.push({ from, text });
  scrollToBottom();
}

let eventSource = null;

function stopStreaming() {
  if (eventSource) {
    eventSource.close();
    eventSource = null;
    isStreaming.value = false;
    if (streamingReply.value) {
      addMessage("bot", streamingReply.value + "...");
      streamingReply.value = "";
    }
  }
}

async function sendMessage() {
  if (!input.value.trim()) return;
  const userMessage = input.value.trim();
  addMessage("user", userMessage);
  input.value = "";
  if (eventSource) eventSource.close();

  streamingReply.value = "";
  isStreaming.value = true;
  const url = new URL(`${URL_API}/api/chatbot`);
  url.searchParams.append("message", userMessage);
  eventSource = new EventSource(url.toString());

  eventSource.onmessage = (event) => {
    if (event.data === "[DONE]") {
      addMessage("bot", streamingReply.value);
      streamingReply.value = "";
      isStreaming.value = false;
      eventSource.close();
      return;
    }
    streamingReply.value += event.data;
    scrollToBottom();
  };

  eventSource.onerror = () => {
    isStreaming.value = false;
    if (eventSource) eventSource.close();
  };
}
</script>

<template>
  <div id="chatbot" class="app-layout">
    <Sidebar class="sidebar-component" />

    <div class="main-display">
      <Header :user="user" class="header-component" />

      <div class="messages-viewport" ref="messagesContainer">
        <div class="messages-inner-container">
          <div
            v-for="(msg, index) in messages"
            :key="index"
            :class="['chat-row', msg.from === 'user' ? 'user-row' : 'bot-row']"
          >
            <div v-if="msg.from !== 'user'" class="avatar bot-avatar">
              <img src="https://byvn.net/eudN">
            </div>

            <div class="bubble-stack">
              <span class="sender-label">{{ msg.from === 'user' ? 'Bạn' : 'AI GEMMA' }}</span>
              <div class="bubble-content" v-html="msg.text"></div>
            </div>

            <div v-if="msg.from === 'user'" class="avatar user-avatar">
              <img :src="user?.avatar || 'https://byvn.net/SUWe'" />
            </div>
          </div>

          <div v-if="streamingReply" class="chat-row bot-row">
            <div class="avatar bot-avatar">
              <span class="material-symbols-outlined">smart_toy</span>
            </div>
            <div class="bubble-stack">
              <span class="sender-label">AI GEMMA</span>
              <div class="bubble-content streaming-mode">
                <span v-html="streamingReply"></span>
                <span class="cursor-blink">|</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <footer class="input-section">
        <div class="input-max-width">
          <form @submit.prevent="sendMessage" class="pill-input-bar">
            <button type="button" class="attachment-btn">
            </button>

            <input
              v-model="input"
              placeholder="Nhập tin nhắn hỗ trợ học tập..."
              autocomplete="off"
            />

            <button
              v-if="isStreaming"
              type="button"
              @click="stopStreaming"
              class="action-circle-btn btn-red"
            >
              <span class="material-symbols-outlined">Dừng</span>
            </button>
            <button
              v-else
              type="submit"
              :disabled="!input.trim()"
              class="action-circle-btn btn-blue"
            >
              <span class="material-symbols-outlined">Gửi</span>
            </button>
          </form>
          <p class="branding-text">Được sáng lập bởi Hà Văn Hoàng tích hợp chat google Gemma</p>
        </div>
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* Tổng thể Layout */
.app-layout {
  display: flex;
  height: 100vh;
  width: 100%;
  background-color: #f6f7f8; /* */
  overflow: hidden;
}

.main-display {
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100%;
  min-width: 0; /* Tránh vỡ flexbox */
}

/* Vùng Messages */
.messages-viewport {
  flex: 1;
  overflow-y: auto;
  padding: 65px 20px;
  padding-top: 75px;
  scroll-behavior: smooth;
}

.messages-inner-container {
  max-width: 768px; /* */
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 32px;
}

/* Chat Rows & Bubbles */
.chat-row {
  display: flex;
  gap: 16px;
  max-width: 90%;
}

.user-row { align-self: flex-end; }
.bot-row { align-self: flex-start; }

.bubble-stack {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.user-row .bubble-stack { align-items: flex-end; }

.sender-label {
  font-size: 11px;
  font-weight: 700;
  color: #94a3b8;
  text-transform: uppercase;
}

.bubble-content {
  padding: 8px 18px;
  font-size: 14.5px;
  line-height: 1.6;
  border-radius: 18px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}

.bot-row .bubble-content {
  background: white;
  color: #334155;
  border: 1px solid #e2e8f0;
  border-bottom-left-radius: 2px;
}

.user-row .bubble-content {
  background: #137fec; /* */
  color: white;
  border-bottom-right-radius: 2px;
}

/* Avatars */
.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  overflow: hidden;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.bot-avatar { background: #137fec; color: white; }

/* Input Footer */
.input-section {
  padding: 20px 40px 40px;
  background: linear-gradient(transparent, #f6f7f8 20%);
}

.input-max-width {
  max-width: 768px;
  margin: 0 auto;
}

.pill-input-bar {
  display: flex;
  align-items: center;
  background: white;
  padding: 8px;
  border-radius: 999px; /* Pill-shaped */
  border: 1px solid #e2e8f0;
  box-shadow: 0 10px 25px -5px rgba(0,0,0,0.05);
}

.pill-input-bar input {
  flex: 1;
  border: none;
  outline: none;
  padding: 10px 15px;
  font-size: 14px;
  background: transparent;
}

.action-circle-btn {
  width: 100px;
  height: 50px;
  border-radius: 25%;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-blue { background: #137fec; }
.btn-red { background: #ef4444; }
.action-circle-btn:hover { transform: scale(1.05); }

.branding-text {
  text-align: center;
  font-size: 10px;
  color: #94a3b8;
  margin-top: 12px;
}

/* Animations */
.cursor-blink {
  color: #137fec;
  font-weight: bold;
  animation: blink 1s infinite;
}
@keyframes blink { 50% { opacity: 0; } }

.messages-viewport::-webkit-scrollbar { width: 5px; }
.messages-viewport::-webkit-scrollbar-thumb { background: #e2e8f0; border-radius: 10px; }
</style>
