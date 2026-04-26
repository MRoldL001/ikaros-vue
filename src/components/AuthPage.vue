<template>
  <div class="auth-page">
    <div class="auth-panel">
      <div class="auth-brand">
        <img src="/icon/neusoft.svg" alt="Logo" class="auth-logo" />
        <div class="auth-brand-copy">
          <span class="auth-brand-name">Ikaros</span>
          <span class="auth-brand-subtitle">东软 AI 登陆系统</span>
        </div>
      </div>

      <div class="auth-card">
        <div class="auth-mode-switch" :class="`mode-${authMode}`">
          <button
            type="button"
            class="auth-mode-btn"
            :class="{ active: authMode === 'login' }"
            @click="setAuthMode('login')"
          >
            登录
          </button>
          <button
            type="button"
            class="auth-mode-btn"
            :class="{ active: authMode === 'register' }"
            @click="setAuthMode('register')"
          >
            注册
          </button>
        </div>

        <div class="auth-copy">
          <h1>{{ authMode === 'login' ? '登录 Ikaros' : '创建账号' }}</h1>
          <p>{{ authMode === 'login' ? '登录账号以保存会话记录' : '创建账号以使用' }}</p>
        </div>

        <form class="auth-form" @submit.prevent="authMode === 'login' ? handleLogin() : handleRegister()">
          <el-input
            v-model="authForm.username"
            placeholder="请输入用户名"
            size="large"
            :prefix-icon="User"
          />
          <el-input
            v-model="authForm.password"
            type="password"
            show-password
            placeholder="请输入密码"
            size="large"
            :prefix-icon="Lock"
          />
          <el-input
            v-if="authMode === 'register'"
            v-model="authForm.confirmPassword"
            type="password"
            show-password
            placeholder="请再次输入密码"
            size="large"
            :prefix-icon="Lock"
          />

          <button class="auth-submit" type="submit" :disabled="isAuthenticating">
            <span>{{ isAuthenticating ? '提交中' : authMode === 'login' ? '进入系统' : '完成注册' }}</span>
            <span class="auth-submit-arrow">➜</span>
          </button>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
import { ElMessage } from 'element-plus'
import { User, Lock } from '@element-plus/icons-vue'

const emit = defineEmits(['authenticated'])

const authMode = ref('login')
const isAuthenticating = ref(false)
const authForm = ref({
  username: '',
  password: '',
  confirmPassword: ''
})

const setAuthMode = (nextMode) => {
  authMode.value = nextMode
}

const handleLogin = async () => {
  if (!authForm.value.username.trim() || !authForm.value.password) {
    ElMessage.warning('请输入用户名和密码')
    return
  }

  isAuthenticating.value = true

  try {
    const res = await axios.post('/user/login', {
      username: authForm.value.username.trim(),
      password: authForm.value.password
    })

    if (res.data?.code !== 200 || !res.data?.userId) {
      ElMessage.error(res.data?.msg || '登录失败')
      return
    }

    authForm.value.password = ''
    authForm.value.confirmPassword = ''
    emit('authenticated', {
      id: res.data.userId,
      username: authForm.value.username.trim()
    })
    ElMessage.success('登录成功')
  } catch (e) {
    ElMessage.error('登录请求失败')
  } finally {
    isAuthenticating.value = false
  }
}

const handleRegister = async () => {
  if (!authForm.value.username.trim() || !authForm.value.password || !authForm.value.confirmPassword) {
    ElMessage.warning('请先填写完整信息')
    return
  }

  if (authForm.value.password !== authForm.value.confirmPassword) {
    ElMessage.warning('两次输入的密码不一致')
    return
  }

  isAuthenticating.value = true

  try {
    const res = await axios.post('/user/register', {
      username: authForm.value.username.trim(),
      password: authForm.value.password
    })

    if (res.data?.code !== 200) {
      ElMessage.error(res.data?.msg || '注册失败')
      return
    }

    ElMessage.success('注册成功，请登录')
    authMode.value = 'login'
    authForm.value.password = ''
    authForm.value.confirmPassword = ''
  } catch (e) {
    ElMessage.error('注册请求失败')
  } finally {
    isAuthenticating.value = false
  }
}
</script>

<style scoped>
.auth-page {
  min-height: 100vh;
  padding: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  overflow: hidden;
  background:
    radial-gradient(circle at top left, rgba(0, 81, 161, 0.18), transparent 34%),
    radial-gradient(circle at bottom right, rgba(13, 148, 136, 0.16), transparent 28%),
    linear-gradient(135deg, #eef5fb 0%, #f8fbfd 44%, #eef3f8 100%);
}

.auth-panel {
  width: min(1040px, 100%);
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 20px;
  align-items: stretch;
  max-height: calc(100vh - 40px);
}

.auth-brand {
  padding: 34px 32px;
  border-radius: 26px;
  background: linear-gradient(145deg, #0d3f73 0%, #0051a1 52%, #0f7a86 100%);
  color: #fff;
  box-shadow: 0 24px 60px rgba(0, 54, 107, 0.22);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 360px;
  position: relative;
  overflow: hidden;
}

.auth-brand::after {
  content: '';
  position: absolute;
  inset: auto -80px -80px auto;
  width: 220px;
  height: 220px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.08);
}

.auth-logo {
  transform: translateY(-60px);
  width: 200px;
  height: auto;
}

.auth-brand-copy {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: auto;
}

.auth-brand-name {
  font-family: freescpt, serif;
  font-size: 88px;
  line-height: 0.95;
}

.auth-brand-subtitle {
  font-size: 16px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.78);
  font-family: "Times New Roman", "Georgia", serif;
  font-weight: 600;
}

.auth-card {
  padding: 24px;
  border-radius: 26px;
  background: rgba(255, 255, 255, 0.92);
  border: 1px solid rgba(0, 81, 161, 0.08);
  box-shadow: 0 22px 50px rgba(34, 53, 79, 0.08);
  backdrop-filter: blur(16px);
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 360px;
}

.auth-mode-switch {
  position: relative;
  width: 172px;
  display: flex;
  gap: 0;
  padding: 4px;
  border-radius: 999px;
  background: #edf3f8;
  box-sizing: border-box;
}

.auth-mode-switch::before {
  content: '';
  position: absolute;
  top: 4px;
  left: 4px;
  width: 82px;
  height: 36px;
  border-radius: 999px;
  background: #0051a1;
  box-shadow: 0 10px 20px rgba(0, 81, 161, 0.22);
  transition: transform 0.24s ease;
}

.auth-mode-switch.mode-register::before {
  transform: translateX(82px);
}

.auth-mode-btn {
  position: relative;
  z-index: 1;
  width: 80px;
  height: 36px;
  padding: 0;
  flex: 0 0 80px;
  border: none;
  border-radius: 999px;
  background: transparent;
  color: #607182;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.auth-mode-btn.active {
  color: #fff;
}

.auth-copy {
  margin: 18px 0 16px;
}

.auth-copy h1 {
  margin: 0;
  font-size: 30px;
  line-height: 1.05;
  color: #1b2b3b;
}

.auth-copy p {
  margin: 10px 0 0;
  font-size: 14px;
  line-height: 1.6;
  color: #678;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.auth-submit {
  margin-top: 6px;
  min-height: 44px;
  padding: 0 18px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #0051a1 0%, #0c6bb9 100%);
  color: #fff;
  font-size: 15px;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  cursor: pointer;
  box-shadow: 0 14px 28px rgba(0, 81, 161, 0.22);
  transition: transform 0.2s ease, box-shadow 0.2s ease, opacity 0.2s ease;
}

.auth-submit:hover {
  transform: translateY(-1px);
  box-shadow: 0 18px 32px rgba(0, 81, 161, 0.28);
}

.auth-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.auth-submit-arrow {
  font-size: 16px;
}

@media (max-width: 900px) {
  .auth-page {
    padding: 14px;
    overflow-y: auto;
  }

  .auth-panel {
    grid-template-columns: 1fr;
    max-height: none;
  }

  .auth-brand {
    min-height: 220px;
    padding: 24px 22px;
  }

  .auth-card {
    min-height: auto;
    padding: 20px;
  }
}
</style>
