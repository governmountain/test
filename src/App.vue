<template>
  <div class="app-container">
    <h1 class="title">虚拟列表组件演示</h1>
    <p class="subtitle">支持超大列表优化显示，只渲染可见区域的条目</p>
    
    <div class="controls">
      <div class="info-panel">
        <div class="info-item">
          <span class="label">总数据量:</span>
          <span class="value">{{ items.length }} 条</span>
        </div>
        <div class="info-item">
          <span class="label">已选择:</span>
          <span class="value">{{ selectedCount }} 条</span>
        </div>
      </div>
      
      <div class="action-buttons">
        <button class="btn btn-primary" @click="selectAll">全选 (Ctrl+A)</button>
        <button class="btn btn-secondary" @click="clearSelection">取消选择 (Esc)</button>
      </div>
    </div>
    
    <div class="list-container">
      <VirtualList
        ref="virtualListRef"
        :items="items"
        :item-height="50"
        :height="500"
        v-model:selectedIndices="selectedIndices"
        @selection-change="handleSelectionChange"
      >
        <template #default="{ item, selected }">
          <div class="custom-item" :class="{ 'is-selected': selected }">
            <div class="item-checkbox">
              <div class="checkbox" :class="{ 'checked': selected }">
                <svg v-if="selected" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
                  <polyline points="20 6 9 17 4 12"></polyline>
                </svg>
              </div>
            </div>
            <div class="item-content">
              <div class="item-id">{{ item.id }}</div>
              <div class="item-name">{{ item.name }}</div>
            </div>
            <div class="item-extra">
              IDX: {{ item.index }}
            </div>
          </div>
        </template>
      </VirtualList>
    </div>
    
    <div class="selected-items" v-if="selectedCount > 0">
      <h3>已选择的项目 ({{ selectedCount }}):</h3>
      <div class="selected-list">
        <span 
          v-for="index in Array.from(selectedIndices).sort((a, b) => a - b)" 
          :key="index"
          class="selected-badge"
        >
          {{ index + 1 }}
        </span>
      </div>
    </div>
    
    <div class="instructions">
      <h3>操作说明:</h3>
      <ul>
        <li><kbd>Ctrl+A</kbd> 全选所有条目</li>
        <li><kbd>↑</kbd> <kbd>↓</kbd> 方向键上下移动选择（自动滚动到可视区）</li>
        <li><kbd>Shift+↑</kbd> <kbd>Shift+↓</kbd> 范围选择</li>
        <li><kbd>Shift+鼠标点击</kbd> 从锚点到点击位置范围选择</li>
        <li><kbd>Ctrl+鼠标点击</kbd> 多选/取消单个条目</li>
        <li><kbd>Esc</kbd> 取消所有选择</li>
        <li><kbd>Home</kbd> 跳转到第一条</li>
        <li><kbd>End</kbd> 跳转到最后一条</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import VirtualList from './components/VirtualList.vue'

const virtualListRef = ref(null)
const selectedIndices = ref(new Set())

const items = computed(() => {
  const list = []
  for (let i = 0; i < 10000; i++) {
    list.push({
      id: `ITEM-${String(i + 1).padStart(6, '0')}`,
      name: `项目 ${i + 1} - 这是一个很长的描述文本，用于测试虚拟滚动的性能表现`,
      index: i
    })
  }
  return list
})

const selectedCount = computed(() => selectedIndices.value.size)

function handleSelectionChange(newSelection) {
  console.log('选择变更:', Array.from(newSelection))
}

function selectAll() {
  virtualListRef.value?.selectAll()
}

function clearSelection() {
  virtualListRef.value?.clearSelection()
}

onMounted(() => {
  console.log('虚拟列表组件已加载，共', items.value.length, '条数据')
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.app-container {
  max-width: 1000px;
  margin: 0 auto;
  background: white;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  padding: 30px;
}

.title {
  font-size: 28px;
  font-weight: 700;
  color: #333;
  margin-bottom: 8px;
}

.subtitle {
  color: #666;
  margin-bottom: 24px;
  font-size: 14px;
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 16px;
}

.info-panel {
  display: flex;
  gap: 24px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.info-item .label {
  color: #666;
  font-size: 14px;
}

.info-item .value {
  font-weight: 600;
  color: #409eff;
  font-size: 16px;
}

.action-buttons {
  display: flex;
  gap: 12px;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  background: #f5f7fa;
  color: #666;
  border: 1px solid #e0e0e0;
}

.btn-secondary:hover {
  background: #eee;
  transform: translateY(-2px);
}

.list-container {
  margin-bottom: 24px;
}

.custom-item {
  display: flex;
  align-items: center;
  width: 100%;
  height: 100%;
  gap: 12px;
}

.item-checkbox {
  flex-shrink: 0;
}

.checkbox {
  width: 20px;
  height: 20px;
  border: 2px solid #dcdfe6;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.checkbox.checked {
  background: #409eff;
  border-color: #409eff;
  color: white;
}

.checkbox svg {
  width: 14px;
  height: 14px;
}

.item-content {
  flex: 1;
  min-width: 0;
}

.item-id {
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

.item-name {
  font-size: 12px;
  color: #999;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.custom-item.is-selected .item-id {
  color: #409eff;
}

.item-extra {
  font-size: 12px;
  color: #c0c4cc;
  flex-shrink: 0;
}

.selected-items {
  background: #f5f7fa;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 24px;
}

.selected-items h3 {
  font-size: 14px;
  color: #666;
  margin-bottom: 12px;
}

.selected-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.selected-badge {
  background: #ecf5ff;
  color: #409eff;
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.instructions {
  background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
  border-radius: 8px;
  padding: 20px;
}

.instructions h3 {
  font-size: 16px;
  color: #333;
  margin-bottom: 12px;
}

.instructions ul {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 10px;
}

.instructions li {
  font-size: 13px;
  color: #666;
  display: flex;
  align-items: center;
  gap: 8px;
}

kbd {
  display: inline-block;
  background: white;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  padding: 2px 8px;
  font-size: 12px;
  font-family: monospace;
  box-shadow: 0 1px 0 #dcdfe6;
  white-space: nowrap;
}
</style>
