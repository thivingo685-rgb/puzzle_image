<template>
  <div class="sidebar left-sidebar">
    <div class="button-group">
      <button class="active">布局拼图</button>
      <button>长图拼接</button>
    </div>
    <div class="layout-selection">
      <div v-for="(group, num) in groupedLayouts" :key="num">
        <p>{{ num }} 张图片</p>
        <div class="layout-grid">
          <div
            v-for="layout in group"
            :key="layout.id"
            class="layout-thumbnail"
            @click="selectLayout(layout)"
          >
            <div
              class="thumbnail-grid"
              :style="{
                'grid-template-rows': `repeat(${layout.rows}, 1fr)`,
                'grid-template-columns': `repeat(${layout.cols}, 1fr)`,
              }"
            >
              <div
                v-for="area in layout.areas"
                :key="area.id"
                class="thumbnail-area"
                :style="{
                  'grid-row': area.gridRow,
                  'grid-column': area.gridColumn,
                }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { layouts } from '../layouts.js';

const emit = defineEmits(['select-layout']);

const groupedLayouts = computed(() => {
  const groups = {};
  layouts.forEach(layout => {
    if (!groups[layout.images]) {
      groups[layout.images] = [];
    }
    groups[layout.images].push(layout);
  });
  return groups;
});

const selectLayout = (layout) => {
  emit('select-layout', layout);
};
</script>

<style scoped>
.left-sidebar {
  border-right: 1px solid #dcdfe6;
}
.sidebar {
  width: 280px;
  background-color: #fff;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  overflow-y: auto;
}
.button-group button {
  padding: 8px 12px;
  margin: 5px;
  border: 1px solid #dcdfe6;
  background-color: #fff;
  cursor: pointer;
  border-radius: 4px;
}
.button-group button.active {
  background-color: #409eff;
  color: #fff;
  border-color: #409eff;
}
.layout-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.layout-thumbnail {
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 4px;
  overflow: hidden;
}
.thumbnail-grid {
  display: grid;
  width: 100%;
  height: 60px;
  gap: 2px;
  background-color: #ccc;
}
.thumbnail-area {
  background-color: #e9e9e9;
}
</style>
