<script setup lang="ts">
import { ref, onMounted, computed } from "vue";
import { writeTextFile, readTextFile } from '@tauri-apps/plugin-fs';
import { homeDir } from '@tauri-apps/api/path';
import Note from "./components/Note.vue";
import { Trash, ChevronRight, ChevronLeft, Sun, Moon } from 'lucide-vue-next';

interface NoteType {
  id: number;
  title: string;
  content: string;
  x: number;
  y: number;
  width: number;
  height: number;
}

interface Page {
  id: number;
  name: string;
  notes: NoteType[];
}

const pages = ref<Page[]>([
  { id: 1, name: 'Page 1', notes: [] },
  { id: 2, name: 'Page 2', notes: [] }
]);

const selectedPage = ref<Page | null>(pages.value[0]);
const sidebarVisible = ref(true);
const canvasWidth = ref(2000);
const canvasHeight = ref(1500);
const isAddingPage = ref(false);
const newPageName = ref('');
// confirmation modal removed: delete directly from sidebar
// (no pageToDelete state needed)

// Theme values: 'bw-light', 'bw-dark', 'solarized'
const rawSaved = localStorage.getItem('mural.theme') || 'bw-light';
const normalize = (v: string) => {
  if (!v) return 'bw-light';
  if (v === 'bw' || v === 'bw-light') return 'bw-light';
  if (v === 'bw-dark' || v === 'dark') return 'bw-dark';
  if (v === 'solarized') return 'solarized';
  return 'bw-light';
};
const theme = ref<string>(normalize(rawSaved));
const setTheme = (t: string) => {
  theme.value = t;
  try { localStorage.setItem('mural.theme', t); } catch {}
};
const toggleTheme = () => {
  if (theme.value.startsWith('bw')) {
    setTheme(theme.value === 'bw-light' ? 'bw-dark' : 'bw-light');
  } else {
    // if currently solarized, go to bw-light
    setTheme('bw-light');
  }
};

const themeClass = computed(() => {
  if (theme.value === 'solarized') return 'theme-solarized';
  if (theme.value === 'bw-dark') return 'theme-bw-dark';
  return 'theme-bw';
});

// themeIcon computed removed; using lucide icons directly in template

const themeTitle = computed(() => {
  if (theme.value === 'bw-dark') return 'Tema B/W escuro';
  if (theme.value === 'solarized') return 'Tema Solarized';
  return 'Tema B/W claro';
});

const toggleSidebar = () => {
  sidebarVisible.value = !sidebarVisible.value;
};

const addPage = () => {
  isAddingPage.value = true;
  newPageName.value = '';
};

const confirmAddPage = () => {
  if (newPageName.value.trim()) {
    const newId = Math.max(...pages.value.map(p => p.id)) + 1;
    pages.value.push({ id: newId, name: newPageName.value.trim(), notes: [] });
    saveData();
  }
  isAddingPage.value = false;
};

const cancelAddPage = () => {
  isAddingPage.value = false;
};

const deletePage = (id: number) => {
  pages.value = pages.value.filter(p => p.id !== id);
  if (selectedPage.value?.id === id) {
    selectedPage.value = pages.value[0] || null;
  }
  saveData();
};

const addNote = () => {
  if (!selectedPage.value) return;
  const offset = (selectedPage.value.notes.length || 0) * 20;
  const note: NoteType = { id: Date.now(), title: 'New Note', content: 'Content', x: 100 + offset, y: 100 + offset, width: 200, height: 150 };
  selectedPage.value.notes.push(note);
  saveData();
};

const updateNote = (updatedNote: NoteType) => {
  if (selectedPage.value) {
    const index = selectedPage.value.notes.findIndex(n => n.id === updatedNote.id);
    if (index !== -1) {
      selectedPage.value.notes[index] = updatedNote;
      // Expand canvas if needed
      const right = updatedNote.x + updatedNote.width + 50;
      const bottom = updatedNote.y + updatedNote.height + 50;
      if (right > canvasWidth.value) canvasWidth.value = right;
      if (bottom > canvasHeight.value) canvasHeight.value = bottom;
    }
  }
  saveData();
};

const deleteNote = (id: number) => {
  if (selectedPage.value) {
    selectedPage.value.notes = selectedPage.value.notes.filter(n => n.id !== id);
  }
  saveData();
};

const loadData = async () => {
  try {
    const home = await homeDir();
    const dataPath = `${home}/.mural-data.json`;
    const data = await readTextFile(dataPath);
    const parsed = JSON.parse(data);
    pages.value = parsed.pages || pages.value;
    selectedPage.value = pages.value[0] || null;
  } catch (e) {
    // No data yet
  }
};

const saveData = async () => {
  try {
    const home = await homeDir();
    const dataPath = `${home}/.mural-data.json`;
    const data = { pages: pages.value };
    await writeTextFile(dataPath, JSON.stringify(data));
  } catch (e) {
    console.error('Save failed:', e);
  }
};

onMounted(async () => {
  await loadData();
});
</script>

<template>
  <div class="app" :class="[ themeClass, { 'sidebar-visible': sidebarVisible } ]">
    <!-- Botão flutuante quando sidebar está oculta -->
    <button v-if="!sidebarVisible" class="floating-toggle" @click="toggleSidebar" title="Mostrar painel">
      <ChevronRight :size="18" />
    </button>

    <aside class="sidebar" :class="{ visible: sidebarVisible }">
      <div class="sidebar-header">
        <h2>Pages</h2>
        <div class="header-buttons">
          <button class="theme-toggle" @click="toggleTheme" :title="themeTitle">
            <Sun v-if="theme === 'bw-light'" :size="16" />
            <Moon v-else-if="theme === 'bw-dark'" :size="16" />
            <Sun v-else :size="16" />
          </button>
          <button class="add-page-btn" @click="addPage" title="Nova página">+</button>
          <button class="toggle-sidebar-btn" @click.stop="toggleSidebar" title="Ocultar painel">
            <ChevronLeft :size="18" />
          </button>
        </div>
      </div>
      <ul>
        <li v-for="page in pages" :key="page.id" @click="selectedPage = page" :class="{ active: selectedPage?.id === page.id }" class="page-item">
          <span class="page-name">{{ page.name }}</span>
          <button class="delete-page-btn" @click.stop="deletePage(page.id)" v-if="pages.length > 1" title="Excluir página">
              <Trash :size="14" />
            </button>
        </li>
      </ul>
    </aside>

    <!-- Modal for adding page -->
    <div v-if="isAddingPage" class="modal-overlay" @click="cancelAddPage">
      <div class="modal" @click.stop>
        <h3>Nova Página</h3>
        <input v-model="newPageName" @keyup.enter="confirmAddPage" placeholder="Nome da página" />
        <div class="modal-buttons">
          <button @click="confirmAddPage">Criar</button>
          <button @click="cancelAddPage">Cancelar</button>
        </div>
      </div>
    </div>



  <!-- delete confirmation removed: pages are deleted immediately -->

    <main class="main">
      <div class="notes-board" :style="{ width: canvasWidth + 'px', height: canvasHeight + 'px' }">
        <Note
          v-for="note in selectedPage?.notes"
          :key="note.id"
          :note="note"
          @update="updateNote"
          @delete="deleteNote"
        />
      </div>
      <button class="add-note-btn" @click="addNote" title="Adicionar nota">+</button>
    </main>

  </div>
</template>

<style>
:root {
  /* Grayscale, modern B/W theme - tuned for readable contrast */
  --bg-color: #f5f6f7;         /* page background */
  --panel-bg: #ffffff;        /* surfaces */
  --sidebar-bg: #f4f5f6;      /* sidebar */
  --sidebar-text: #0b1220;    /* main text (very dark) */
  --muted-text: #4b5563;      /* secondary text */
  --muted-light: #9aa0a6;     /* lighter muted */
  --note-bg: #ffffff;
  --note-border: #e6e8eb;     /* subtle border */
  --note-shadow: 0 8px 24px rgba(11,18,32,0.06);
  --btn-primary: #111827;     /* primary controls - dark slate */
  --btn-primary-hover: #0b1220;
  --btn-muted: #f6f7f9;       /* secondary buttons */
  --btn-muted-hover: #eef1f5;
  --btn-danger: #b91c1c;      /* delete - desaturated red */
  --btn-danger-hover: #991515;
  --border: #e6e8eb;
  --sidebar-active: #111827;
  --sidebar-active-text: #ffffff;
  --sidebar-hover: #eef0f2;
}
</style>

<style>
/* Theme variants */
.theme-solarized {
  --bg-color: #fdf6e3;
  --sidebar-bg: #eee8d5;
  --sidebar-text: #586e75;
  --sidebar-hover: #f5f1e8;
  --sidebar-active: #268bd2;
  --sidebar-active-text: #fdf6e3;
  --note-bg: #fdf6e3;
  --note-border: #93a1a1;
  --note-shadow: none;
  --btn-primary: #2aa198;
  --btn-primary-hover: #20c0b3;
  --btn-success: #859900;
  --btn-success-hover: #b58900;
  --btn-danger: #dc322f;
  --btn-danger-hover: #cb4b16;
  --accent-yellow: #b58900;
  --accent-orange: #cb4b16;
  --accent-cyan: #2aa198;
  --border: #93a1a1;
}
</style>

<style>
.theme-bw-dark {
  --bg-color: #0b1220;
  --panel-bg: #0f1724;
  --sidebar-bg: #0f1724;
  --sidebar-text: #e6eef8;
  --muted-text: #b8c0c8;
  --muted-light: #8f98a0;
  --note-bg: #0b1220;
  --note-border: #1f2937;
  --note-shadow: 0 8px 24px rgba(2,6,23,0.6);
  --btn-primary: #f8fafc;
  --btn-primary-hover: #ffffff;
  --btn-muted: #111827;
  --btn-muted-hover: #0b1220;
  --btn-danger: #ef4444;
  --btn-danger-hover: #dc2626;
  --border: #1f2937;
  --sidebar-active: #111827;
  --sidebar-active-text: #ffffff;
  --sidebar-hover: #0b1220;
}

.theme-bw-dark .add-page-btn {
  background: var(--btn-muted);
  color: var(--btn-primary);
  border-color: var(--border);
}
</style>

<style>
body, html {
  margin: 0;
  padding: 0;
  height: 100%;
  background: var(--bg-color);
  border: none;
}
</style>

<style scoped>
.app {
  display: flex;
  height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: var(--bg-color);
  margin: 0;
  padding: 0;
  color: var(--sidebar-text);
  transition: background-color 260ms ease, color 260ms ease, border-color 260ms ease, box-shadow 260ms ease;
}

.theme-toggle {
  background: transparent;
  border: 1px solid transparent;
  padding: 6px;
  cursor: pointer;
  color: var(--muted-text);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.toggle-sidebar {
  position: fixed;
  top: 10px;
  left: 10px;
  background: var(--btn-primary);
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  font-size: 20px;
  border-radius: 6px;
  transition: left 0.3s;
}

.floating-toggle:hover {
  background: var(--panel-bg);
}

.floating-toggle {
  position: fixed;
  top: 0;
  left: 0;
  width: 40px;
  height: 100vh;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: all 0.2s;
}

.floating-toggle:hover {
  background: var(--sidebar-hover);
  border-color: var(--accent-cyan);
}

.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  width: 280px;
  height: 100vh;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  padding: 20px;
  border-right: 1px solid var(--border);
  z-index: 5;
  transform: translateX(-100%);
  transition: transform 0.3s;
}

.sidebar.visible {
  transform: translateX(0);
}

.sidebar h2 {
  margin-top: 0;
  margin-bottom: 0;
  font-weight: 600;
  color: var(--sidebar-text);
}

.sidebar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.header-buttons {
  display: flex;
  gap: 8px;
  align-items: center;
}

.add-page-btn {
  background: var(--btn-muted);
  color: var(--sidebar-text);
  border: 2px solid var(--border);
  width: 32px;
  height: 32px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: bold;
  transition: all 0.2s;
}

.add-page-btn:hover {
  background: var(--btn-muted-hover);
  border-color: var(--border);
}

.toggle-sidebar-btn {
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  border: 2px solid var(--note-border);
  width: 32px;
  height: 32px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.toggle-sidebar-btn:hover {
  background: var(--sidebar-hover);
}

.sidebar ul {
  list-style: none;
  padding: 0;
}

.sidebar li.active .delete-page-btn {
  color: #ffcccc;
}

.page-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  cursor: pointer;
  border: 1px solid transparent;
  margin-bottom: 8px;
  transition: all 0.2s;
  position: relative;
}

.page-item:hover {
  background: var(--sidebar-hover);
  border: 1px solid var(--border);
}

.page-item.active {
  background: var(--sidebar-active);
  color: var(--sidebar-active-text);
  border: 1px solid rgba(0,0,0,0.06);
}

.page-name {
  flex: 1;
  font-weight: 500;
}

.delete-page-btn {
  background: transparent;
  border: 1px solid transparent;
  color: var(--muted-text);
  cursor: pointer;
  font-size: 14px;
  opacity: 0;
  transition: all 0.2s;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.page-item:hover .delete-page-btn {
  opacity: 1;
}

.delete-page-btn:hover {
  background: rgba(185,28,28,0.12);
  color: var(--btn-danger);
}

.settings-btn {
  position: fixed;
  top: 10px;
  right: 10px;
  background: rgba(255, 255, 255, 0.1);
  color: var(--sidebar-text);
  border: 1px solid rgba(255, 255, 255, 0.2);
  width: 36px;
  height: 36px;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0.3;
  transition: all 0.2s;
  z-index: 10;
}

.settings-btn:hover {
  opacity: 1;
  background: rgba(255, 255, 255, 0.9);
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}

.main {
  flex: 1;
  position: relative;
  overflow: hidden;
  margin-left: 0;
  transition: margin-left 0.3s;
  border-right: 2px solid var(--note-border);
  background: var(--bg-color);
}

.sidebar-visible .main {
  margin-left: 280px;
}

.main.sidebar-visible {
  margin-left: 280px;
}

.notes-board {
  padding: 20px;
  min-height: 100vh;
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  position: relative;
  overflow: visible;
  background: var(--bg-color);
}

.add-note-btn {
  background: var(--btn-primary);
  color: white;
  border: 2px solid rgba(0,0,0,0.08);
  width: 60px;
  height: 60px;
  cursor: pointer;
  font-size: 24px;
  position: fixed;
  bottom: 20px;
  right: 20px;
  transition: all 0.2s;
}

.add-note-btn:hover {
  background: var(--btn-primary-hover);
  border-color: var(--btn-primary-hover);
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 43, 54, 0.6);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: overlayFade 160ms ease-in-out;
}

.modal {
  background: var(--bg-color);
  border: 2px solid var(--note-border);
  border-radius: 12px;
  min-width: 400px;
  max-width: 500px;
  position: relative;
  box-shadow: var(--note-shadow);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transform: translateY(-6px) scale(0.995);
  animation: modalPop 180ms cubic-bezier(.2,.9,.3,1) forwards;
  min-height: 180px;
}



.modal-header {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px 20px 0 20px;
  margin-bottom: 16px;
}

.modal-icon {
  color: var(--btn-danger);
  display: flex;
  align-items: center;
  justify-content: center;
}



.modal-content {
  padding: 0 20px 20px 20px;
}

.modal-content h3 {
  margin: 0 0 12px 0;
  color: var(--sidebar-text);
  font-size: 20px;
  font-weight: 600;
}

.modal-content p {
  margin: 0 0 16px 0;
  color: var(--sidebar-text);
  line-height: 1.5;
}

.modal-buttons {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  padding: 20px;
  border-top: 1px solid var(--note-border);
  background: var(--sidebar-bg);
}

.settings-modal {
  min-width: 400px;
}

.modal h3 {
  margin-top: 0;
  color: var(--sidebar-text);
}

.modal input {
  width: 100%;
  padding: 10px;
  border: 2px solid var(--note-border);
  font-size: 16px;
  margin-bottom: 20px;
  transition: all 0.2s;
}

.modal input:focus {
  outline: none;
  box-shadow: 0 0 0 3px rgba(17,24,39,0.06);
  border-color: var(--btn-primary);
}

.delete-modal {
  border-color: var(--btn-danger);
  min-width: 300px;
  max-width: 360px;
  min-height: 160px;
}

.delete-message {
  text-align: center;
  font-size: 18px;
  font-weight: 500;
  margin: 0;
  padding: 20px 20px 10px 20px;
  color: var(--sidebar-text);
}

.delete-modal .modal-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px 20px 24px 20px;
  border-top: 1px solid var(--note-border);
  background: var(--sidebar-bg);
  align-items: center;
  margin-top: auto;
}

.delete-modal .modal-body {
  padding: 8px 20px 6px 20px;
  max-height: 120px;
  overflow: auto;
}

.delete-modal .delete-btn {
  width: 100%;
  min-width: 0;
}

.delete-modal .cancel-btn {
  width: 100%;
  min-width: 0;
  background: transparent;
  border: 2px solid var(--note-border);
}

.delete-modal .delete-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 14px;
  background: var(--btn-danger);
  color: #fff;
  border-radius: 6px;
  border: 2px solid var(--btn-danger);
  box-shadow: 0 4px 10px rgba(220,53,69,0.12);
  font-weight: 700;
}

/* Icon-only variant for small widths */
.delete-btn span { display: inline-block; }
.delete-btn.icon-only span { display: none; }

@media (max-width: 420px) {
  .delete-modal { min-width: 260px; max-width: 320px; }
  .delete-btn { padding: 10px; }
  .delete-btn.icon-only { width: 48px; height: 48px; padding: 0; border-radius: 50%; }
}

@keyframes overlayFade {
  from { opacity: 0 }
  to { opacity: 1 }
}

@keyframes modalPop {
  to { transform: translateY(0) scale(1) }
}

.delete-modal .cancel-btn {
  padding: 10px 14px;
  border-radius: 8px;
}

.warning-text {
  color: #d73a49;
  font-weight: 500;
  font-size: 14px;
}

.modal-buttons {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  padding: 20px;
  border-top: 1px solid var(--note-border);
  background: var(--sidebar-bg);
}

.modal-buttons button {
  padding: 10px 20px;
  border: 2px solid;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  transition: all 0.2s;
  min-width: 100px;
}

.modal-buttons .cancel-btn {
  background: transparent;
  color: var(--sidebar-text);
  border-color: var(--note-border);
}

.modal-buttons .cancel-btn:hover {
  background: var(--btn-muted-hover);
  border-color: var(--border);
}

.modal-buttons .delete-btn {
  background: var(--btn-danger);
  color: white;
  border-color: var(--btn-danger);
  font-weight: 700;
}

.modal-buttons .delete-btn:hover {
  background: var(--btn-danger-hover);
  border-color: var(--btn-danger-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(220, 53, 69, 0.3);
}

@media (max-width: 768px) {
  .sidebar {
    width: 200px;
  }
  .notes-board {
    padding: 10px;
    gap: 10px;
  }
  .note {
    min-width: 150px;
    min-height: 120px;
  }
  .theme-settings {
    grid-template-columns: 1fr;
  }
}
</style>
