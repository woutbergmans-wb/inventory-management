<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && backlogItem" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">{{ isViewMode ? 'Purchase Order' : 'Create Purchase Order' }}</h3>
            <button class="close-button" type="button" aria-label="Close" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <div class="item-header">
              <h4 class="item-name">{{ translateProductName(backlogItem.item_name) }}</h4>
              <div class="item-sku">SKU: {{ backlogItem.item_sku }}</div>
              <div class="item-meta">
                Needed {{ backlogItem.quantity_needed }} / Available {{ backlogItem.quantity_available }}
                / Shortage {{ shortage }} units
              </div>
            </div>

            <!-- View mode -->
            <template v-if="isViewMode">
              <div v-if="loadingPO" class="state-message">Loading purchase order...</div>
              <div v-else-if="loadError" class="error-message">{{ loadError }}</div>
              <div v-else-if="existingPO" class="info-grid">
                <div class="info-item">
                  <div class="info-label">PO Number</div>
                  <div class="info-value mono">{{ existingPO.id }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Status</div>
                  <div class="info-value">{{ existingPO.status }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Supplier</div>
                  <div class="info-value">{{ existingPO.supplier_name }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Quantity</div>
                  <div class="info-value">{{ existingPO.quantity }} units</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Unit Cost</div>
                  <div class="info-value">{{ formatMoney(existingPO.unit_cost) }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Total Cost</div>
                  <div class="info-value">{{ formatMoney(existingPO.quantity * existingPO.unit_cost) }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Expected Delivery</div>
                  <div class="info-value">{{ formatDate(existingPO.expected_delivery_date) }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Created</div>
                  <div class="info-value">{{ formatDate(existingPO.created_date) }}</div>
                </div>
                <div class="info-item full-row">
                  <div class="info-label">Notes</div>
                  <div class="info-value">{{ existingPO.notes || 'None' }}</div>
                </div>
              </div>
            </template>

            <!-- Create mode -->
            <form v-else id="po-form" class="po-form" novalidate @submit.prevent="submit">
              <div class="form-field">
                <label class="info-label" for="po-supplier">Supplier Name</label>
                <input
                  id="po-supplier"
                  v-model="form.supplier_name"
                  type="text"
                  class="form-input"
                  :class="{ invalid: errors.supplier_name }"
                  :disabled="saving"
                />
                <div v-if="errors.supplier_name" class="field-error">{{ errors.supplier_name }}</div>
              </div>

              <div class="form-row">
                <div class="form-field">
                  <label class="info-label" for="po-quantity">Quantity</label>
                  <input
                    id="po-quantity"
                    v-model="form.quantity"
                    type="number"
                    min="1"
                    step="1"
                    class="form-input"
                    :class="{ invalid: errors.quantity }"
                    :disabled="saving"
                  />
                  <div v-if="errors.quantity" class="field-error">{{ errors.quantity }}</div>
                </div>

                <div class="form-field">
                  <label class="info-label" for="po-unit-cost">Unit Cost (USD)</label>
                  <input
                    id="po-unit-cost"
                    v-model="form.unit_cost"
                    type="number"
                    min="0"
                    step="0.01"
                    class="form-input"
                    :class="{ invalid: errors.unit_cost }"
                    :disabled="saving"
                  />
                  <div v-if="errors.unit_cost" class="field-error">{{ errors.unit_cost }}</div>
                </div>
              </div>

              <div class="form-field">
                <label class="info-label" for="po-date">Expected Delivery Date</label>
                <input
                  id="po-date"
                  v-model="form.expected_delivery_date"
                  type="date"
                  class="form-input"
                  :class="{ invalid: errors.expected_delivery_date }"
                  :disabled="saving"
                />
                <div v-if="errors.expected_delivery_date" class="field-error">
                  {{ errors.expected_delivery_date }}
                </div>
              </div>

              <div class="form-field">
                <label class="info-label" for="po-notes">Notes (optional)</label>
                <textarea
                  id="po-notes"
                  v-model="form.notes"
                  rows="3"
                  class="form-input"
                  :disabled="saving"
                ></textarea>
              </div>

              <div class="total-card">
                <div class="info-label">Total Cost</div>
                <div class="total-value">{{ formatMoney(totalCost) }}</div>
              </div>

              <div v-if="submitError" class="error-message">{{ submitError }}</div>
            </form>
          </div>

          <div class="modal-footer">
            <button class="btn-secondary" type="button" @click="close">
              {{ isViewMode ? 'Close' : 'Cancel' }}
            </button>
            <button
              v-if="!isViewMode"
              class="btn-primary"
              type="submit"
              form="po-form"
              :disabled="saving"
            >
              {{ saving ? 'Saving...' : 'Create Purchase Order' }}
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, reactive, computed, watch, onBeforeUnmount } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

const { translateProductName } = useI18n()

const props = defineProps({
  isOpen: { type: Boolean, default: false },
  backlogItem: { type: Object, default: null },
  // 'create' shows the form, 'view' shows the saved PO read-only
  mode: { type: String, default: 'create' }
})

const emit = defineEmits(['close', 'po-created'])

const isViewMode = computed(() => props.mode === 'view')

const shortage = computed(() => {
  if (!props.backlogItem) return 0
  return Math.max(props.backlogItem.quantity_needed - props.backlogItem.quantity_available, 0)
})

// Form state (create mode)
const form = reactive({
  supplier_name: '',
  quantity: '',
  unit_cost: '',
  expected_delivery_date: '',
  notes: ''
})
const errors = reactive({})
const saving = ref(false)
const submitError = ref(null)

// View state
const existingPO = ref(null)
const loadingPO = ref(false)
const loadError = ref(null)

const totalCost = computed(() => {
  const qty = Number(form.quantity)
  const cost = Number(form.unit_cost)
  if (!Number.isFinite(qty) || !Number.isFinite(cost)) return 0
  return qty * cost
})

const formatMoney = (value) => {
  const n = Number(value)
  if (!Number.isFinite(n)) return 'N/A'
  return n.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
}

const formatDate = (dateString) => {
  if (!dateString) return 'N/A'
  const date = new Date(dateString)
  if (isNaN(date.getTime())) return 'N/A'
  return date.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })
}

// A date input can yield a string that Date() silently rolls over (e.g. 2026-02-31),
// so confirm the parsed date round-trips to the same YYYY-MM-DD string.
const isRealDate = (value) => {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return false
  const d = new Date(`${value}T00:00:00Z`)
  return !isNaN(d.getTime()) && d.toISOString().slice(0, 10) === value
}

const validate = () => {
  Object.keys(errors).forEach((k) => delete errors[k])

  if (!form.supplier_name.trim()) errors.supplier_name = 'Supplier name is required'

  const qty = Number(form.quantity)
  if (form.quantity === '' || !Number.isInteger(qty) || qty <= 0) {
    errors.quantity = 'Enter a whole number greater than 0'
  }

  const cost = Number(form.unit_cost)
  if (form.unit_cost === '' || !Number.isFinite(cost) || cost <= 0) {
    errors.unit_cost = 'Enter a unit cost greater than 0'
  }

  if (!form.expected_delivery_date) {
    errors.expected_delivery_date = 'Expected delivery date is required'
  } else if (!isRealDate(form.expected_delivery_date)) {
    errors.expected_delivery_date = 'Enter a valid date'
  }

  return Object.keys(errors).length === 0
}

const submit = async () => {
  if (saving.value || !props.backlogItem) return
  submitError.value = null
  if (!validate()) return

  saving.value = true
  try {
    const payload = {
      backlog_item_id: props.backlogItem.id,
      supplier_name: form.supplier_name.trim(),
      quantity: Number(form.quantity),
      unit_cost: Number(form.unit_cost),
      expected_delivery_date: form.expected_delivery_date
    }
    // Notes are optional; omit when blank
    if (form.notes.trim()) payload.notes = form.notes.trim()

    const po = await api.createPurchaseOrder(payload)
    emit('po-created', po)
  } catch (err) {
    console.error('Failed to create purchase order:', err)
    const detail = err?.response?.data?.detail
    submitError.value = typeof detail === 'string' ? detail : 'Failed to create purchase order. Please try again.'
  } finally {
    saving.value = false
  }
}

const loadPO = async () => {
  if (!props.backlogItem) return
  const requestedId = props.backlogItem.id
  loadingPO.value = true
  loadError.value = null
  existingPO.value = null
  try {
    const po = await api.getPurchaseOrderByBacklogItem(requestedId)
    // Ignore stale responses if the modal moved on to another item
    if (props.backlogItem?.id === requestedId) existingPO.value = po
  } catch (err) {
    console.error('Failed to load purchase order:', err)
    loadError.value = err?.response?.status === 404
      ? 'No purchase order found for this item.'
      : 'Failed to load purchase order.'
  } finally {
    loadingPO.value = false
  }
}

// Reset the form / load data each time the modal opens
watch(
  () => [props.isOpen, props.mode, props.backlogItem?.id],
  ([open]) => {
    if (!open || !props.backlogItem) return
    submitError.value = null
    Object.keys(errors).forEach((k) => delete errors[k])
    if (isViewMode.value) {
      loadPO()
    } else {
      form.supplier_name = ''
      form.quantity = shortage.value > 0 ? String(shortage.value) : ''
      form.unit_cost = ''
      form.expected_delivery_date = ''
      form.notes = ''
    }
  },
  { immediate: true }
)

const close = () => {
  if (saving.value) return
  emit('close')
}

// Close on Escape while open
const onKeydown = (e) => {
  if (e.key === 'Escape' && props.isOpen) close()
}
watch(
  () => props.isOpen,
  (open) => {
    if (open) document.addEventListener('keydown', onKeydown)
    else document.removeEventListener('keydown', onKeydown)
  },
  { immediate: true }
)
onBeforeUnmount(() => document.removeEventListener('keydown', onKeydown))
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 1rem;
}

.modal-container {
  background: white;
  border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
  max-width: 640px;
  width: 100%;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.close-button {
  background: none;
  border: none;
  color: #64748b;
  cursor: pointer;
  padding: 0.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  transition: all 0.15s ease;
}

.close-button:hover {
  background: #f1f5f9;
  color: #0f172a;
}

.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: 2rem;
}

.item-header {
  padding-bottom: 1.25rem;
  border-bottom: 1px solid #e2e8f0;
  margin-bottom: 1.5rem;
}

.item-name {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 0.375rem 0;
}

.item-sku {
  font-size: 0.875rem;
  color: #64748b;
  font-family: 'Monaco', 'Courier New', monospace;
}

.item-meta {
  margin-top: 0.5rem;
  font-size: 0.875rem;
  color: #64748b;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.info-item.full-row {
  grid-column: 1 / -1;
}

.info-label {
  font-size: 0.813rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}

.info-value {
  font-size: 0.938rem;
  color: #0f172a;
  font-weight: 500;
  white-space: pre-wrap;
}

.info-value.mono {
  font-family: 'Monaco', 'Courier New', monospace;
  color: #2563eb;
}

.po-form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-input {
  padding: 0.625rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.938rem;
  color: #0f172a;
  font-family: inherit;
  background: white;
  transition: border-color 0.15s ease;
}

.form-input:focus {
  outline: none;
  border-color: #64748b;
}

.form-input.invalid {
  border-color: #dc2626;
}

.form-input:disabled {
  background: #f1f5f9;
  color: #64748b;
}

.field-error {
  font-size: 0.813rem;
  color: #dc2626;
}

.total-card {
  padding: 1rem 1.25rem;
  border: 1px solid #e2e8f0;
  background: #f8fafc;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.total-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.state-message {
  color: #64748b;
  font-size: 0.938rem;
}

.error-message {
  padding: 0.75rem 1rem;
  border: 1px solid #fecaca;
  background: #fef2f2;
  color: #991b1b;
  border-radius: 8px;
  font-size: 0.875rem;
}

.modal-footer {
  padding: 1.5rem;
  border-top: 1px solid #e2e8f0;
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
}

.btn-secondary,
.btn-primary {
  padding: 0.625rem 1.25rem;
  border-radius: 8px;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.15s ease;
  font-family: inherit;
}

.btn-secondary {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #334155;
}

.btn-secondary:hover {
  background: #e2e8f0;
  border-color: #cbd5e1;
}

.btn-primary {
  background: #0f172a;
  border: 1px solid #0f172a;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #1e293b;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Modal transition animations */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.2s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-container,
.modal-leave-active .modal-container {
  transition: transform 0.2s ease;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.95);
}
</style>
