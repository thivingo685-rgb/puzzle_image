<template>
  <div class="canvas-area">
    <div class="canvas-toolbar">
      <button>T 文字</button>
      <button>→ 箭头</button>
      <button>□ 方框</button>
      <button>○ 圆圈</button>
    </div>
    <div class="canvas-wrapper">
      <div
        class="canvas"
        :style="canvasStyle"
        ref="canvasRef"
      >
        <div
          v-for="area in layout.areas"
          :key="area.id"
          class="grid-area"
          :style="getAreaStyle(area)"
          @click="triggerFileInput(area.id)"
        >
          <img v-if="images[area.id]" :src="images[area.id]" class="image-in-grid" />
          <div v-else class="add-image-icon">+</div>
          <input
            type="file"
            :ref="el => (fileInputs[area.id] = el)"
            @change="onFileChange($event, area.id)"
            style="display: none"
          />
        </div>
      </div>
    </div>
    <div class="canvas-actions">
      <button>随机</button>
      <button class="danger" @click="clearImages">清除</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, defineProps, reactive, defineExpose } from 'vue';
import html2canvas from 'html2canvas';

const props = defineProps({
  layout: Object,
  styleOptions: Object,
});

const images = reactive({});
const fileInputs = reactive({});
const canvasRef = ref(null);

const canvasStyle = computed(() => {
  if (!props.layout) return {};
  return {
    display: 'grid',
    gridTemplateRows: `repeat(${props.layout.rows}, 1fr)`,
    gridTemplateColumns: `repeat(${props.layout.cols}, 1fr)`,
    gap: `${props.styleOptions.spacing}px`,
    padding: `${props.styleOptions.borderWidth}px`,
    backgroundColor: props.styleOptions.borderColor,
    borderRadius: `${props.styleOptions.borderRadius}px`,
    width: '500px',
    height: '500px',
  };
});

const getAreaStyle = (area) => {
  return {
    gridRow: area.gridRow,
    gridColumn: area.gridColumn,
    backgroundColor: '#fff',
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
  };
};

const triggerFileInput = (areaId) => {
  fileInputs[areaId].click();
};

const onFileChange = (event, areaId) => {
  const file = event.target.files[0];
  if (file) {
    const reader = new FileReader();
    reader.onload = (e) => {
      images[areaId] = e.target.result;
    };
    reader.readAsDataURL(file);
  }
};

const clearImages = () => {
  for (const key in images) {
    delete images[key];
  }
};

const captureCanvas = () => {
  if (!canvasRef.value) return;
  html2canvas(canvasRef.value).then(canvas => {
    const link = document.createElement('a');
    link.download = 'collage.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
  });
};

defineExpose({
  captureCanvas,
});
</script>

<style scoped>
.canvas-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background-color: #f0f2f5;
}
.canvas-wrapper {
  margin: 20px 0;
}
.canvas {
  overflow: hidden;
}
.grid-area {
  position: relative;
  overflow: hidden;
}
.image-in-grid {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.add-image-icon {
  font-size: 50px;
  color: #909399;
  cursor: pointer;
}
.canvas-toolbar button,
.canvas-actions button {
  padding: 8px 12px;
  margin: 5px;
  border: 1px solid #dcdfe6;
  background-color: #fff;
  cursor: pointer;
  border-radius: 4px;
}
button.danger {
  background-color: #f56c6c;
  color: #fff;
  border-color: #f56c6c;
}
</style>
