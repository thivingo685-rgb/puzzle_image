<template>
  <div class="sidebar right-sidebar">
    <div class="settings-panel">
      <p>画布设置</p>
      <div class="style-settings">
        <p>▼ 样式调整</p>
        <div class="setting-item">
          <span>边框: {{ style.borderWidth }}px</span>
          <input type="range" min="0" max="50" v-model.number="style.borderWidth">
        </div>
        <div class="setting-item">
          <span>间距: {{ style.spacing }}px</span>
          <input type="range" min="0" max="50" v-model.number="style.spacing">
        </div>
        <div class="setting-item">
          <span>圆角: {{ style.borderRadius }}px</span>
          <input type="range" min="0" max="50" v-model.number="style.borderRadius">
        </div>
        <div class="setting-item">
          <span>背景颜色</span>
          <input type="color" v-model="style.borderColor">
        </div>
      </div>
      <div class="export-settings">
        <p>▼ 导出设置</p>
        <div class="quality-buttons">
          <button class="active">高清 JPG</button>
          <button>标准 JPG</button>
          <button>无损 PNG</button>
        </div>
        <button class="primary" @click="exportImage">下载图片</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue';

const emit = defineEmits(['style-change', 'export-image']);

const style = reactive({
  borderWidth: 10,
  spacing: 0,
  borderRadius: 0,
  borderColor: '#ffffff',
});

watch(style, (newStyle) => {
  emit('style-change', newStyle);
});

const exportImage = () => {
  emit('export-image');
};
</script>

<style scoped>
.right-sidebar {
  border-left: 1px solid #dcdfe6;
}
.sidebar {
  width: 280px;
  background-color: #fff;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  overflow-y: auto;
}
.quality-buttons button {
  padding: 8px 12px;
  margin: 5px;
  border: 1px solid #dcdfe6;
  background-color: #fff;
  cursor: pointer;
  border-radius: 4px;
}
.quality-buttons button.active {
  background-color: #409eff;
  color: #fff;
  border-color: #409eff;
}
button.primary {
  background-color: #409eff;
  color: #fff;
  border-color: #409eff;
}
.settings-panel p {
  font-weight: 600;
  margin-top: 20px;
  margin-bottom: 10px;
}
.setting-item {
  margin-bottom: 15px;
}
input[type="range"] {
  width: 100%;
}
</style>
