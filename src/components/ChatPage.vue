<template>
  <el-container class="main-layout">
    <el-aside width="260px" class="sidebar">
      <div class="logo-section">
        <img src="/icon/neusoft.svg" alt="Logo" class="logo-img" />
        <span class="brand-name">Ikaros</span>
      </div>

      <div class="new-chat-wrapper">
        <el-button type="primary" color="#0051a1" class="new-chat-btn" @click="handleNewChat">
          <el-icon class="new-chat-icon">
            <Plus />
          </el-icon>
          新建会话
        </el-button>
      </div>

      <div class="search-wrapper">
        <el-input
          v-model="searchQuery"
          placeholder="搜索历史记录"
          size="small"
          clearable
          :prefix-icon="Search"
          @input="searchSessions"
        />
      </div>

      <div class="menu-label">会话列表</div>

      <el-menu class="history-menu">
        <el-menu-item
          v-for="session in sessions"
          :key="session.sessionId"
          @click="selectSession(session)"
          :class="{ selected: session.selected }"
        >
          <div class="session-item-content">
            <div class="session-item-main">
              <el-icon>
                <ChatDotRound />
              </el-icon>
              <span class="session-title">{{ session.title }}</span>
            </div>
            <button
              class="icon-action session-delete-btn"
              type="button"
              aria-label="删除会话"
              @click.stop="openDeleteDialog('session', session)"
            >
              <el-icon><Delete /></el-icon>
            </button>
          </div>
        </el-menu-item>
      </el-menu>

      <div class="user-info">
        <div class="user-info-inner">
          <el-avatar
            :size="38"
            src="/icon/default_user.png"
            class="user-avatar no-bg-avatar"
          />
          <div class="user-meta">
            <span class="user-name">{{ user?.username || '用户' }}</span>
            <span class="user-desc">已登录</span>
          </div>
          <button class="logout-btn" type="button" @click="$emit('logout')">
            <el-icon><SwitchButton /></el-icon>
          </button>
        </div>
      </div>
    </el-aside>

    <el-container class="chat-shell">
      <el-header class="header">
        <span class="header-title">{{ currentChatTitle }}</span>
      </el-header>

      <el-main class="chat-main" ref="chatMainRef">
        <div class="message-list">
          <div v-for="(msg, index) in messages" :key="index" class="message-item" :class="msg.role">
            <template v-if="msg.role === 'ai'">
              <el-avatar class="avatar no-bg-avatar" src="/icon/ai_user.svg" />
              <div v-if="isThinkingMessage(msg)" class="thinking-bubble">
                <img src="/icon/thinking.svg" alt="Thinking" class="thinking-icon" />
                <span class="thinking-text">正在思考</span>
                <span class="thinking-dots" aria-hidden="true">
                  <span>.</span>
                  <span>.</span>
                  <span>.</span>
                </span>
              </div>
              <div v-else class="bubble">{{ msg.content }}</div>
              <button
                v-if="msg.qaId"
                class="icon-action message-delete-btn"
                type="button"
                aria-label="删除对话"
                @click="openDeleteDialog('message', msg.qaId)"
              >
                <el-icon><Delete /></el-icon>
              </button>
            </template>

            <template v-else>
              <button
                v-if="msg.qaId"
                class="icon-action message-delete-btn"
                type="button"
                aria-label="删除对话"
                @click="openDeleteDialog('message', msg.qaId)"
              >
                <el-icon><Delete /></el-icon>
              </button>
              <div class="bubble">{{ msg.content }}</div>
              <el-avatar class="avatar no-bg-avatar" src="/icon/default_user.png" />
            </template>
          </div>
        </div>
      </el-main>

      <div class="question-suggestions floating-suggestions">
        <button
          v-for="question in suggestionQuestions"
          :key="question"
          type="button"
          class="suggestion-chip"
          @click="handleSuggestionClick(question)"
        >
          {{ question }}
        </button>
      </div>

      <el-footer class="input-footer">
        <div class="input-box">
          <div class="mode-switch" :class="`mode-${mode}`">
            <div
              class="mode-item"
              :class="{ active: mode === 'concise' }"
              @click="setMode('concise')"
            >
              <img src="/icon/concise_mode.svg" class="mode-icon" />
              <span>简明</span>
            </div>
            <div
              class="mode-item"
              :class="{ active: mode === 'detailed' }"
              @click="setMode('detailed')"
            >
              <img src="/icon/detailed_mode.svg" class="mode-icon" />
              <span>详细</span>
            </div>
          </div>

          <el-input
            v-model="inputText"
            placeholder="输入问题..."
            type="textarea"
            class="chat-input"
            :autosize="{ minRows: 1, maxRows: 4 }"
            @keydown="handleInputKeydown"
          />

          <div class="action-btn-wrapper" @click="handleSend">
            <div class="send-btn">
              <span>发送</span>
              <span class="arrow send-arrow">➤</span>
            </div>
          </div>
          <div
            class="action-btn-wrapper"
            :class="{ disabled: !currentSessionId }"
            @click="handleExport"
          >
            <div class="send-btn export-btn">
              <span>导出</span>
              <span class="arrow export-arrow">⤓</span>
            </div>
          </div>
        </div>
      </el-footer>

      <el-dialog
        v-model="deleteDialogVisible"
        width="460px"
        align-center
        class="delete-dialog"
        :show-close="false"
      >
        <div class="delete-dialog-card">
          <div class="delete-dialog-icon">
            <el-icon><Delete /></el-icon>
          </div>
          <h3 class="delete-dialog-title">{{ deleteDialogTitle }}</h3>
          <p v-if="deleteDialogText" class="delete-dialog-text">{{ deleteDialogText }}</p>
          <div class="delete-dialog-actions">
            <button class="delete-dialog-btn secondary" type="button" @click="closeDeleteDialog">
              取消
            </button>
            <button class="delete-dialog-btn danger" type="button" @click="confirmDeleteAction">
              删除
            </button>
          </div>
        </div>
      </el-dialog>
    </el-container>
  </el-container>
</template>

<script setup>
import { computed, nextTick, onMounted, ref } from 'vue'
import axios from 'axios'
import { ElMessage } from 'element-plus'
import { Plus, Search, ChatDotRound, Delete, SwitchButton } from '@element-plus/icons-vue'

const props = defineProps({
  user: {
    type: Object,
    required: true
  }
})

defineEmits(['logout'])

const inputText = ref('')
const searchQuery = ref('')
const sessions = ref([])
const messages = ref([])
const currentSessionId = ref(null)
const chatMainRef = ref(null)
const mode = ref('concise')
const isSending = ref(false)
const deleteDialogVisible = ref(false)
const deleteTarget = ref(null)
const suggestionQuestions = [
  '自我介绍一下！',
  '东软是一家什么样的公司？',
  'Redis集群模式支持多数据库吗？',
  '什么是 MyBatis-Plus 的 Wrapper？'
]
const currentChatTitle = computed(() => {
  const currentSession = sessions.value.find(session => session.sessionId === currentSessionId.value)
  return currentSession?.title || '新会话'
})
const deleteDialogTitle = computed(() => {
  return '真的要删除吗？'
})
const deleteDialogText = computed(() => {
  return ''
})

const setCookie = (name, value, days = 7) => {
  const d = new Date()
  d.setTime(d.getTime() + days * 24 * 60 * 60 * 1000)
  document.cookie = `${name}=${value};expires=${d.toUTCString()};path=/`
}

const getCookie = (name) => {
  const match = document.cookie.match(new RegExp('(^| )' + name + '=([^;]+)'))
  return match ? match[2] : null
}

const getCurrentUserId = () => props.user?.id ?? null

const resetChatState = () => {
  inputText.value = ''
  searchQuery.value = ''
  sessions.value = []
  messages.value = []
  currentSessionId.value = null
  mode.value = 'concise'
  isSending.value = false
}

const scrollToBottom = async () => {
  await nextTick()
  const target = chatMainRef.value?.$el ?? chatMainRef.value
  if (target) {
    target.scrollTop = target.scrollHeight
  }
}

const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms))

const syncSelectedSession = (list) => {
  return (list || []).map(session => ({
    ...session,
    selected: session.sessionId === currentSessionId.value
  }))
}

const mapHistoryToMessages = (history) => {
  return (history || []).flatMap(r => [
    { qaId: r.id, role: 'user', content: r.question },
    { qaId: r.id, role: 'ai', content: r.answer }
  ])
}

const fetchSessions = async () => {
  const userId = getCurrentUserId()
  if (!userId) return

  const res = await axios.get('/session/list', {
    params: { userId }
  })

  sessions.value = syncSelectedSession((res.data || []).sort(
    (a, b) => new Date(b.lastTime) - new Date(a.lastTime)
  ))
}

const fetchHistory = async (sessionId) => {
  const userId = getCurrentUserId()
  if (!userId) return []

  const res = await axios.get('/chat/history', {
    params: { userId, sessionId }
  })

  return res.data || []
}

const searchSessions = async () => {
  const userId = getCurrentUserId()
  if (!userId) return

  if (!searchQuery.value) return fetchSessions()

  const res = await axios.get('/session/search', {
    params: { userId, keyword: searchQuery.value }
  })

  sessions.value = syncSelectedSession((res.data || []).sort(
    (a, b) => new Date(b.lastTime) - new Date(a.lastTime)
  ))
}

const refreshSessions = async () => {
  if (searchQuery.value) {
    await searchSessions()
    return
  }

  await fetchSessions()
}

const selectSession = async (session) => {
  currentSessionId.value = session.sessionId
  setCookie('currentSessionId', session.sessionId)
  sessions.value.forEach(s => s.selected = s.sessionId === session.sessionId)

  const history = await fetchHistory(session.sessionId)
  messages.value = mapHistoryToMessages(history)

  await scrollToBottom()
}

const handleNewChat = async () => {
  currentSessionId.value = crypto.randomUUID()
  setCookie('currentSessionId', currentSessionId.value)

  messages.value = []
  await fetchSessions()
}

const handleSuggestionClick = async (question) => {
  if (isSending.value) return

  inputText.value = question
  await handleSend()
}

const ensureSession = () => {
  if (!currentSessionId.value) {
    currentSessionId.value = crypto.randomUUID()
    setCookie('currentSessionId', currentSessionId.value)
  }
}

const setMode = (nextMode) => {
  mode.value = nextMode
}

const isThinkingMessage = (msg) => {
  return msg.role === 'ai' && msg.content === '正在思考中...'
}

const openDeleteDialog = (type, payload) => {
  deleteTarget.value = { type, payload }
  deleteDialogVisible.value = true
}

const closeDeleteDialog = () => {
  deleteDialogVisible.value = false
  deleteTarget.value = null
}

const handleDeleteSession = async (session) => {
  const userId = getCurrentUserId()
  if (!userId) return

  await axios.delete(`/session/${session.sessionId}`, {
    params: { userId }
  })

  const deletingCurrent = currentSessionId.value === session.sessionId

  if (deletingCurrent) {
    currentSessionId.value = null
    setCookie('currentSessionId', '')
    messages.value = []
  }

  await refreshSessions()

  if (deletingCurrent && sessions.value.length) {
    await selectSession(sessions.value[0])
  }
}

const handleDeleteMessage = async (qaId) => {
  await axios.delete(`/chat/message/${qaId}`)

  if (!currentSessionId.value) return

  const history = await fetchHistory(currentSessionId.value)
  messages.value = mapHistoryToMessages(history)
  await refreshSessions()
  await scrollToBottom()
}

const confirmDeleteAction = async () => {
  if (!deleteTarget.value) return

  const { type, payload } = deleteTarget.value

  if (type === 'session') {
    await handleDeleteSession(payload)
  } else if (type === 'message') {
    await handleDeleteMessage(payload)
  }

  closeDeleteDialog()
}

const handleExport = () => {
  const userId = getCurrentUserId()
  if (!currentSessionId.value || !userId) return

  const url = new URL('/chat/export', axios.defaults.baseURL)
  url.search = new URLSearchParams({
    userId,
    sessionId: currentSessionId.value
  })

  window.open(url.toString(), '_blank')
}

const pollAnswerFromHistory = async (sessionId, previousLastId, question) => {
  const normalizedQuestion = question.trim()

  for (let i = 0; i < 160; i++) {
    try {
      const list = await fetchHistory(sessionId)
      const latest = list[list.length - 1]

      if (!latest) {
        await sleep(1500)
        continue
      }

      const answer = latest?.answer?.trim()
      const isNewRecord = previousLastId == null || latest.id > previousLastId
      const isMatchingQuestion = latest?.question?.trim() === normalizedQuestion

      if (answer && isNewRecord && isMatchingQuestion) {
        return answer
      }
    } catch (e) {
    }

    await sleep(1500)
  }

  throw new Error('POLL_TIMEOUT')
}

const handleInputKeydown = (event) => {
  if (event.key !== 'Enter') return

  if (event.ctrlKey) {
    return
  }

  event.preventDefault()
  handleSend()
}

const handleSend = async () => {
  if (!inputText.value.trim() || isSending.value) return

  const userId = getCurrentUserId()
  if (!userId) {
    ElMessage.warning('请先登录')
    return
  }

  ensureSession()

  const question = inputText.value
  const sessionId = currentSessionId.value
  let lastHistoryId = null

  try {
    const historyBefore = await fetchHistory(sessionId)
    lastHistoryId = historyBefore.length
      ? historyBefore[historyBefore.length - 1].id
      : null
  } catch (e) {
    lastHistoryId = null
  }

  messages.value.push({
    role: 'user',
    content: question
  })

  const aiMsg = {
    role: 'ai',
    content: '正在思考中...'
  }

  messages.value.push(aiMsg)

  inputText.value = ''
  isSending.value = true
  await scrollToBottom()

  const url = new URL('/chat/send', axios.defaults.baseURL)
  url.search = new URLSearchParams({
    userId,
    sessionId,
    question,
    mode: mode.value
  })

  const controller = new AbortController()
  const timeoutId = setTimeout(() => controller.abort(), 240000)
  let shouldAbortRequest = true

  try {
    const requestAnswer = async () => {
      const response = await fetch(url.toString(), {
        method: 'GET',
        headers: {
          Accept: 'text/plain'
        },
        signal: controller.signal
      })

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }

      return (await response.text()).trim()
    }

    const requestTask = requestAnswer()
    const pollTask = pollAnswerFromHistory(sessionId, lastHistoryId, question)

    const { text, source } = await Promise.race([
      requestTask.then(text => ({ text, source: 'request' })),
      pollTask.then(text => ({ text, source: 'history' }))
    ])

    aiMsg.content = text || '[空响应]'
    shouldAbortRequest = source !== 'history'

    if (source === 'history') {
      requestTask.catch(() => {})
    }

    try {
      const history = await fetchHistory(sessionId)
      if (history.length) {
        messages.value = mapHistoryToMessages(history)
      }
    } catch (e) {
    }

    await scrollToBottom()
  } catch (e) {
    aiMsg.content = e?.name === 'AbortError' ? '[等待超时]' : '[请求失败]'
    await scrollToBottom()
  } finally {
    clearTimeout(timeoutId)
    if (shouldAbortRequest) {
      controller.abort()
    }
    isSending.value = false
  }

  await refreshSessions()
  await scrollToBottom()
}

const initializeChatData = async () => {
  resetChatState()

  const saved = getCookie('currentSessionId')
  if (saved) {
    currentSessionId.value = saved

    try {
      const history = await fetchHistory(saved)
      messages.value = mapHistoryToMessages(history)
    } catch (e) {
      console.log('恢复会话失败')
    }
  }

  await fetchSessions()
  await scrollToBottom()
}

onMounted(async () => {
  await initializeChatData()
})
</script>

<style scoped>
.main-layout {
  height: 100vh;
  overflow: hidden;
}

.sidebar {
  background-color: #f7f7f9;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #e0e0e0;
  height: 100%;
}

.logo-section {
  padding: 0 0 0 24px;
  display: flex;
  align-items: center;
  border-bottom: 1px solid #e0e0e0;
}

.logo-img {
  height: 120px;
  margin-top: -4px;
  margin-right: -5px;
}

.brand-name {
  font-size: 32px;
  color: #1b1f37;
  font-family: freescpt, serif;
  margin-left: 12px;
}

.new-chat-wrapper {
  padding: 16px;
}

.new-chat-btn {
  width: 100%;
  height: 40px;
  border-radius: 8px;
}

.new-chat-btn :deep(.el-icon) {
  margin-right: 4px;
}

.new-chat-icon {
  font-weight: 800;
  transform: scale(1.12);
}

.search-wrapper {
  padding: 0 16px 14px;
  display: flex;
  flex-direction: column;
}

.search-wrapper :deep(.el-input__wrapper) {
  border-radius: 10px;
  background: #fff;
  box-shadow: none;
  padding: 6px 10px;
  border: 1px solid #e5e7eb;
  transition: all 0.2s ease;
}

.search-wrapper :deep(.el-input__wrapper:hover) {
  border-color: #cbd5e1;
}

.search-wrapper :deep(.el-input__wrapper.is-focus) {
  border-color: #0051a1;
  box-shadow: 0 0 0 3px rgba(0, 81, 161, 0.12);
}

.search-wrapper :deep(input) {
  font-size: 13px;
}

.menu-label {
  padding: 0 24px 10px;
  font-size: 12px;
  color: #999;
}

.history-menu {
  border-right: none;
  background: transparent;
  flex: 1;
  overflow-y: auto;
}

.history-menu :deep(.el-menu-item) {
  margin: 2px 12px;
  min-height: 28px;
  line-height: 28px;
  border-radius: 5px;
  padding: 0 12px;
}

.session-item-content {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.session-item-main {
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
}

.session-title {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.history-menu :deep(.el-menu-item.selected) {
  background-color: #0051a1;
  color: #fcfcfc;
}

.icon-action {
  width: 22px;
  height: 22px;
  border: none;
  border-radius: 5px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  color: inherit;
  cursor: pointer;
  opacity: 0;
  flex-shrink: 0;
  transition: background-color 0.2s ease, opacity 0.2s ease, color 0.2s ease;
}

.history-menu :deep(.el-menu-item:hover) .session-delete-btn,
.history-menu :deep(.el-menu-item.selected) .session-delete-btn,
.message-item:hover .message-delete-btn {
  opacity: 1;
}

.icon-action:hover {
  background: rgba(0, 0, 0, 0.08);
}

.history-menu :deep(.el-menu-item.selected) .icon-action:hover {
  background: rgba(255, 255, 255, 0.18);
}

.user-info {
  padding: 14px 16px;
  border-top: 1px solid #e0e0e0;
  background: #fafafa;
}

.user-info-inner {
  display: flex;
  align-items: center;
  gap: 12px;
}

.user-avatar {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
  background: #ddd;
}

.user-meta {
  display: flex;
  flex-direction: column;
  min-width: 0;
  flex: 1;
}

.user-name {
  font-size: 14px;
  font-weight: 600;
  color: #1b1f37;
  line-height: 1.2;
}

.user-desc {
  font-size: 12px;
  color: #888;
  margin-top: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.logout-btn {
  width: 32px;
  height: 32px;
  border: none;
  border-radius: 10px;
  background: #eef3f8;
  color: #52606d;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}

.logout-btn:hover {
  background: #dfe9f3;
  color: #0051a1;
}

.header {
  background: #fcfcfc;
  border-bottom: 1px solid #e6e6e6;
  position: relative;
  display: flex;
  align-items: center;
  padding: 0 20px;
  min-height: 60px;
  box-sizing: border-box;
}

.header-title {
  position: absolute;
  left: calc(50% - 24px);
  transform: translateX(-50%);
  color: #1b1f37;
  font-size: 20px;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: 0.01em;
}

.chat-shell {
  position: relative;
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  height: 100%;
  overflow: hidden;
}

.chat-main {
  flex: 1;
  min-height: 0;
  background: #f5f7fa;
  padding: 18px 20px 72px;
  overflow-y: auto;
}

.question-suggestions {
  max-width: 980px;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.floating-suggestions {
  position: absolute;
  left: 50%;
  bottom: 108px;
  transform: translateX(-50%);
  width: min(980px, calc(100% - 40px));
  z-index: 4;
  pointer-events: none;
}

.floating-suggestions .suggestion-chip {
  pointer-events: auto;
}

.suggestion-chip {
  min-height: 34px;
  padding: 0 14px;
  border: 1px solid rgba(0, 81, 161, 0.12);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.92);
  color: #345;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 6px 14px rgba(32, 63, 96, 0.06);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, color 0.2s ease;
}

.suggestion-chip:hover {
  transform: translateY(-1px);
  border-color: rgba(0, 81, 161, 0.28);
  box-shadow: 0 10px 18px rgba(32, 63, 96, 0.1);
  color: #0051a1;
}

.message-list {
  max-width: 800px;
  margin: 0 auto;
}

.message-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 24px;
}

.message-item.user {
  justify-content: flex-end;
}

.message-delete-btn {
  margin-top: 6px;
  color: #7b8794;
}

.bubble {
  padding: 14px 18px;
  border-radius: 16px;
  background: #fcfcfc;
  max-width: 70%;
  line-height: 1.65;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.message-item.user .bubble {
  background: #0051a1;
  color: white;
}

:deep(.delete-dialog) {
  border-radius: 24px;
  overflow: hidden;
}

:deep(.delete-dialog .el-dialog) {
  border-radius: 24px;
  background: linear-gradient(180deg, #fcfdff 0%, #f4f8fc 100%);
  box-shadow: 0 24px 60px rgba(17, 45, 78, 0.18);
}

:deep(.delete-dialog .el-dialog__header) {
  display: none;
}

:deep(.delete-dialog .el-dialog__body) {
  padding: 0;
}

:deep(.delete-dialog .el-overlay-dialog) {
  display: flex;
  align-items: center;
  justify-content: center;
}

:deep(.dialog-fade-enter-active),
:deep(.dialog-fade-leave-active),
:deep(.el-overlay-dialog) {
  transition: none !important;
}

.delete-dialog-card {
  padding: 34px 32px 30px;
  text-align: center;
}

.delete-dialog-icon {
  width: 68px;
  height: 68px;
  margin: 0 auto 18px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(220, 53, 69, 0.12), rgba(220, 53, 69, 0.2));
  color: #d63d4a;
  font-size: 30px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.7);
}

.delete-dialog-title {
  margin: 0;
  color: #1b1f37;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.delete-dialog-text {
  margin: 12px auto 0;
  max-width: 320px;
  color: #66758a;
  font-size: 14px;
  line-height: 1.7;
}

.delete-dialog-actions {
  margin-top: 26px;
  display: flex;
  justify-content: center;
  gap: 14px;
}

.delete-dialog-btn {
  min-width: 118px;
  min-height: 44px;
  padding: 0 20px;
  border: none;
  border-radius: 999px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, color 0.2s ease;
}

.delete-dialog-btn:hover {
  transform: translateY(-1px);
}

.delete-dialog-btn.secondary {
  background: #e9f1f8;
  color: #456;
}

.delete-dialog-btn.secondary:hover {
  background: #dce9f5;
}

.delete-dialog-btn.danger {
  background: #d63d4a;
  color: #fff;
  box-shadow: 0 10px 20px rgba(214, 61, 74, 0.22);
}

.delete-dialog-btn.danger:hover {
  background: #c53240;
  box-shadow: 0 14px 24px rgba(214, 61, 74, 0.26);
}

.thinking-bubble {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-height: 40px;
  margin-top: 2px;
  color: #8a94a6;
}

.thinking-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
  opacity: 0.9;
  animation: thinkingPulse 1.8s ease-in-out infinite;
}

.thinking-text {
  color: #8a94a6;
  position: relative;
  top: -1px;
  left: -4px;
}

.thinking-dots {
  display: inline-flex;
  min-width: 24px;
  color: #8a94a6;
}

.thinking-dots span {
  opacity: 0;
  animation-duration: 1.6s;
  animation-iteration-count: infinite;
  animation-timing-function: steps(1, end);
}

.thinking-dots span:nth-child(1) {
  animation-name: thinkingDotOne;
}

.thinking-dots span:nth-child(2) {
  animation-name: thinkingDotTwo;
}

.thinking-dots span:nth-child(3) {
  animation-name: thinkingDotThree;
}

.avatar {
  flex-shrink: 0;
}

.message-item.ai .bubble {
  margin-left: 2px;
}

.message-item.user .bubble {
  margin-right: 2px;
}

.no-bg-avatar {
  background: transparent !important;
}

.input-footer {
  background: transparent !important;
  flex-shrink: 0;
  height: auto !important;
  min-height: 0;
  box-sizing: border-box;
  padding: 10px 20px 16px;
}

.input-box {
  max-width: 980px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  border-radius: 18px;
  background: transparent !important;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
}

.mode-switch {
  position: relative;
  display: flex;
  flex-shrink: 0;
  gap: 2px;
  padding: 2px;
  border-radius: 999px;
  background: rgba(0, 81, 161, 0.08);
  border: 1px solid rgba(0, 81, 161, 0.12);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

.mode-switch::before {
  content: '';
  position: absolute;
  top: 2px;
  left: 2px;
  width: calc(50% - 1px);
  height: calc(100% - 4px);
  border-radius: 999px;
  background: #0051a1;
  box-shadow: 0 8px 18px rgba(0, 81, 161, 0.22);
  transition: transform 0.24s ease;
}

.mode-switch.mode-detailed::before {
  transform: translateX(100%);
}

.mode-item {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 8px;
  justify-content: center;
  min-width: 82px;
  min-height: 42px;
  padding: 0 16px;
  border-radius: 999px;
  font-size: 14px;
  font-weight: 600;
  color: #5f6b7a;
  background: transparent;
  cursor: pointer;
  transition: color 0.2s ease;
}

.mode-item:hover {
  color: #0051a1;
}

.mode-icon {
  width: 18px;
  height: 18px;
}

.mode-item.active {
  color: #fcfcfc;
}

.mode-item.active .mode-icon {
  filter: brightness(0) invert(1);
}

.chat-input {
  flex: 1;
}

.chat-input :deep(.el-textarea__inner) {
  border-radius: 12px;
  border: 1px solid #e5e7eb;
  background: transparent;
  min-height: 42px;
  padding: 10px 14px;
  resize: none;
  transition: all 0.2s ease;
}

.chat-input :deep(.el-textarea__inner:focus) {
  background: transparent;
  border-color: #0051a1;
  box-shadow: 0 0 0 3px rgba(0, 81, 161, 0.12);
}

.send-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  justify-content: center;
  min-width: 72px;
  min-height: 42px;
  padding: 0 12px;
  border-radius: 999px;
  background: #0051a1;
  color: white;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  user-select: none;
  box-shadow: 0 6px 14px rgba(0, 81, 161, 0.25);
  transition: all 0.2s ease;
}

.action-btn-wrapper {
  display: flex;
  align-items: center;
}

.action-btn-wrapper.disabled {
  pointer-events: none;
}

.action-btn-wrapper.disabled .send-btn {
  background: #b7c3d1;
  box-shadow: none;
  cursor: not-allowed;
}

.send-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 20px rgba(0, 81, 161, 0.35);
}

.action-btn-wrapper.disabled .send-btn:hover {
  transform: none;
  box-shadow: none;
}

.send-btn:active {
  transform: scale(0.96);
}

.arrow {
  font-size: 16px;
  transition: transform 0.2s ease;
}

.send-btn:hover .send-arrow {
  transform: translateX(3px);
}

.export-btn:hover .arrow {
  transform: translateY(3px);
}

@keyframes thinkingPulse {
  0%,
  100% {
    transform: scale(0.92);
    opacity: 0.65;
  }
  50% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes thinkingDotOne {
  0%,
  24.99%,
  100% {
    opacity: 0;
  }
  25%,
  99.99% {
    opacity: 1;
  }
}

@keyframes thinkingDotTwo {
  0%,
  49.99%,
  100% {
    opacity: 0;
  }
  50%,
  99.99% {
    opacity: 1;
  }
}

@keyframes thinkingDotThree {
  0%,
  74.99%,
  100% {
    opacity: 0;
  }
  75%,
  99.99% {
    opacity: 1;
  }
}

.history-menu,
.chat-main {
  scrollbar-width: thin;
  scrollbar-color: rgba(0, 81, 161, 0.55) transparent;
}

.history-menu::-webkit-scrollbar,
.chat-main::-webkit-scrollbar {
  width: 10px;
}

.history-menu::-webkit-scrollbar-track,
.chat-main::-webkit-scrollbar-track {
  background: transparent;
}

.history-menu::-webkit-scrollbar-thumb,
.chat-main::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, rgba(0, 81, 161, 0.78), rgba(0, 81, 161, 0.48));
  border-radius: 999px;
  border: 2px solid transparent;
  background-clip: padding-box;
}

.history-menu::-webkit-scrollbar-thumb:hover,
.chat-main::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, rgba(0, 81, 161, 0.92), rgba(0, 81, 161, 0.62));
  border-radius: 999px;
  border: 2px solid transparent;
  background-clip: padding-box;
}
</style>
