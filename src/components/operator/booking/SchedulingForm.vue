<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="modal">
      <h3>{{ editing ? "Edit Showing" : "Add Showing" }}</h3>

      <div class="form-grid">
        <div class="form-group full-width">
          <label>Film</label>
          <select v-model="form.movie_id" :disabled="editing">
            <option value="" disabled>Select a film...</option>
            <option v-for="film in films" :key="film.id" :value="film.id">
              {{ film.title }} ({{ film.duration }} mins)
            </option>
          </select>
        </div>

        <div class="form-group full-width">
          <label>Screen</label>
          <select v-model="form.screen_id" :disabled="editing">
            <option value="" disabled>Select a screen...</option>
            <option
              v-for="screen in screens"
              :key="screen.id"
              :value="screen.id"
            >
              {{ screen.name }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label>Start Time</label>
          <input v-model="form.start_time" type="time" step="300" />
          <p class="hint">Snaps to 5-minute intervals</p>
        </div>

        <div class="form-group">
          <label>Price Override</label>
          <input
            v-model="form.price"
            type="number"
            step="0.01"
            placeholder="Leave blank to use film default"
          />
        </div>

        <div class="form-group full-width">
          <label>Days</label>
          <div class="day-checkboxes">
            <label v-for="day in days" :key="day.value" class="day-check">
              <input
                type="checkbox"
                v-model="form.selected_days"
                :value="day.value"
              />
              {{ day.label }}
            </label>
          </div>
        </div>
      </div>

      <div v-if="error" class="error-message">{{ error }}</div>

      <div class="modal-actions">
        <button v-if="editing" class="btn-danger" @click="$emit('delete')">
          Delete Showing
        </button>
        <button class="btn-cancel" @click="$emit('close')">Cancel</button>
        <button class="btn-save" :disabled="saving" @click="save">
          {{
            saving ? "Saving..." : editing ? "Save Changes" : "Add as Planned"
          }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "SchedulingForm",
  emits: ["close", "save", "delete"],

  props: {
    films: { type: Array, default: () => [] },
    screens: { type: Array, default: () => [] },
    initialTime: { type: String, default: "12:00" },
    initialScreenId: { type: Number, default: null },
    initialFilmId: { type: Number, default: null },
    playWeekDays: { type: Array, default: () => [] },
    editing: { type: Object, default: null },
  },

  data() {
    return {
      saving: false,
      error: null,
      days: [
        { label: "Fri", value: "friday" },
        { label: "Sat", value: "saturday" },
        { label: "Sun", value: "sunday" },
        { label: "Mon", value: "monday" },
        { label: "Tue", value: "tuesday" },
        { label: "Wed", value: "wednesday" },
        { label: "Thu", value: "thursday" },
      ],
      form: {
        movie_id: this.initialFilmId || "",
        screen_id: this.initialScreenId || "",
        start_time: this.snapToFive(this.initialTime),
        price: "",
        selected_days: [
          "friday",
          "saturday",
          "sunday",
          "monday",
          "tuesday",
          "wednesday",
          "thursday",
        ],
      },
    }
  },

  mounted() {
    if (this.editing) {
      const showtime = new Date(this.editing.showtime)
      const h = showtime.getHours().toString().padStart(2, "0")
      const m = showtime.getMinutes().toString().padStart(2, "0")
      this.form = {
        movie_id: this.editing.movie_id,
        screen_id: this.editing.screen_id,
        start_time: `${h}:${m}`,
        price: this.editing.price,
        selected_days: [
          "friday",
          "saturday",
          "sunday",
          "monday",
          "tuesday",
          "wednesday",
          "thursday",
        ],
      }
    }
  },

  methods: {
    snapToFive(timeStr) {
      if (!timeStr) return "12:00"
      const [h, m] = timeStr.split(":").map(Number)
      const snapped = Math.round(m / 5) * 5
      const finalM = snapped >= 60 ? 0 : snapped
      const finalH = snapped >= 60 ? h + 1 : h
      return `${finalH.toString().padStart(2, "0")}:${finalM
        .toString()
        .padStart(2, "0")}`
    },

    save() {
      if (!this.form.movie_id) {
        this.error = "Please select a film."
        return
      }
      if (!this.form.screen_id) {
        this.error = "Please select a screen."
        return
      }
      if (this.form.selected_days.length === 0) {
        this.error = "Please select at least one day."
        return
      }
      this.error = null
      this.$emit("save", { ...this.form })
    },
  },
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
}

.modal {
  background: #1a1a1a;
  border-radius: 10px;
  padding: 1.5rem;
  width: 480px;
  border: 1px solid #333;
}

.modal h3 {
  font-size: 1.1rem;
  margin-bottom: 1.25rem;
  color: var(--color-primary);
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}
.form-group.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  font-size: 0.8rem;
  color: #aaa;
}
.hint {
  font-size: 0.7rem;
  color: #555;
  margin-top: 2px;
}

.form-group input,
.form-group select {
  padding: 0.6rem;
  background: #2a2a2a;
  border: 1px solid #444;
  border-radius: 6px;
  color: #fff;
  font-size: 0.9rem;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--color-primary);
}

.day-checkboxes {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.day-check {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.85rem;
  color: #ccc;
  cursor: pointer;
}

.error-message {
  background: rgba(244, 67, 54, 0.12);
  border: 1px solid var(--color-danger);
  color: var(--color-danger);
  padding: 0.5rem 0.75rem;
  border-radius: 6px;
  font-size: 0.82rem;
  margin-top: 1rem;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  margin-top: 1.5rem;
}

.btn-cancel {
  padding: 0.6rem 1.2rem;
  background: #333;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.btn-save {
  padding: 0.6rem 1.2rem;
  background: var(--color-primary);
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

.btn-save:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-danger {
  padding: 0.6rem 1.2rem;
  background: transparent;
  color: var(--color-danger);
  border: 1px solid var(--color-danger);
  border-radius: 6px;
  cursor: pointer;
  margin-right: auto;
}
</style>
