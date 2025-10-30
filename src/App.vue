<template>
  <div id="app">
    <div class="header">
      好拼 - 免费在线拼图工具
    </div>
    <div class="main-container">
      <LeftSidebar @select-layout="applyLayout" />
      <CanvasArea
        ref="canvasArea"
        :layout="selectedLayout"
        :style-options="styleOptions"
      />
      <RightSidebar @style-change="updateStyle" @export-image="exportImage" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import LeftSidebar from './components/LeftSidebar.vue';
import CanvasArea from './components/CanvasArea.vue';
import RightSidebar from './components/RightSidebar.vue';

const selectedLayout = ref(null);
const styleOptions = ref({
  borderColor: '#ffffff',
  borderWidth: 10,
  spacing: 0,
  borderRadius: 0,
});
const canvasArea = ref(null);

const applyLayout = (layout) => {
  selectedLayout.value = layout;
};

const updateStyle = (newStyle) => {
  styleOptions.value = { ...styleOptions.value, ...newStyle };
};

const exportImage = () => {
  if (canvasArea.value) {
    canvasArea.value.captureCanvas();
  }
};
</script>

<style>
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background-color: #f0f2f5;
}

#app {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.header {
  padding: 10px 20px;
  background-color: #fff;
  border-bottom: 1px solid #dcdfe6;
  font-size: 18px;
  font-weight: 600;
  color: #303133;
}

.main-container {
  display: flex;
  flex: 1;
  overflow: hidden;
}
</style>
