<template>
  <div class="calculator-card" :class="karatClass">
    <div class="card-header">
      <div class="karat-badge">{{ karat }}K</div>
      <div class="purity-info">{{ purityPercentage }}% Pure</div>
    </div>
    
    <div class="card-body">
      <div class="rate-display">
        <span class="rate-label">Rate (₹/g)</span>
        <span class="rate-value">₹{{ formatCurrency(rate) }}</span>
      </div>
      
      <div class="input-group">
        <label for="grams">Weight (grams)</label>
        <input 
          type="number" 
          id="grams" 
          v-model.number="localForm.grams" 
          min="0" 
          step="0.01"
          placeholder="0.00"
          @input="calculate"
        />
      </div>
      
      <div class="input-group">
        <label for="makingCharge">Making Charge (₹)</label>
        <input 
          type="number" 
          id="makingCharge" 
          v-model.number="localForm.makingCharge" 
          min="0" 
          step="0.01"
          placeholder="0.00"
          @input="calculate"
        />
      </div>
      
      <div class="calculation-details" v-if="localResult > 0">
        <div class="detail-row">
          <span>Base Value:</span>
          <span>₹{{ formatCurrency(baseValue) }}</span>
        </div>
        <div class="detail-row">
          <span>+ Making Charge:</span>
          <span>₹{{ formatCurrency(localForm.makingCharge) }}</span>
        </div>
        <div class="detail-row subtotal">
          <span>Subtotal:</span>
          <span>₹{{ formatCurrency(subtotal) }}</span>
        </div>
        <div class="detail-row tax">
          <span>+ Tax (12%):</span>
          <span>₹{{ formatCurrency(tax) }}</span>
        </div>
        <div class="detail-row total">
          <span>Total:</span>
          <span>₹{{ formatCurrency(localResult) }}</span>
        </div>
      </div>
      
      <div class="card-footer" v-if="localResult > 0">
        <div class="total-amount">
          <span class="total-label">Total Price</span>
          <span class="total-value">₹{{ formatCurrency(localResult) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed } from 'vue'

const props = defineProps({
  karat: {
    type: Number,
    required: true
  },
  rate: {
    type: Number,
    required: true
  },
  formData: {
    type: Object,
    default: () => ({})
  }
})

const emit = defineEmits(['calculate'])

const localForm = ref({
  grams: props.formData.grams || '',
  makingCharge: props.formData.makingCharge || ''
})

const localResult = ref(0)
const baseValue = ref(0)
const subtotal = ref(0)
const tax = ref(0)

const purityPercentage = computed(() => {
  return Math.round((props.karat / 24) * 100)
})

const karatClass = computed(() => {
  return `karat-${props.karat}`
})

watch(() => props.formData, (newData) => {
  localForm.value = { ...newData }
  calculate()
}, { deep: true })

const calculate = () => {
  if (!localForm.value.grams || !localForm.value.makingCharge) {
    localResult.value = 0
    baseValue.value = 0
    subtotal.value = 0
    tax.value = 0
    return
  }

  baseValue.value = props.rate * localForm.value.grams
  subtotal.value = baseValue.value + localForm.value.makingCharge
  tax.value = subtotal.value * 0.12
  localResult.value = subtotal.value + tax.value
  
  emit('calculate', {
    karat: props.karat,
    rate: props.rate,
    result: localResult.value,
    baseValue: baseValue.value,
    subtotal: subtotal.value,
    tax: tax.value
  })
}

const formatCurrency = (value) => {
  return value.toFixed(2)
}
</script>

<style scoped>
.calculator-card {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 1.5rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
  overflow: hidden;
}

.calculator-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.calculator-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #FFD700, #FFA500);
}

.karat-24k::before { background: linear-gradient(90deg, #FFD700, #FFA500); }
.karat-22k::before { background: linear-gradient(90deg, #F4E4C1, #E6D690); }
.karat-18k::before { background: linear-gradient(90deg, #F9E79F, #F4D03F); }
.karat-14k::before { background: linear-gradient(90deg, #E6D690, #D4AF37); }
.karat-10k::before { background: linear-gradient(90deg, #D4AF37, #B8860B); }

.card-header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.karat-badge {
  font-size: 2rem;
  font-weight: bold;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.5rem;
}

.purity-info {
  color: #666;
  font-size: 0.9rem;
  font-weight: 500;
}

.rate-display {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem;
  margin-bottom: 1rem;
  border-radius: 12px;
  background: rgba(255, 215, 0, 0.12);
  border: 1px solid rgba(255, 215, 0, 0.25);
}

.rate-label {
  color: #666;
  font-weight: 600;
  font-size: 0.9rem;
}

.rate-value {
  font-weight: 800;
  color: #333;
}

.input-group {
  margin-bottom: 1rem;
}

.input-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #333;
  font-weight: 600;
  font-size: 0.9rem;
}

.input-group input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e1e8ed;
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.8);
}

.input-group input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  background: white;
}

.calculation-details {
  margin-top: 1rem;
  padding: 1rem;
  background: rgba(248, 249, 250, 0.8);
  border-radius: 12px;
  border: 1px solid rgba(0, 0, 0, 0.05);
}

.detail-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  font-size: 0.9rem;
}

.detail-row span:first-child {
  color: #666;
}

.detail-row span:last-child {
  font-weight: 600;
  color: #333;
}

.detail-row.subtotal {
  border-top: 1px solid #e1e8ed;
  margin-top: 0.5rem;
  padding-top: 1rem;
  font-weight: 600;
}

.detail-row.tax {
  color: #856404;
}

.detail-row.tax span:last-child {
  color: #856404;
}

.detail-row.total {
  border-top: 2px solid #667eea;
  margin-top: 0.5rem;
  padding-top: 1rem;
  font-size: 1.1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.detail-row.total span {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.card-footer {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e1e8ed;
}

.total-amount {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1rem;
  border-radius: 12px;
  font-weight: 600;
}

.total-label {
  font-size: 0.9rem;
  opacity: 0.9;
}

.total-value {
  font-size: 1.3rem;
  font-weight: bold;
}

@media (max-width: 768px) {
  .calculator-card {
    padding: 1rem;
  }
  
  .karat-badge {
    font-size: 1.5rem;
  }
  
  .total-amount {
    flex-direction: column;
    text-align: center;
    gap: 0.5rem;
  }
}
</style>
