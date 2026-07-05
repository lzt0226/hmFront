<template>
  <div class="patient-list-wrapper">
    <!-- 页面最外层容器 -->
    <div class="nes-container with-title is-rounded main-container">
      <p class="title">🏥 异常病人监测</p>

      <!-- 顶部工具栏 -->
      <div class="toolbar">
        <button
          type="button"
          class="nes-btn is-primary"
          @click="fetchPatients"
          :disabled="loading"
        >
          刷新
        </button>
        <span class="nes-text is-primary patient-count">
          当前异常人数：{{ patients.length }} 人
        </span>
      </div>

      <!-- 加载状态 -->
      <div v-if="loading" class="loading-section">
        <div class="nes-container is-dark is-centered">
          <span class="loading-text">加载中...</span>
        </div>
      </div>

      <!-- 无异常病人提示 -->
      <div v-else-if="!loading && patients.length === 0" class="empty-section">
        <div class="nes-container is-centered empty-container">
          <div class="nes-balloon from-left">
            <p> 当前无异常病人</p>
          </div>
        </div>
      </div>

      <!-- 病人列表 -->
      <div v-else class="patient-list">
        <div
          v-for="item in patients"
          :key="item.recordId"
          class="nes-container"
          :class="{
            'is-dark': item.patient.severity >= 4,
            'is-clickable': true
          }"
          @click="navigateToDetail(item.patient.id)"
        >
          <div class="patient-row">
            <!-- 左侧：病人基本信息 -->
            <div class="patient-info">
              <div class="info-header">
                <span class="patient-name">{{ item.patient.name }}</span>
                <span class="nes-badge is-splited room-badge">
                  <span class="is-dark">病房号</span>
                  <span class="is-success">{{ item.patient.roomNumber }}</span>
                </span>
              </div>

              <div class="severity-section">
                <div class="severity-stars">
                  <span
                    v-for="n in 5"
                    :key="n"
                    class="star"
                    :class="{ active: n <= item.patient.severity }"
                  >★</span>
                </div>
                <progress
                  class="nes-progress"
                  :class="getProgressClass(item.patient.severity)"
                  :value="item.patient.severity * 20"
                  max="100"
                ></progress>
              </div>

              <div class="patient-meta">
                <span class="nes-text is-disabled">
                  {{ item.patient.age }}岁 · {{ item.patient.gender === 'M' ? '男' : '女' }}
                </span>
              </div>
            </div>

            <!-- 右侧：最近异常描述 -->
            <div class="patient-log" v-if="item.logs && item.logs.length > 0">
              <div class="medical-alert-card">
                <div class="alert-header">
                  <span class="alert-icon">{{ getAlertIcon(item.patient.severity) }}</span>
                  <span class="alert-type">{{ item.logs[0].behaviorType }}</span>
                </div>
                <div class="alert-body">
                  <p class="alert-desc">{{ item.logs[0].description }}</p>
                </div>
                <div class="alert-footer">
                  <span class="alert-time">{{ formatTime(item.logs[0].recordTime) }}</span>
                  <span class="alert-badge" :class="getAlertBadgeClass(item.patient.severity)">
                    {{ getAlertLevel(item.patient.severity) }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'
import WebSocketService from '../utils/websocket'

export default {
  name: 'PatientList',
  setup() {
    const router = useRouter()
    const patients = ref([])
    const loading = ref(false)
    const webSocketService = WebSocketService.getInstance()
    
    // 生成唯一回调ID
    const callbackId = 'patient-list-' + Date.now()

    const fetchPatients = async () => {
      loading.value = true
      try {
        const response = await axios.get('/api/patients/abnormal')
        patients.value = response.data || []
      } catch (error) {
        console.error('获取异常病人数据失败:', error)
        patients.value = []
      } finally {
        loading.value = false
      }
    }

    const navigateToDetail = (patientId) => {
      router.push(`/patient/${patientId}`)
    }

    const formatTime = (time) => {
      if (!time) return ''
      const date = new Date(time)
      return date.toLocaleString('zh-CN', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit'
      })
    }

    const getProgressClass = (severity) => {
      if (severity >= 4) return 'is-error'
      if (severity >= 2) return 'is-warning'
      return 'is-success'
    }

    const getAlertIcon = (severity) => {
      if (severity >= 4) return '🔴'
      if (severity >= 3) return '🟠'
      if (severity >= 2) return '🟡'
      return '🟢'
    }

    const getAlertLevel = (severity) => {
      if (severity >= 4) return '危重'
      if (severity >= 3) return '严重'
      if (severity >= 2) return '中度'
      return '轻度'
    }

    const getAlertBadgeClass = (severity) => {
      if (severity >= 4) return 'badge-critical'
      if (severity >= 3) return 'badge-severe'
      if (severity >= 2) return 'badge-moderate'
      return 'badge-mild'
    }

    // WebSocket 消息处理回调 - 堆叠显示新状态变化
    const handleMessage = (data) => {
      if (Array.isArray(data)) {
        // 如果是首次加载或数据为空，直接使用返回的数据
        if (patients.value.length === 0) {
          patients.value = data.map(item => ({
            ...item,
            recordId: item.patient.id + '-' + Date.now() + '-' + Math.random().toString(36).substr(2, 9)
          }))
        } else {
          // 将新数据插入到列表顶部
          const newRecords = data.map(item => ({
            ...item,
            recordId: item.patient.id + '-' + Date.now() + '-' + Math.random().toString(36).substr(2, 9)
          }))
          patients.value = [...newRecords, ...patients.value]
        }
        console.log('WebSocket 更新异常病人列表，共', patients.value.length, '条记录')
      } else if (data && data.patient) {
        // 如果是单条记录推送，直接插入到顶部
        const newRecord = {
          ...data,
          recordId: data.patient.id + '-' + Date.now() + '-' + Math.random().toString(36).substr(2, 9)
        }
        patients.value.unshift(newRecord)
        console.log('WebSocket 收到新状态变化，插入到顶部，当前共', patients.value.length, '条记录')
      }
    }

    const handleOpen = () => {
      console.log('PatientList WebSocket 连接已建立')
    }

    const handleClose = (event) => {
      console.log('PatientList WebSocket 连接已断开:', event.code, event.reason)
    }

    const handleError = (error) => {
      console.error('PatientList WebSocket 错误:', error)
    }

    onMounted(() => {
      fetchPatients()
      
      // 注册 WebSocket 回调
      webSocketService.subscribe({
        id: callbackId,
        onMessage: handleMessage,
        onOpen: handleOpen,
        onClose: handleClose,
        onError: handleError
      })
      
      // 如果还没有连接，触发连接
      if (!webSocketService.isConnected()) {
        webSocketService.connect()
      }
    })

    onUnmounted(() => {
      // 取消注册回调
      webSocketService.unsubscribe(callbackId)
    })

    return {
      patients,
      loading,
      fetchPatients,
      navigateToDetail,
      formatTime,
      getProgressClass,
      getAlertIcon,
      getAlertLevel,
      getAlertBadgeClass
    }
  }
}
</script>

<style scoped>
/* PatientList 页面样式 - 统一使用全局像素字体 */

/* 页面最外层 */
.patient-list-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px;
}

.main-container {
  background: #fff;
  padding: 1.5rem;
}

/* 工具栏 */
.toolbar {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 4px solid #000;
}

/* 加载状态 */
.loading-section {
  text-align: center;
  padding: 2rem;
}

.loading-text {
  animation: blink 1.5s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

/* 无异常提示 */
.empty-section {
  padding: 2rem;
}

.empty-container {
  display: inline-block;
  padding: 1.5rem;
}

/* 病人列表 */
.patient-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.patient-list > .nes-container {
  padding: 1rem;
  margin-bottom: 0;
  transition: transform 0.1s;
}

.patient-list > .nes-container.is-dark {
  background: #e30808;
  color: #fff;
}

/* 深色背景下的文本颜色优化 */
.patient-list > .nes-container.is-dark .nes-text.is-disabled {
  color: #b0b0b0; /* 提高灰色文本的亮度，确保可读性 */
}

/* 深色背景下的医疗卡片样式优化 */
.patient-list > .nes-container.is-dark .medical-alert-card {
  border-color: #fff;
  background: rgba(0, 0, 0, 0.3);
}

.patient-list > .nes-container.is-dark .alert-type {
  color: #fff;
}

.patient-list > .nes-container.is-dark .alert-desc {
  color: #ddd;
}

.patient-list > .nes-container.is-dark .alert-time {
  color: #bbb;
}

/* 深色背景下的徽章样式优化 */
.patient-list > .nes-container.is-dark .nes-badge {
  box-shadow: 2px 2px 0px #fff;
}

/* 深色背景下的星星样式优化 */
.patient-list > .nes-container.is-dark .star {
  color: #666;
}

.patient-list > .nes-container.is-dark .star.active {
  color: #f7d51d;
  text-shadow: 2px 2px 0px #000;
}

/* 深色背景下的进度条样式优化 */
.patient-list > .nes-container.is-dark .nes-progress {
  box-shadow: 2px 2px 0px #fff;
}

.patient-list > .nes-container.is-clickable {
  cursor: pointer;
}

.patient-list > .nes-container.is-clickable:active {
  transform: translateY(2px);
}

/* 左右两列布局 */
.patient-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

/* 左侧：病人信息 */
.patient-info {
  flex: 1;
  min-width: 200px;
}

.info-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
  flex-wrap: wrap;
}

.room-badge {
  font-size: 0.75rem;
}

/* 异常等级 */
.severity-section {
  margin-bottom: 0.5rem;
}

.severity-stars {
  display: flex;
  gap: 0.25rem;
  margin-bottom: 0.5rem;
}

.star {
  color: #ccc;
}

.star.active {
  color: #f7d51d;
  text-shadow: 2px 2px 0px #000;
}

.nes-progress {
  height: 1rem;
  width: 100%;
  max-width: 200px;
}

/* 右侧：异常描述 */
.patient-log {
  flex: 1;
  min-width: 200px;
  display: flex;
  align-items: flex-start;
}

/* 医疗告警卡片样式 */
.medical-alert-card {
  width: 100%;
  padding: 0.875rem;
  border: 3px solid #000;
  border-radius: 8px;
  background: #f8f9fa;
  box-shadow: 4px 4px 0px #000;
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.alert-header {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #000;
}

.alert-icon {
  font-size: 1.5rem;
}

.alert-type {
  font-weight: bold;
  color: #333;
  font-size: 1.1rem;
}

.alert-body {
  padding: 0.25rem 0;
}

.alert-desc {
  color: #555;
  font-size: 1rem;
  line-height: 1.5;
  margin: 0;
}

.alert-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 0.5rem;
  border-top: 2px dashed #000;
}

.alert-time {
  font-size: 0.85rem;
  color: #888;
}

.alert-badge {
  font-size: 0.85rem;
  padding: 3px 10px;
  border-radius: 4px;
  font-weight: bold;
}

.badge-critical {
  background: #dc3545;
  color: #fff;
  border: 2px solid #000;
}

.badge-severe {
  background: #fd7e14;
  color: #fff;
  border: 2px solid #000;
}

.badge-moderate {
  background: #ffc107;
  color: #333;
  border: 2px solid #000;
}

.badge-mild {
  background: #28a745;
  color: #fff;
  border: 2px solid #000;
}

/* 响应式：小屏幕上下堆叠 */
@media screen and (max-width: 600px) {
  .patient-list-wrapper {
    padding: 8px;
  }

  .main-container {
    padding: 1rem;
  }

  .toolbar {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.75rem;
  }

  .patient-row {
    flex-direction: column;
  }

  .patient-info,
  .patient-log {
    min-width: 100%;
  }

  .patient-log {
    margin-top: 0.5rem;
  }
}

/* 触摸设备优化 */
@media (hover: none) and (pointer: coarse) {
  .patient-list > .nes-container:hover {
    transform: none;
  }
}
</style>
