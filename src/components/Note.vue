<template>
  <div
    ref="noteEl"
    class="note"
    :style="{ left: note.x + 'px', top: note.y + 'px', width: note.width + 'px', height: note.height + 'px' }"
  >
    <button class="delete-btn" @click="deleteNote">
      <Trash :size="16" />
    </button>
    <button class="edit-btn" @click="toggleEdit">
      <Eye v-if="isEditing" :size="16" />
      <Edit v-else :size="16" />
    </button>
    <input v-model="note.title" @input="updateContent" @mousedown.stop placeholder="Title" />
    <div v-if="isEditing" class="content">
      <textarea v-model="note.content" @input="updateContent" @mousedown.stop placeholder="Content (Markdown supported)"></textarea>
    </div>
    <div v-else class="content">
      <vue-markdown :source="note.content" />
    </div>
    <div class="resize-handle" ref="resizeHandle" @mousedown.stop></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import VueMarkdown from 'vue-markdown-render';
import { Edit, Eye, Trash } from 'lucide-vue-next';

interface Note {
  id: number;
  title: string;
  content: string;
  x: number;
  y: number;
  width: number;
  height: number;
}

interface Props {
  note: Note;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  update: [note: Note];
  delete: [id: number];
}>();

const noteEl = ref<HTMLElement>();
const resizeHandle = ref<HTMLElement>();
const isEditing = ref(false);

// Drag variables
let isDragging = false;
let startX = 0, startY = 0, initialX = 0, initialY = 0;

// Resize variables
let isResizing = false;
let resizeStartX = 0, resizeStartY = 0, initialWidth = 0, initialHeight = 0;

const onMouseDown = (e: MouseEvent) => {
  if (isEditing.value) return;
  isDragging = true;
  startX = e.clientX;
  startY = e.clientY;
  initialX = props.note.x;
  initialY = props.note.y;
  document.addEventListener('mousemove', onMouseMove);
  document.addEventListener('mouseup', onMouseUp);
};

const onMouseMove = (e: MouseEvent) => {
  if (isDragging) {
    const dx = e.clientX - startX;
    const dy = e.clientY - startY;
    emit('update', { ...props.note, x: initialX + dx, y: initialY + dy });
  } else if (isResizing) {
    const dx = e.clientX - resizeStartX;
    const dy = e.clientY - resizeStartY;
    const newWidth = Math.max(200, initialWidth + dx);
    const newHeight = Math.max(150, initialHeight + dy);
    emit('update', { ...props.note, width: newWidth, height: newHeight });
  }
};

const onMouseUp = () => {
  isDragging = false;
  isResizing = false;
  document.removeEventListener('mousemove', onMouseMove);
  document.removeEventListener('mouseup', onMouseUp);
};

const onResizeMouseDown = (e: MouseEvent) => {
  e.stopPropagation();
  isResizing = true;
  resizeStartX = e.clientX;
  resizeStartY = e.clientY;
  initialWidth = props.note.width;
  initialHeight = props.note.height;
  document.addEventListener('mousemove', onMouseMove);
  document.addEventListener('mouseup', onMouseUp);
};

const updateContent = () => {
  emit('update', props.note);
};

const deleteNote = () => {
  emit('delete', props.note.id);
};

const toggleEdit = () => {
  isEditing.value = !isEditing.value;
};

onMounted(() => {
  if (noteEl.value) {
    noteEl.value.addEventListener('mousedown', onMouseDown);
  }
  if (resizeHandle.value) {
    resizeHandle.value.addEventListener('mousedown', onResizeMouseDown);
  }
});

onUnmounted(() => {
  document.removeEventListener('mousemove', onMouseMove);
  document.removeEventListener('mouseup', onMouseUp);
});
</script>

<style>
.note {
  position: absolute;
  background: var(--note-bg);
  border: 3px solid var(--note-border);
  border-radius: 0;
  padding: 16px;
  cursor: move;
  min-width: 200px;
  min-height: 150px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: border-color 0.2s;
  box-shadow: 0 2px 8px rgba(0, 43, 54, 0.1);
}

.note:hover {
  border-color: var(--accent-cyan);
  box-shadow: 0 4px 12px rgba(0, 43, 54, 0.15);
}

.delete-btn {
  position: absolute;
  top: 5px;
  right: 5px;
  background: transparent;
  color: var(--sidebar-text);
  border: none;
  font-size: 18px;
  cursor: pointer;
  padding: 0;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.delete-btn:hover {
  color: var(--btn-danger);
}

.edit-btn {
  position: absolute;
  top: 5px;
  right: 30px;
  background: transparent;
  color: var(--sidebar-text);
  border: none;
  font-size: 16px;
  cursor: pointer;
  padding: 0;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.edit-btn:hover {
  color: var(--accent-cyan);
}

input {
  width: 100%;
  border: none;
  font-size: 18px;
  font-weight: 500;
  margin-bottom: 10px;
  outline: none;
  background: transparent;
}

.content {
  flex: 1;
}

textarea {
  width: 100%;
  height: 100%;
  border: none;
  resize: none;
  outline: none;
  background: transparent;
  font-family: inherit;
  font-size: 14px;
  line-height: 1.5;
}

.resize-handle {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 20px;
  height: 20px;
  background: transparent;
  cursor: nw-resize;
}
</style>
