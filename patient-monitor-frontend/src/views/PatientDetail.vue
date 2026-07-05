<template>
  <div class="patient-detail-wrapper">
    <!-- 页面最外层容器 -->
    <div class="nes-container with-title is-rounded main-container">
      <p class="title">📋 病人详情</p>

      <!-- 顶部导航栏 -->
      <div class="header-bar">
        <button type="button" class="nes-btn" @click="$router.back()">
          ← 返回
        </button>
      </div>

      <!-- 加载状态 -->
      <div v-if="loading" class="loading-section">
        <div class="nes-container is-dark is-centered">
          <i class="nes-icon is-large star is-spinning"></i>
          <span class="loading-text">加载中...</span>
        </div>
      </div>

      <!-- 错误提示 -->
      <div v-else-if="error" class="error-section">
        <div class="nes-container is-dark is-centered error-container">
          <p class="error-message">{{ error }}</p>
          <button type="button" class="nes-btn is-error" @click="$router.push('/')">
            返回列表
          </button>
        </div>
      </div>

      <!-- 病人详情内容 -->
      <div v-else-if="patient" class="detail-content">

        <!-- 区块一：基本信息 -->
        <section class="nes-container with-title info-section">
          <p class="title">基本资料</p>

          <div class="nes-table-responsive">
            <table class="nes-table is-bordered info-table">
              <tbody>
                <tr>
                  <td class="label-cell">姓名</td>
                  <td>{{ patient.name }}</td>
                </tr>
                <tr>
                  <td class="label-cell">年龄</td>
                  <td>{{ patient.age }} 岁</td>
                </tr>
                <tr>
                  <td class="label-cell">性别</td>
                  <td>{{ patient.gender === 'M' ? '男' : '女' }}</td>
                </tr>
                <tr>
                  <td class="label-cell">房间号</td>
                  <td>{{ patient.roomNumber }}</td>
                </tr>
                <tr>
                  <td class="label-cell">当前状态</td>
                  <td>
                    <span class="nes-badge" :class="patient.status === 'normal' ? 'is-success' : 'is-error'">
                      
                      <span :class="patient.status === 'normal' ? 'is-success' : 'is-error'">
                        {{ patient.status === 'normal' ? '正常' : '异常' }}
                      </span>
                    </span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- 异常等级单独一行 -->
          <div class="severity-row">
            <span class="severity-label">严重程度：</span>
            <span class="severity-stars">
              <span v-for="n in 5" :key="n" class="star" :class="{ active: n <= patient.severity }">★</span>
            </span>
            <span class="severity-text">× {{ patient.severity }}</span>
            <progress
              class="nes-progress"
              :class="getProgressClass(patient.severity)"
              :value="patient.severity * 20"
              max="100"
            ></progress>
          </div>
        </section>

        <!-- 区块二：最近异常记录 -->
        <section class="nes-container with-title logs-section">
          <p class="title">近期行为记录</p>

          <div v-if="selectedBehaviorType" class="filter-bar">
            <span class="filter-label">当前筛选：</span>
            <span class="filter-value">{{ selectedBehaviorType }}</span>
            <button type="button" class="nes-btn is-error filter-clear-btn" @click="clearFilter">
              清除筛选
            </button>
          </div>

          <div v-if="filteredLogs.length > 0" class="logs-container">
            <ul class="nes-list is-disc logs-list">
              <li
                v-for="(log, index) in filteredLogs"
                :key="index"
                class="log-item"
              >
                <span :class="log.isAbnormal ? 'nes-text is-error' : 'nes-text is-success'">
                  [{{ log.isAbnormal ? '异常' : '正常' }}]
                </span>
                <strong class="log-type">{{ log.behaviorType }}</strong>
                <span class="log-desc">— {{ log.description }}</span>
                <br>
                <small class="nes-text is-disabled log-time">{{ formatTime(log.recordTime) }}</small>
              </li>
            </ul>
            
            <div ref="loadMoreTrigger" class="load-more-container">
              <div v-if="loadingMore" class="load-more-loading">
                <i class="nes-icon is-small star is-spinning"></i>
                <span>加载更多...</span>
              </div>
              <div v-else-if="hasMore" class="load-more-hint">
                <span>滚动加载更多记录</span>
                <button type="button" class="nes-btn is-primary load-more-btn" @click="loadMoreLogs">
                  点击加载
                </button>
              </div>
              <div v-else class="load-more-end">
                <span>— 已加载全部记录 —</span>
              </div>
            </div>
          </div>

          <div v-else class="empty-logs">
            <div class="nes-container is-dark is-centered">
              <p class="nes-text is-disabled">{{ selectedBehaviorType ? '没有找到该类型的行为记录' : '暂无行为记录' }}</p>
            </div>
          </div>
        </section>

        <!-- 区块三：行为统计图表 -->
        <section class="chart-section">
          <h3 style="text-align: center; font-size: 16px; margin-bottom: 10px;">📈 行为统计</h3>
          
          <div class="chart-container">
            <div ref="chartRef" class="chart-wrapper"></div>
            
            <div v-show="chartLoading" class="chart-overlay">
              <div class="nes-container is-dark is-centered">
                <i class="nes-icon is-small star is-spinning"></i>
                <span class="loading-text">图表加载中...</span>
              </div>
            </div>
            
            <div v-show="chartError" class="chart-overlay">
              <div class="nes-container is-dark is-centered error-container">
                <p class="error-message">{{ chartError }}</p>
                <button type="button" class="nes-btn is-error" @click="reloadChart">
                  重新加载
                </button>
              </div>
            </div>
            
            <div v-show="chartDataEmpty" class="chart-overlay">
              <div class="nes-container is-dark is-centered">
                <p class="nes-text is-disabled">暂无行为数据</p>
              </div>
            </div>
          </div>
        </section>

        <!-- 区块四：操作区 -->
        <section class="nes-container with-title actions-section">
          <p class="title">操作</p>

          <div class="actions-row">
            <!-- 标记为正常按钮 -->
            <button
              v-if="patient.status !== 'normal'"
              type="button"
              class="nes-btn is-success action-btn"
              @click="markAsNormal"
              :disabled="updating"
            >
              ✔ 恢复正常
            </button>

            <!-- 修改等级区域 -->
            <div class="severity-control">
              <div class="severity-dropdown" @click.stop>
                <div 
                  class="dropdown-trigger" 
                  @click="toggleDropdown"
                  :class="{ disabled: updatingSeverity }"
                >
                  <span>{{ selectedSeverity }} 级</span>
                  <span class="dropdown-arrow">▼</span>
                </div>
                <div v-show="dropdownOpen" class="dropdown-options">
                  <div 
                    v-for="level in [0, 1, 2, 3, 4, 5]" 
                    :key="level"
                    class="dropdown-option"
                    :class="{ selected: level === selectedSeverity }"
                    @click="selectSeverity(level)"
                  >
                    {{ level }} 级
                  </div>
                </div>
              </div>
              <button
                type="button"
                class="nes-btn is-warning"
                @click="updateSeverity"
                :disabled="updatingSeverity || selectedSeverity === patient.severity"
              >
                修改等级
              </button>
            </div>
          </div>

          <!-- 提示消息 -->
          <div v-if="showMessage" class="message-section">
            <div class="nes-balloon from-left" :class="messageType === 'success' ? 'is-success' : 'is-error'">
              <p>{{ messageText }}</p>
            </div>
          </div>
        </section>

      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, nextTick, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'
import WebSocketService from '../utils/websocket'

const waitForEcharts = () => {
  return new Promise((resolve) => {
    const checkEcharts = () => {
      if (window.echarts) {
        resolve(window.echarts)
      } else {
        setTimeout(checkEcharts, 100)
      }
    }
    checkEcharts()
  })
}

const processLogsToChartData = (logs) => {
  if (!logs || logs.length === 0) return { categories: [], data: [] }
  const behaviorStats = {}
  logs.forEach(log => {
    const type = log.behaviorType || '未知行为'
    if (!behaviorStats[type]) {
      behaviorStats[type] = { count: 0 }
    }
    behaviorStats[type].count++
  })
  const categories = Object.keys(behaviorStats).sort((a, b) => behaviorStats[b].count - behaviorStats[a].count)
  const colors = ['#dc3545', '#fd7e14', '#ffc107', '#28a745', '#17a2b8', '#6f42c1', '#e83e8c', '#fd7e14', '#20c997', '#007bff']
  const data = categories.map((type, index) => {
    const color = colors[index % colors.length]
    return { name: type, value: behaviorStats[type].count, itemStyle: { color: color } }
  })
  return { categories, data }
}

export default {
  name: 'PatientDetail',
  setup() {
    const route = useRoute()
    const patient = ref(null)
    const loading = ref(false)
    const error = ref(null)
    const updating = ref(false)
    const updatingSeverity = ref(false)
    const selectedSeverity = ref(0)
    const showMessage = ref(false)
    const messageText = ref('')
    const messageType = ref('success')
    let messageTimer = null
    const webSocketService = WebSocketService.getInstance()
    
    const selectedBehaviorType = ref(null)
    let chartInstance = null
    const chartRef = ref(null)
    const chartLoading = ref(false)
    const chartError = ref(null)
    const chartDataEmpty = ref(false)
    const dropdownOpen = ref(false)
    
    const pageSize = 10
    const currentPage = ref(1)
    const displayedLogs = ref([])
    const loadingMore = ref(false)
    const hasMore = ref(true)
    const loadMoreTrigger = ref(null)
    
    // 生成唯一回调ID
    const callbackId = 'patient-detail-' + route.params.id + '-' + Date.now()

    const fetchPatient = async () => {
      loading.value = true
      error.value = null
      try {
        const patientId = route.params.id
        console.log('Fetching patient:', patientId)
        const [patientResponse, logsResponse] = await Promise.all([
          axios.get(`/api/patients/${patientId}`),
          axios.get(`/api/patients/${patientId}/behavior-logs`)
        ])
        console.log('Patient response:', patientResponse.data)
        console.log('Logs response length:', logsResponse.data ? logsResponse.data.length : 'null')
        const data = patientResponse.data
        patient.value = {
          ...data.patient,
          logs: data.logs || [],
          allLogs: logsResponse.data || []
        }
        console.log('Patient allLogs length:', patient.value.allLogs.length)
        if (patient.value.allLogs.length > 0) {
          console.log('First log entry:', JSON.stringify(patient.value.allLogs[0]))
        }
        selectedSeverity.value = patient.value.severity || 0
        
        loading.value = false
        resetPagination()
        loadInitialLogs()
        await nextTick()
        await reloadChart()
      } catch (err) {
        console.error('获取病人详情失败:', err)
        if (err.response && err.response.status === 404) {
          error.value = '病人不存在'
        } else {
          error.value = '加载失败，请稍后重试'
        }
        loading.value = false
      }
    }

    const displayMessage = (text, type = 'success') => {
      messageText.value = text
      messageType.value = type
      showMessage.value = true

      if (messageTimer) {
        clearTimeout(messageTimer)
      }

      messageTimer = setTimeout(() => {
        showMessage.value = false
      }, 2000)
    }

    const markAsNormal = async () => {
      updating.value = true
      try {
        const patientId = route.params.id
        await axios.put(`/api/patients/${patientId}/status`, {
          status: 'normal'
        })
        displayMessage('✅ 状态已更新', 'success')
        setTimeout(() => {
          window.location.href = '/'
        }, 1500)
      } catch (err) {
        console.error('标记失败:', err)
        displayMessage('❌ 操作失败', 'error')
      } finally {
        updating.value = false
      }
    }

    const updateSeverity = async () => {
      updatingSeverity.value = true
      try {
        const patientId = route.params.id
        await axios.put(`/api/patients/${patientId}/severity`, {
          severity: selectedSeverity.value
        })
        // 本地更新
        if (patient.value) {
          patient.value.severity = selectedSeverity.value
        }
        displayMessage('✅ 等级已更新', 'success')
      } catch (err) {
        console.error('更新等级失败:', err)
        displayMessage('❌ 更新失败', 'error')
        if (patient.value) {
          selectedSeverity.value = patient.value.severity || 0
        }
      } finally {
        updatingSeverity.value = false
      }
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

    const filteredAllLogs = computed(() => {
      if (!patient.value || !patient.value.allLogs) return []
      
      let logs = patient.value.allLogs
      
      if (selectedBehaviorType.value) {
        logs = logs.filter(log => log.behaviorType === selectedBehaviorType.value)
      }
      
      return logs
    })
    
    const filteredLogs = computed(() => {
      return displayedLogs.value
    })
    
    const resetPagination = () => {
      currentPage.value = 1
      displayedLogs.value = []
      hasMore.value = true
      loadingMore.value = false
    }
    
    const loadInitialLogs = () => {
      const filtered = filteredAllLogs.value
      const start = 0
      const end = pageSize
      displayedLogs.value = filtered.slice(start, end)
      hasMore.value = end < filtered.length
    }
    
    const loadMoreLogs = async () => {
      if (loadingMore.value || !hasMore.value) return
      
      loadingMore.value = true
      
      await nextTick()
      
      const filtered = filteredAllLogs.value
      const start = displayedLogs.value.length
      const end = start + pageSize
      
      const newLogs = filtered.slice(start, end)
      displayedLogs.value = [...displayedLogs.value, ...newLogs]
      
      hasMore.value = end < filtered.length
      loadingMore.value = false
    }
    
    watch(filteredAllLogs, () => {
      resetPagination()
      loadInitialLogs()
    }, { deep: true })

    // 清除筛选
    const clearFilter = () => {
      selectedBehaviorType.value = null
    }

    const toggleDropdown = () => {
      if (!updatingSeverity.value) {
        dropdownOpen.value = !dropdownOpen.value
      }
    }

    const selectSeverity = (level) => {
      selectedSeverity.value = level
      dropdownOpen.value = false
    }

    const closeDropdown = () => {
      dropdownOpen.value = false
    }

    const handleChartSelect = (behaviorType) => {
      if (behaviorType === selectedBehaviorType.value) {
        clearFilter()
      } else {
        selectedBehaviorType.value = behaviorType
      }
    }

    const initChart = async () => {
      chartLoading.value = true
      chartError.value = null
      chartDataEmpty.value = false
      
      try {
        const logs = patient.value?.allLogs || patient.value?.logs || []
        
        if (!logs || logs.length === 0) {
          chartDataEmpty.value = true
          chartLoading.value = false
          return
        }
        
        const echartsInstance = await waitForEcharts()
        const chartDom = chartRef.value
        
        if (!chartDom) {
          chartError.value = '图表容器初始化失败'
          chartLoading.value = false
          return
        }
        
        if (chartInstance) {
          chartInstance.dispose()
        }
        
        chartInstance = echartsInstance.init(chartDom)
        
        const chartData = processLogsToChartData(logs)

        const option = {
          title: { text: '行为统计', left: 'center', textStyle: { fontSize: 14, fontWeight: 'bold', color: '#333' } },
          tooltip: { trigger: 'item', backgroundColor: 'rgba(255,255,255,0.95)', borderColor: '#000', borderWidth: 2, textStyle: { color: '#333' }, formatter: (params) => `<strong>${params.name}</strong><br/>发生次数: <strong>${params.value}</strong> 次` },
          grid: { left: '3%', right: '4%', bottom: '15%', top: '15%', containLabel: true },
          xAxis: { type: 'category', data: chartData.categories, axisLine: { lineStyle: { color: '#000', width: 2 } }, axisLabel: { fontSize: 12, color: '#666', rotate: chartData.categories.length > 5 ? 45 : 0 }, axisTick: { show: false } },
          yAxis: { type: 'value', name: '发生次数', nameTextStyle: { fontSize: 12, color: '#666' }, axisLine: { show: true, lineStyle: { color: '#000', width: 2 } }, axisLabel: { fontSize: 12, color: '#666', formatter: (v) => Math.round(v) }, splitLine: { lineStyle: { color: '#eee', type: 'dashed' } }, minInterval: 1 },
          animation: true,
          series: [{ name: '行为统计', type: 'bar', barWidth: '50%', data: chartData.data, label: { show: true, position: 'top', fontSize: 12, fontWeight: 'bold', color: '#333' } }]
        }

        chartInstance.setOption(option)
        
        chartInstance.on('click', (params) => {
          handleChartSelect(params.name)
        })

        window.addEventListener('resize', handleResize)
        chartLoading.value = false
        
      } catch (err) {
        console.error('图表初始化失败:', err)
        chartError.value = '图表加载失败，请重试'
        chartLoading.value = false
      }
    }

    const handleResize = () => {
      if (chartInstance) chartInstance.resize()
    }

    const reloadChart = async () => {
      if (!patient.value) return
      await nextTick()
      initChart()
    }

    const handleMessage = (data) => {
      if (!patient.value) return
      
      if (Array.isArray(data)) {
        const patientId = parseInt(route.params.id)
        const updatedPatient = data.find(item => item.patient && item.patient.id === patientId)
        if (updatedPatient) {
          patient.value = {
            ...updatedPatient.patient,
            logs: updatedPatient.logs || patient.value.logs,
            allLogs: patient.value.allLogs || []
          }
          selectedSeverity.value = patient.value.severity || 0
          console.log(`病人 ${patient.value.name} 数据已更新`)
          reloadChart()
        }
      } else if (data && data.patient && data.patient.id === parseInt(route.params.id)) {
        patient.value = {
          ...data.patient,
          logs: data.logs || patient.value.logs,
          allLogs: patient.value.allLogs || []
        }
        selectedSeverity.value = patient.value.severity || 0
        reloadChart()
      } else if (data && data.behaviorType) {
        const newLog = {
          id: data.id || Date.now(),
          behaviorType: data.behaviorType,
          description: data.description || '',
          recordTime: data.recordTime || new Date().toISOString(),
          isAbnormal: data.isAbnormal || 0,
          patientId: parseInt(route.params.id)
        }
        patient.value.allLogs = patient.value.allLogs || []
        const exists = patient.value.allLogs.some(log => log.id === newLog.id)
        if (!exists) {
          patient.value.allLogs.unshift(newLog)
          console.log(`收到新行为记录: ${newLog.behaviorType}`)
          reloadChart()
        }
      }
    }

    const handleOpen = () => {
      console.log('PatientDetail WebSocket 连接已建立')
    }

    const handleClose = (event) => {
      console.log('PatientDetail WebSocket 连接已断开:', event.code, event.reason)
    }

    const handleError = (error) => {
      console.error('PatientDetail WebSocket 错误:', error)
    }

    let observer = null

    onMounted(() => {
      fetchPatient()
      
      webSocketService.subscribe({
        id: callbackId,
        onMessage: handleMessage,
        onOpen: handleOpen,
        onClose: handleClose,
        onError: handleError
      })
      
      if (!webSocketService.isConnected()) {
        webSocketService.connect()
      }
      
      document.addEventListener('click', closeDropdown)
      
      const tryInitObserver = () => {
        const logsContainer = document.querySelector('.logs-container')
        const trigger = document.querySelector('.load-more-container')
        
        if (logsContainer && trigger) {
          initObserver()
        } else {
          setTimeout(tryInitObserver, 500)
        }
      }
      
      setTimeout(tryInitObserver, 1000)
    })

    onUnmounted(() => {
      webSocketService.unsubscribe(callbackId)
      if (chartInstance) {
        chartInstance.dispose()
        chartInstance = null
      }
      window.removeEventListener('resize', handleResize)
      document.removeEventListener('click', closeDropdown)
      if (observer) {
        observer.disconnect()
        observer = null
      }
    })
    
    const initObserver = () => {
      const logsContainer = document.querySelector('.logs-container')
      observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting && hasMore.value && !loadingMore.value) {
            loadMoreLogs()
          }
        })
      }, {
        root: logsContainer,
        rootMargin: '20px',
        threshold: 0.1
      })
      
      if (loadMoreTrigger.value) {
        observer.observe(loadMoreTrigger.value)
      }
    }

    return {
      patient,
      loading,
      error,
      updating,
      updatingSeverity,
      selectedSeverity,
      showMessage,
      messageText,
      messageType,
      selectedBehaviorType,
      filteredLogs,
      clearFilter,
      markAsNormal,
      updateSeverity,
      formatTime,
      getProgressClass,
      chartRef,
      chartLoading,
      chartError,
      chartDataEmpty,
      reloadChart,
      dropdownOpen,
      toggleDropdown,
      selectSeverity,
      loadingMore,
      hasMore,
      loadMoreTrigger,
      loadMoreLogs
    }
  }
}
</script>

<style scoped>
/* PatientDetail 页面样式 - 统一使用全局像素字体 */

/* 页面最外层 */
.patient-detail-wrapper {
  max-width: 600px;
  margin: 0 auto;
  padding: 16px;
}

.main-container {
  background: #fff;
  padding: 1.5rem;
}

/* 顶部导航栏 */
.header-bar {
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 4px solid #000;
}

/* 加载状态 */
.loading-section {
  text-align: center;
  padding: 2rem;
}

.loading-section .nes-container {
  display: inline-flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
}

.loading-text {
  animation: blink 1.5s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.is-spinning {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* 错误提示 */
.error-section {
  padding: 2rem;
}

.error-container {
  text-align: center;
  padding: 1.5rem;
}

/* 详情内容 */
.detail-content {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  overflow: visible !important;
}

.detail-content .nes-container {
  margin: 0;
  overflow: visible !important;
}

/* 基本信息区块 */
.info-table {
  width: 100%;
  margin-bottom: 1rem;
}

.info-table td {
  padding: 0.5rem;
}

.label-cell {
  width: 30%;
  font-weight: bold;
  background: #f5f5f5;
}

.severity-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  padding: 0.75rem;
  background: #f5f5f5;
  border: 2px solid #000;
}

.severity-stars {
  display: flex;
  gap: 0.125rem;
}

.star {
  color: #ccc;
}

.star.active {
  color: #f7d51d;
  text-shadow: 2px 2px 0px #000;
}

.severity-row .nes-progress {
  flex: 1;
  min-width: 100px;
  max-width: 200px;
  height: 1rem;
}

/* 行为记录区块 */
.filter-bar {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
  padding: 0.5rem;
  background: #fff3cd;
  border: 2px solid #ffeeba;
  border-radius: 4px;
}

.filter-label {
  font-weight: bold;
  color: #856404;
}

.filter-value {
  font-weight: bold;
  color: #dc3545;
  padding: 0 0.5rem;
}

.filter-clear-btn {
  font-size: 0.875rem;
  padding: 0.25rem 0.5rem;
}

.logs-container {
  max-height: 50vh;
  overflow-y: auto;
  padding: 0.5rem;
}

.logs-list li {
  padding: 0.5rem 0;
  border-bottom: 2px dashed #ccc;
}

.logs-list li:last-child {
  border-bottom: none;
}

.log-time {
  display: block;
  margin-top: 0.25rem;
}

.empty-logs .nes-container {
  padding: 1rem;
}

.load-more-container {
  padding: 0.75rem;
  text-align: center;
  border-top: 2px dashed #ccc;
  margin-top: 0.5rem;
}

.load-more-loading {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: #007bff;
  font-size: 0.875rem;
}

.load-more-hint {
  color: #6c757d;
  font-size: 0.875rem;
  font-style: italic;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.load-more-btn {
  font-size: 0.875rem;
  padding: 0.25rem 1rem;
}

.load-more-end {
  color: #adb5bd;
  font-size: 0.875rem;
}

/* 图表区块 */
.chart-section {
  background: #fafafa;
  padding: 0.5rem;
}

.chart-container {
  position: relative;
  width: 100%;
  height: 400px;
  min-height: 400px;
}

.chart-wrapper {
  width: 100%;
  height: 100%;
  background: #fff;
  border: 1px solid #ddd;
}

.chart-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.9);
  z-index: 10;
}

.chart-overlay .nes-container {
  display: inline-flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.5rem;
}

/* 操作区块 */
.main-container {
  overflow: visible !important;
}

.actions-section {
  overflow: visible !important;
  position: relative !important;
}

.actions-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.severity-control {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  position: relative;
  z-index: 100;
}

.severity-dropdown {
  position: relative;
  min-width: 100px;
  z-index: 100;
}

.dropdown-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  border: 2px solid #000;
  border-radius: 4px;
  background: #fff;
  color: #333;
  cursor: pointer;
  box-shadow: 3px 3px 0px #000;
  transition: all 0.1s;
}

.dropdown-trigger:hover:not(.disabled) {
  box-shadow: 2px 2px 0px #000;
  transform: translate(1px, 1px);
}

.dropdown-trigger.disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.dropdown-arrow {
  font-size: 0.625rem;
  margin-left: 0.5rem;
}

.dropdown-options {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  min-width: 100%;
  background: #fff;
  border: 2px solid #000;
  border-radius: 4px;
  box-shadow: 4px 4px 0px #000;
  z-index: 1000;
  overflow: hidden;
}

.dropdown-option {
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  color: #333;
  cursor: pointer;
  transition: all 0.1s;
}

.dropdown-option:hover {
  background: #f0f0f0;
}

.dropdown-option.selected {
  background: #92cc41;
  color: #fff;
}

/* 提示消息 */
.message-section {
  margin-top: 1rem;
}

.message-section .nes-balloon {
  padding: 0.75rem 1rem;
  display: inline-block;
}

.message-section .nes-balloon.is-success {
  background: #92cc41;
  border-color: #76c442;
}

.message-section .nes-balloon.is-error {
  background: #e76e55;
  border-color: #ce372b;
}

/* 响应式 */
@media screen and (max-width: 480px) {
  .patient-detail-wrapper {
    padding: 8px;
  }

  .main-container {
    padding: 1rem;
  }

  .actions-row {
    flex-direction: column;
    align-items: stretch;
  }

  .action-btn {
    width: 100%;
  }

  .severity-control {
    width: 100%;
    justify-content: space-between;
  }

  .severity-control .nes-select {
    flex: 1;
  }

  .severity-control .nes-btn {
    flex-shrink: 0;
  }

  .severity-row {
    flex-direction: column;
    align-items: flex-start;
  }

  .severity-row .nes-progress {
    width: 100%;
    max-width: none;
  }
}

/* 触摸设备优化 */
@media (hover: none) and (pointer: coarse) {
  .nes-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0px #000 !important;
  }
}
</style>
