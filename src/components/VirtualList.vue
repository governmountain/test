<template>
  <div 
    ref="containerRef"
    class="virtual-list-container"
    :style="containerStyle"
    tabindex="0"
    @keydown="handleKeyDown"
    @mousedown="handleContainerMouseDown"
  >
    <div 
      class="virtual-list-phantom"
      :style="{ height: totalHeight + 'px' }"
    />
    <div 
      class="virtual-list-content"
      :style="contentStyle"
    >
      <div
        v-for="(item, index) in visibleItems"
        :key="itemKey ? item[itemKey] : index"
        class="virtual-list-item"
        :class="{
          'is-selected': isSelected(visibleStartIndex + index),
          'is-focused': isFocused(visibleStartIndex + index)
        }"
        :data-index="visibleStartIndex + index"
        @mousedown="handleItemMouseDown($event, visibleStartIndex + index)"
        @click="handleItemClick($event, visibleStartIndex + index)"
      >
        <slot :item="item" :index="visibleStartIndex + index" :selected="isSelected(visibleStartIndex + index)">
          <div class="default-item-content">
            {{ itemKey ? item[itemKey] : item }}
          </div>
        </slot>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  },
  itemHeight: {
    type: Number,
    default: 50
  },
  height: {
    type: [Number, String],
    default: 400
  },
  itemKey: {
    type: String,
    default: null
  },
  selectedIndices: {
    type: Set,
    default: null
  }
})

const emit = defineEmits(['update:selectedIndices', 'selectionChange'])

const containerRef = ref(null)
const scrollTop = ref(0)
const focusedIndex = ref(0)
const anchorIndex = ref(0)
const isSelecting = ref(false)
const isMultiSelecting = ref(false)
const isRangeSelecting = ref(false)
const lastClickIndex = ref(-1)

const containerStyle = computed(() => ({
  height: typeof props.height === 'number' ? `${props.height}px` : props.height,
  overflow: 'auto',
  position: 'relative'
}))

const totalHeight = computed(() => {
  return props.items.length * props.itemHeight
})

const visibleCount = computed(() => {
  const containerHeight = containerRef.value?.clientHeight || 0
  return Math.ceil(containerHeight / props.itemHeight) + 2
})

const visibleStartIndex = computed(() => {
  return Math.max(0, Math.floor(scrollTop.value / props.itemHeight) - 1)
})

const visibleEndIndex = computed(() => {
  return Math.min(
    props.items.length,
    visibleStartIndex.value + visibleCount.value
  )
})

const visibleItems = computed(() => {
  return props.items.slice(visibleStartIndex.value, visibleEndIndex.value)
})

const contentStyle = computed(() => ({
  transform: `translateY(${visibleStartIndex.value * props.itemHeight}px)`,
  position: 'absolute',
  top: 0,
  left: 0,
  right: 0
}))

const internalSelectedIndices = ref(new Set())

const selectedIndicesRef = computed({
  get() {
    return props.selectedIndices || internalSelectedIndices.value
  },
  set(val) {
    if (props.selectedIndices !== null) {
      emit('update:selectedIndices', val)
    } else {
      internalSelectedIndices.value = val
    }
    emit('selectionChange', val)
  }
})

function isSelected(index) {
  return selectedIndicesRef.value.has(index)
}

function isFocused(index) {
  return focusedIndex.value === index
}

function scrollToIndex(index) {
  if (!containerRef.value) return
  
  const containerHeight = containerRef.value.clientHeight
  const itemTop = index * props.itemHeight
  const itemBottom = itemTop + props.itemHeight
  const currentScrollTop = scrollTop.value
  const currentScrollBottom = currentScrollTop + containerHeight

  if (itemTop < currentScrollTop) {
    containerRef.value.scrollTop = itemTop
  } else if (itemBottom > currentScrollBottom) {
    containerRef.value.scrollTop = itemBottom - containerHeight
  }
}

function setFocusedIndex(index) {
  if (index < 0) index = 0
  if (index >= props.items.length) index = props.items.length - 1
  focusedIndex.value = index
  scrollToIndex(index)
}

function selectIndex(index, addToSelection = false) {
  if (addToSelection) {
    const newSet = new Set(selectedIndicesRef.value)
    if (newSet.has(index)) {
      newSet.delete(index)
    } else {
      newSet.add(index)
    }
    selectedIndicesRef.value = newSet
  } else {
    selectedIndicesRef.value = new Set([index])
  }
}

function selectRange(fromIndex, toIndex) {
  const newSet = new Set()
  const start = Math.min(fromIndex, toIndex)
  const end = Math.max(fromIndex, toIndex)
  
  for (let i = start; i <= end; i++) {
    newSet.add(i)
  }
  
  selectedIndicesRef.value = newSet
}

function extendSelection(fromIndex, toIndex) {
  const newSet = new Set(selectedIndicesRef.value)
  const start = Math.min(fromIndex, toIndex)
  const end = Math.max(fromIndex, toIndex)
  
  for (let i = start; i <= end; i++) {
    newSet.add(i)
  }
  
  selectedIndicesRef.value = newSet
}

function selectAll() {
  const newSet = new Set()
  for (let i = 0; i < props.items.length; i++) {
    newSet.add(i)
  }
  selectedIndicesRef.value = newSet
}

function clearSelection() {
  selectedIndicesRef.value = new Set()
}

function handleContainerMouseDown(e) {
  if (e.target === containerRef.value || 
      e.target.classList.contains('virtual-list-phantom') ||
      e.target.classList.contains('virtual-list-content')) {
    clearSelection()
    anchorIndex.value = -1
    focusedIndex.value = -1
  }
}

function handleItemMouseDown(e, index) {
  if (e.button !== 0) return
  
  lastClickIndex.value = index
  
  if (e.shiftKey) {
    isRangeSelecting.value = true
    const startIndex = anchorIndex.value >= 0 ? anchorIndex.value : 0
    selectRange(startIndex, index)
    setFocusedIndex(index)
  } else if (e.ctrlKey || e.metaKey) {
    isMultiSelecting.value = true
    anchorIndex.value = index
    selectIndex(index, true)
    setFocusedIndex(index)
  } else {
    isSelecting.value = true
    anchorIndex.value = index
    selectIndex(index, false)
    setFocusedIndex(index)
  }
}

function handleItemClick(e, index) {
  if (isRangeSelecting.value || isMultiSelecting.value) {
    return
  }
  
  if (!isSelecting.value) {
    anchorIndex.value = index
    selectIndex(index, e.ctrlKey || e.metaKey)
    setFocusedIndex(index)
  }
  
  isSelecting.value = false
}

function handleKeyDown(e) {
  const itemsLength = props.items.length
  if (itemsLength === 0) return

  if (e.key === 'a' && (e.ctrlKey || e.metaKey)) {
    e.preventDefault()
    selectAll()
    return
  }

  if (e.key === 'ArrowUp') {
    e.preventDefault()
    if (e.shiftKey) {
      const newIndex = Math.max(0, focusedIndex.value - 1)
      if (anchorIndex.value < 0) {
        anchorIndex.value = focusedIndex.value
      }
      extendSelection(anchorIndex.value, newIndex)
      setFocusedIndex(newIndex)
    } else {
      const newIndex = Math.max(0, focusedIndex.value - 1)
      anchorIndex.value = newIndex
      selectIndex(newIndex, e.ctrlKey || e.metaKey)
      setFocusedIndex(newIndex)
    }
  }

  if (e.key === 'ArrowDown') {
    e.preventDefault()
    if (e.shiftKey) {
      const newIndex = Math.min(itemsLength - 1, focusedIndex.value + 1)
      if (anchorIndex.value < 0) {
        anchorIndex.value = focusedIndex.value
      }
      extendSelection(anchorIndex.value, newIndex)
      setFocusedIndex(newIndex)
    } else {
      const newIndex = Math.min(itemsLength - 1, focusedIndex.value + 1)
      anchorIndex.value = newIndex
      selectIndex(newIndex, e.ctrlKey || e.metaKey)
      setFocusedIndex(newIndex)
    }
  }

  if (e.key === 'Home') {
    e.preventDefault()
    if (e.shiftKey) {
      if (anchorIndex.value < 0) {
        anchorIndex.value = focusedIndex.value
      }
      extendSelection(anchorIndex.value, 0)
      setFocusedIndex(0)
    } else {
      anchorIndex.value = 0
      selectIndex(0, e.ctrlKey || e.metaKey)
      setFocusedIndex(0)
    }
  }

  if (e.key === 'End') {
    e.preventDefault()
    const lastIndex = itemsLength - 1
    if (e.shiftKey) {
      if (anchorIndex.value < 0) {
        anchorIndex.value = focusedIndex.value
      }
      extendSelection(anchorIndex.value, lastIndex)
      setFocusedIndex(lastIndex)
    } else {
      anchorIndex.value = lastIndex
      selectIndex(lastIndex, e.ctrlKey || e.metaKey)
      setFocusedIndex(lastIndex)
    }
  }

  if (e.key === 'Escape') {
    e.preventDefault()
    clearSelection()
    anchorIndex.value = -1
  }
}

function handleScroll(e) {
  scrollTop.value = e.target.scrollTop
}

watch(() => props.items, (newItems) => {
  if (newItems.length > 0 && focusedIndex.value >= newItems.length) {
    focusedIndex.value = newItems.length - 1
  }
})

onMounted(() => {
  if (containerRef.value) {
    containerRef.value.addEventListener('scroll', handleScroll, { passive: true })
  }
})

onUnmounted(() => {
  if (containerRef.value) {
    containerRef.value.removeEventListener('scroll', handleScroll)
  }
})

defineExpose({
  scrollToIndex,
  selectAll,
  clearSelection,
  getSelectedIndices: () => selectedIndicesRef.value
})
</script>

<style scoped>
.virtual-list-container {
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  outline: none;
}

.virtual-list-container:focus {
  border-color: #409eff;
  box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.2);
}

.virtual-list-phantom {
  position: absolute;
  left: 0;
  top: 0;
  right: 0;
}

.virtual-list-content {
  will-change: transform;
}

.virtual-list-item {
  height: var(--item-height, 50px);
  padding: 0 16px;
  display: flex;
  align-items: center;
  border-bottom: 1px solid #f0f0f0;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.15s;
}

.virtual-list-item:hover {
  background-color: #f5f7fa;
}

.virtual-list-item.is-selected {
  background-color: #ecf5ff;
  color: #409eff;
}

.virtual-list-item.is-focused {
  background-color: #d9ecff;
}

.virtual-list-item.is-selected.is-focused {
  background-color: #c6e2ff;
}

.virtual-list-item:last-child {
  border-bottom: none;
}

.default-item-content {
  width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
</style>
