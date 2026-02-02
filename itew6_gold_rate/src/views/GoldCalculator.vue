<template>
  <div class="calculator-container">
    <div class="background-overlay"></div>
    
    <header class="calculator-header">
      <div class="header-content">
        <div class="header-left">
          <h1>Gold Rate Calculator</h1>
          <p class="header-subtitle">Calculate gold prices for different karats</p>
        </div>
        <div class="user-info">
          <span class="welcome-text">Welcome, {{ currentUser?.username }}</span>
          <button @click="logout" class="logout-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4"></path>
              <polyline points="16 17 21 12 16 7"></polyline>
              <line x1="21" y1="12" x2="9" y2="12"></line>
            </svg>
            Logout
          </button>
        </div>
      </div>
    </header>

    <main class="calculator-main">
      <div class="controls-section">
        <div class="input-controls">
          <div class="control-group">
            <label for="masterGoldRate">Master Gold Rate (₹/g)</label>
            <input 
              type="number" 
              id="masterGoldRate" 
              v-model.number="masterForm.goldRate" 
              min="0" 
              step="0.01"
              placeholder="Enter gold rate"
              @input="updateAllCalculators"
            />
          </div>
          
          <div class="control-group">
            <label for="masterGrams">Weight (grams)</label>
            <input 
              type="number" 
              id="masterGrams" 
              v-model.number="masterForm.grams" 
              min="0" 
              step="0.01"
              placeholder="Enter weight"
              @input="updateAllCalculators"
            />
          </div>
          
          <div class="control-group">
            <label for="masterMakingCharge">Making Charge (₹)</label>
            <input 
              type="number" 
              id="masterMakingCharge" 
              v-model.number="masterForm.makingCharge" 
              min="0" 
              step="0.01"
              placeholder="Enter making charge"
              @input="updateAllCalculators"
            />
          </div>
        </div>
        
        <div class="action-buttons">
          <button @click="calculateAll" class="calculate-all-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="4" y="4" width="16" height="16" rx="2"></rect>
              <line x1="9" y1="9" x2="15" y2="15"></line>
              <line x1="15" y1="9" x2="9" y2="15"></line>
            </svg>
            Calculate All
          </button>
          <button @click="resetAll" class="reset-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="1 4 1 10 7 10"></polyline>
              <path d="M3.51 15a9 9 0 102.13-9.36L1 10"></path>
            </svg>
            Reset All
          </button>
        </div>
      </div>

      <div class="calculators-grid">
        <GoldCalculatorCard 
          v-for="karat in karats" 
          :key="karat.value"
          :karat="karat.value"
          :form-data="formData[karat.value]"
          @calculate="handleCalculation"
        />
      </div>

      <div class="summary-section" v-if="hasResults">
        <h2>Summary</h2>
        <div class="summary-grid">
          <div class="summary-card" v-for="result in results" :key="result.karat">
            <div class="summary-header">
              <span class="karat-label">{{ result.karat }}K</span>
              <span class="purity-label">{{ Math.round((result.karat / 24) * 100) }}%</span>
            </div>
            <div class="summary-value">₹{{ formatCurrency(result.result) }}</div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import GoldCalculatorCard from '../components/GoldCalculatorCard.vue'

const router = useRouter()
const currentUser = ref(null)

const karats = [
  { label: '24K', value: 24 },
  { label: '22K', value: 22 },
  { label: '18K', value: 18 },
  { label: '14K', value: 14 },
  { label: '10K', value: 10 }
]

const masterForm = ref({
  goldRate: '',
  grams: '',
  makingCharge: ''
})

const formData = ref({
  24: { goldRate: '', grams: '', makingCharge: '' },
  22: { goldRate: '', grams: '', makingCharge: '' },
  18: { goldRate: '', grams: '', makingCharge: '' },
  14: { goldRate: '', grams: '', makingCharge: '' },
  10: { goldRate: '', grams: '', makingCharge: '' }
})

const results = ref([])

const hasResults = computed(() => results.value.length > 0)

onMounted(() => {
  const user = localStorage.getItem('currentUser')
  if (user) {
    currentUser.value = JSON.parse(user)
  }
})

const updateAllCalculators = () => {
  karats.forEach(karat => {
    formData.value[karat.value] = { ...masterForm.value }
  })
}

const calculateAll = () => {
  updateAllCalculators()
  setTimeout(() => {
    results.value = []
    karats.forEach(karat => {
      if (masterForm.value.goldRate && masterForm.value.grams && masterForm.value.makingCharge) {
        const purityFactor = karat.value / 24
        const baseValue = masterForm.value.goldRate * masterForm.value.grams * purityFactor
        const subtotal = baseValue + masterForm.value.makingCharge
        const tax = subtotal * 0.12
        const result = subtotal + tax
        
        results.value.push({
          karat: karat.value,
          result: result,
          baseValue: baseValue,
          subtotal: subtotal,
          tax: tax
        })
      }
    })
  }, 100)
}

const resetAll = () => {
  masterForm.value = {
    goldRate: '',
    grams: '',
    makingCharge: ''
  }
  formData.value = {
    24: { goldRate: '', grams: '', makingCharge: '' },
    22: { goldRate: '', grams: '', makingCharge: '' },
    18: { goldRate: '', grams: '', makingCharge: '' },
    14: { goldRate: '', grams: '', makingCharge: '' },
    10: { goldRate: '', grams: '', makingCharge: '' }
  }
  results.value = []
}

const handleCalculation = (calculationResult) => {
  const existingIndex = results.value.findIndex(r => r.karat === calculationResult.karat)
  if (existingIndex !== -1) {
    results.value[existingIndex] = calculationResult
  } else {
    results.value.push(calculationResult)
  }
}

const formatCurrency = (value) => {
  return value.toFixed(2)
}

const logout = () => {
  localStorage.removeItem('isAuthenticated')
  localStorage.removeItem('currentUser')
  router.push('/login')
}
</script>

<style scoped>
.calculator-container {
  min-height: 100vh;
  position: relative;
  background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
}

.background-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('/src/assets/gold-bg.png') center/cover;
  opacity: 0.1;
  z-index: -1;
}

.calculator-header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  padding: 1.5rem 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  border-bottom: 1px solid rgba(255, 215, 0, 0.3);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  max-width: 1920px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-left h1 {
  color: #333;
  margin: 0;
  font-size: 2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #FFD700 0%, #FFA500 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.header-subtitle {
  color: #666;
  margin: 0.5rem 0 0 0;
  font-size: 1rem;
  opacity: 0.8;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.welcome-text {
  color: #666;
  font-weight: 500;
  font-size: 0.95rem;
}

.logout-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 12px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
}

.logout-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
}

.calculator-main {
  max-width: 1920px;
  margin: 0 auto;
  padding: 3rem;
}

.controls-section {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  margin-bottom: 3rem;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.input-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.control-group {
  display: flex;
  flex-direction: column;
}

.control-group label {
  color: #333;
  font-weight: 600;
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
}

.control-group input {
  padding: 1rem;
  border: 2px solid #e1e8ed;
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.9);
}

.control-group input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  background: white;
}

.action-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.calculate-all-btn, .reset-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 2rem;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.calculate-all-btn {
  background: linear-gradient(135deg, #27ae60 0%, #2ecc71 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(39, 174, 96, 0.3);
}

.calculate-all-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(39, 174, 96, 0.4);
}

.reset-btn {
  background: linear-gradient(135deg, #95a5a6 0%, #7f8c8d 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(149, 165, 166, 0.3);
}

.reset-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(149, 165, 166, 0.4);
}

.calculators-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.summary-section {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.summary-section h2 {
  color: #333;
  margin-bottom: 1.5rem;
  text-align: center;
  font-size: 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.summary-card {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  padding: 1.5rem;
  border-radius: 15px;
  text-align: center;
  border: 1px solid rgba(0, 0, 0, 0.05);
  transition: transform 0.3s ease;
}

.summary-card:hover {
  transform: translateY(-3px);
}

.summary-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.karat-label {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.purity-label {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.summary-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #27ae60;
}

@media (max-width: 1600px) {
  .calculators-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

@media (max-width: 1200px) {
  .calculators-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
  
  .calculator-main {
    padding: 1rem;
  }
  
  .input-controls {
    grid-template-columns: 1fr;
  }
  
  .action-buttons {
    flex-direction: column;
  }
  
  .calculators-grid {
    grid-template-columns: 1fr;
  }
  
  .summary-grid {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  }
}

@media (max-width: 480px) {
  .header-left h1 {
    font-size: 1.5rem;
  }
  
  .controls-section {
    padding: 1.5rem;
  }
  
  .summary-section {
    padding: 1.5rem;
  }
}
</style>
