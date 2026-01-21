<template>
  <main class="app">
    <header class="header">
      <div>
        <h1>Moje úkoly</h1>
        <p class="summary">
          Celkem {{ totalCount }} úkolů, {{ finishedCount }} dokončen.
        </p>
      </div>

      <div class="toolbar">
        <button class="btn primary" @click="openModal()">
          + Nový úkol
        </button>

        <label class="checkbox">
          <input type="checkbox" v-model="onlyPlanned" />
          Zobrazit pouze nedokončené úkoly
        </label>
      </div>
    </header>

    <section class="list">
      <h2>Úkoly</h2>

      <p v-if="sortedFilteredTasks.length === 0" class="empty">
        Žádné úkoly k zobrazení.
      </p>

      <ul v-else class="cards">
        <li
          v-for="task in sortedFilteredTasks"
          :key="task.id"
          class="card"
          :class="[{ finished: task.status === 'finished' }, PRIORITY_CLASS[task.priority]]"
        >
          <div class="card-main">
            <div class="title">{{ task.title }}</div>

            <div class="meta">
              <div>
                Priorita:
                <strong>{{ PRIORITY_LABEL[task.priority] }}</strong>
              </div>
              <div>
                Stav:
                <strong>{{ STATUS_LABEL[task.status] }}</strong>
              </div>
            </div>
          </div>

          <div class="actions">
            <button
              v-if="task.status === 'planned'"
              class="btn complete"
              @click="finishTask(task.id)"
            >
              Dokončit
            </button>

            <button class="btn danger" @click="removeTask(task.id)">
              Odstranit
            </button>
          </div>
        </li>
      </ul>
    </section>

    <!-- Modal -->
    <div v-if="isModalOpen" class="modal-backdrop" @click.self="closeModal()">
      <div class="modal">
        <div class="modal-header">
          <h3>Vytvořit nový úkol</h3>
        </div>

        <!-- krok 1: vybrat způsob vytvoření -->
        <div v-if="modalStep === 'choose'" class="modal-body">
          <p class="hint">Jak chcete začít?</p>

          <div class="stack">
            <button class="btn primary full" @click="startFromScratch()">
              Vytvořit od začátku
            </button>
            <button class="btn full" @click="startFromTemplate()">
              Vytvořit ze šablony
            </button>
          </div>

          <div class="modal-footer">
            <button class="btn link" @click="closeModal()">Zrušit</button>
          </div>
        </div>

        <!-- krok 2: výběr šablony -->
        <div v-else-if="modalStep === 'template'" class="modal-body">
          <h4>Vyberte šablonu</h4>
          <p class="hint">Vyberte šablonu pro předvyplnění údajů o úkolu.</p>

          <div class="template-list">
            <button
              v-for="tpl in templates"
              :key="tpl.id"
              class="template"
              @click="selectTemplate(tpl)"
            >
              <!-- název šablony -->
              <div class="template-title">
                {{ tpl.title }}
              </div>

              <!-- co se vytvoří -->
              <div class="template-desc">
                {{ tpl.defaults.title }}
              </div>

              <!-- priorita šablony -->
              <div class="template-meta">
                Priorita:
                <strong :class="PRIORITY_CLASS[tpl.defaults.priority]">
                  {{ PRIORITY_LABEL[tpl.defaults.priority] }}
                </strong>
              </div>
            </button>
          </div>

          <div class="modal-footer row">
            <button class="btn link" @click="modalStep = 'choose'">Zpět</button>
            <button class="btn link" @click="closeModal()">Zrušit</button>
          </div>
        </div>

        <!-- krok 3: formulář pro nový úkol -->
        <div v-else class="modal-body">
          <h4>Podrobnosti úkolu</h4>

          <form @submit.prevent="submitTask()">
            <label class="field">
              <span>Název úkolu</span>
              <input
                v-model.trim="form.title"
                type="text"
                placeholder="např. Zkontrolovat pull request"
                required
              />
            </label>

            <fieldset class="field">
              <legend>Priorita</legend>
              <label class="radio">
                <input type="radio" value="high" v-model="form.priority" />
                Vysoká
              </label>
              <label class="radio">
                <input type="radio" value="normal" v-model="form.priority" />
                Normální
              </label>
              <label class="radio">
                <input type="radio" value="low" v-model="form.priority" />
                Nízká
              </label>
            </fieldset>

            <div class="modal-footer row">
              <button type="button" class="btn" @click="closeModal()">
                Zrušit
              </button>
              <button type="submit" class="btn primary" :disabled="!form.title">
                Přidat úkol
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import { computed, ref } from "vue";

// popisky a CSS třídy pro priority a stav
const PRIORITY_LABEL = { low: "Nízká", normal: "Normální", high: "Vysoká" };
const STATUS_LABEL = { planned: "Naplánováno", finished: "Dokončeno" };
const PRIORITY_CLASS = { low: "p-low", normal: "p-normal", high: "p-high" };

// úkoly zobrazené po spuštění
const tasks = ref([
  { id: 1, title: "Zkontrolovat pull request", status: "planned", priority: "high" },
  { id: 2, title: "Naplánovat týmovou schůzku", status: "planned", priority: "normal" },
  { id: 3, title: "Archivovat staré projektové soubory", status: "finished", priority: "low" },
  { id: 4, title: "Navrhnout čtvrtletní zprávu", status: "planned", priority: "normal" },
  { id: 5, title: "Zaškolit nového zaměstnance", status: "finished", priority: "high" },
]);

// šablony pro rychlé vytvoření úkolu
const templates = ref([
  {
    id: "template-1",
    title: "Revize kódu",
    defaults: { title: "Zkontrolovat pull request", priority: "high" },
  },
  {
    id: "template-2",
    title: "Opravit chybu",
    defaults: { title: "Opravit kritickou chybu", priority: "high" },
  },
  {
    id: "template-3",
    title: "Naplánovat schůzku",
    defaults: { title: "Naplánovat týmovou schůzku", priority: "normal" },
  },
]);

// zobrazit jen nedokončené
const onlyPlanned = ref(false);

// počítadla nad seznamem
const totalCount = computed(() => tasks.value.length);
const finishedCount = computed(() => tasks.value.filter((t) => t.status === "finished").length);

// pomocné funkce pro řazení (priority a status)
const priorityRank = (p) => {
  if (p === "high") return 0;
  if (p === "normal") return 1;
  return 2;
};

const statusRank = (s) => (s === "planned" ? 0 : 1);

// hotový seznam pro UI
const sortedFilteredTasks = computed(() => {
  const filtered = onlyPlanned.value
    ? tasks.value.filter((t) => t.status === "planned")
    : tasks.value;

  return [...filtered].sort((a, b) => {
    const byStatus = statusRank(a.status) - statusRank(b.status);
    if (byStatus !== 0) return byStatus;

    const byPriority = priorityRank(a.priority) - priorityRank(b.priority);
    if (byPriority !== 0) return byPriority;

    return a.id - b.id;
  });
});

// dokončit úkol
function finishTask(id) {
  const t = tasks.value.find((x) => x.id === id);
  if (!t) return;
  t.status = "finished";
}

// smazat úkol
function removeTask(id) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}

// modal: otevřeno/zavřeno
const isModalOpen = ref(false);
const modalStep = ref("choose");

// data formuláře
const form = ref({
  title: "",
  priority: "normal",
});

// otevřít modal
function openModal() {
  isModalOpen.value = true;
  modalStep.value = "choose";
  resetForm();
}

// zavřít modal
function closeModal() {
  isModalOpen.value = false;
  modalStep.value = "choose";
  resetForm();
}

// vyčistit formulář
function resetForm() {
  form.value = { title: "", priority: "normal" };
}

// začít od začátku
function startFromScratch() {
  resetForm();
  modalStep.value = "form";
}

// přepnout na výběr šablony
function startFromTemplate() {
  modalStep.value = "template";
}

// vybrat šablonu a předvyplnit formulář
function selectTemplate(tpl) {
  form.value = {
    title: tpl.defaults.title,
    priority: tpl.defaults.priority,
  };
  modalStep.value = "form";
}

// přidat nový úkol
function submitTask() {
  const title = form.value.title.trim();
  if (!title) return;

  // jednoduché ID
  const nextId = tasks.value.at(-1)?.id + 1 || 1;

  tasks.value.push({
    id: nextId,
    title,
    status: "planned",
    priority: form.value.priority,
  });

  closeModal();
}
</script>

<style>

:root {
  --bg: #f6f7fb;
  --card: #ffffff;
  --text: #1f2937;
  --muted: #6b7280;
  --border: #e5e7eb;

  --green: #16a34a;
  --yellow: #f8df00;
  --red: #dc2626;
}

* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif; color: var(--text); background: var(--bg); }

.app { padding: 24px; max-width: 980px; margin: 0 auto; }
.header { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; }
h1 { margin: 0 0 6px; font-size: 24px; }
h2 { margin: 22px 0 12px; font-size: 18px; }
.summary { margin: 0; color: var(--muted); }

.toolbar { display: flex; flex-direction: column; gap: 10px; align-items: flex-end; }
.checkbox { display: flex; gap: 8px; align-items: center; color: var(--muted); font-size: 14px; }

.list { margin-top: 8px; }
.empty { color: var(--muted); }

.cards { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 12px; }

.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-left-width: 6px;
  border-radius: 10px;
  padding: 14px;
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.card.finished { opacity: 0.5; }

.card.p-low { border-left-color: var(--green); }
.card.p-normal { border-left-color: var(--yellow); }
.card.p-high { border-left-color: var(--red); }

.title { font-weight: 700; margin-bottom: 8px; }
.meta { display: grid; gap: 4px; color: var(--muted); font-size: 14px; }

.actions { display: flex; gap: 10px; align-items: center; }

.btn {
  border: 1px solid var(--border);
  background: rgb(110, 110, 110);
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
}
.btn.complete {
  background: #dcfce7;
  border-color: #86efac;
  color: #166534;
}

.btn.complete:hover {
  background: #bbf7d0;
}

.btn:hover { filter: brightness(0.98); }
.btn:disabled { opacity: 0.6; cursor: not-allowed; }
.btn.primary { background: #2563eb; border-color: #2563eb; color: white; }
.btn.danger { background: #ef4444; border-color: #ef4444; color: white; }
.btn.link { background: transparent; border: none; color: #2563eb; padding: 6px 0; }
.btn.full { width: 100%; padding: 10px 12px; }

.modal-backdrop {
  position: fixed; inset: 0;
  background: rgba(0,0,0,0.35);
  display: flex; align-items: center; justify-content: center;
  padding: 18px;
}
.modal {
  width: 520px;
  max-width: 100%;
  background: white;
  border-radius: 12px;
  border: 1px solid var(--border);
  overflow: hidden;
}
.modal-header { padding: 14px 16px; border-bottom: 1px solid var(--border); }
.modal-body { padding: 16px; }
.modal-footer { margin-top: 14px; display: flex; justify-content: flex-end; gap: 10px; }
.modal-footer.row { justify-content: space-between; }
.hint { margin: 0 0 12px; color: var(--muted); }

.stack { display: grid; gap: 10px; }

.template-list { display: grid; gap: 10px; margin-top: 10px; }
.template {
  text-align: left;
  width: 100%;
  border: 1px solid var(--border);
  background: white;
  padding: 12px;
  border-radius: 10px;
  cursor: pointer;
}
.template:hover { background: #f9fafb; }
.template-title { font-weight: 700; margin-bottom: 4px; }
.template-meta { color: var(--muted); font-size: 14px; }

.field { display: grid; gap: 6px; margin-bottom: 12px; }
.field span { font-weight: 700; font-size: 14px; }
input[type="text"] {
  background: transparent;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  padding: 10px 12px;
  font-size: 14px;
  color: #111827;
}

input[type="text"]::placeholder {
  color: #9ca3af;
}

input[type="text"]:focus {
  outline: none;
  border-color: #2563eb;
}

fieldset.field {
  background: transparent;
  border: 2px solid #e5e7eb;
  border-radius: 10px;
  padding: 12px;
}

fieldset.field legend {
  padding: 0 6px;
  font-weight: 700;
  color: #374151;
}

legend { font-weight: 700; font-size: 14px; padding: 0 6px; }
.radio { display: inline-flex; gap: 8px; align-items: center; margin-right: 14px; }

.template-desc {
  font-size: 20px;
  color: #6b7280;
  margin-bottom: 6px;
}
</style>
