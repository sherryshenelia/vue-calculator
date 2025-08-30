<template>
  <div class="calculator">
    <div class="display">
      <div class="input-display">{{ input || '0' }}</div>
      <div class="result-display">{{ result }}</div>
    </div>
    
    <div class="buttons">
      <div class="button-row">
        <button @click="allClear" class="btn btn-clear">AC</button>
        <button @click="clear" class="btn btn-clear">C</button>
        <button @click="pressOperator('/')" class="btn btn-operator">÷</button>
        <button @click="pressOperator('*')" class="btn btn-operator">×</button>
      </div>
      
      <div class="button-row">
        <button @click="pressNum('7')" class="btn btn-number">7</button>
        <button @click="pressNum('8')" class="btn btn-number">8</button>
        <button @click="pressNum('9')" class="btn btn-number">9</button>
        <button @click="pressOperator('-')" class="btn btn-operator">−</button>
      </div>
      
      <div class="button-row">
        <button @click="pressNum('4')" class="btn btn-number">4</button>
        <button @click="pressNum('5')" class="btn btn-number">5</button>
        <button @click="pressNum('6')" class="btn btn-number">6</button>
        <button @click="pressOperator('+')" class="btn btn-operator">+</button>
      </div>
      
      <div class="button-row">
        <button @click="pressNum('1')" class="btn btn-number">1</button>
        <button @click="pressNum('2')" class="btn btn-number">2</button>
        <button @click="pressNum('3')" class="btn btn-number">3</button>
        <button @click="getAnswer" class="btn btn-equals">=</button>
      </div>
      
      <div class="button-row">
        <button @click="pressNum('0')" class="btn btn-number btn-zero">0</button>
        <button @click="pressNum('.')" class="btn btn-number">.</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calculator',
  data() {
    return {
      input: '',
      result: ''
    }
  },
  methods: {
    pressNum(num) {
      this.input += num
    },
    
    pressOperator(op) {
      if (this.input.length && !isNaN(Number(this.input[this.input.length - 1]))) {
        this.input += op
      }
    },
    
    allClear() {
      this.input = ''
      this.result = ''
    },
    
    clear() {
      this.input = this.input.slice(0, -1)
    },
    
    getAnswer() {
      try {
        const sanitizedInput = this.input.replace(/[^0-9+\-*/.()]/g, '')
        const result = new Function('return ' + sanitizedInput)()
        this.result = result.toString()
        this.input = this.result
      } catch {
        this.result = 'Error'
      }
    }
  }
}
</script>

<style scoped>
.calculator {
  background: #1a1a1a;
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
  max-width: 320px;
  margin: 0 auto;
}

.display {
  background: #2d2d2d;
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 20px;
  text-align: right;
}

.input-display {
  color: #ffffff;
  font-size: 24px;
  margin-bottom: 10px;
  min-height: 30px;
  font-family: 'Courier New', monospace;
}

.result-display {
  color: #00ff88;
  font-size: 18px;
  min-height: 25px;
  font-family: 'Courier New', monospace;
}

.buttons {
  display: grid;
  gap: 10px;
}

.button-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.button-row:last-child {
  grid-template-columns: 2fr 1fr 1fr;
}

.btn {
  border: none;
  border-radius: 15px;
  font-size: 20px;
  font-weight: bold;
  padding: 15px;
  cursor: pointer;
  transition: all 0.2s ease;
  min-height: 60px;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

.btn:active {
  transform: translateY(0);
}

.btn-number {
  background: #4a4a4a;
  color: white;
}

.btn-number:hover {
  background: #5a5a5a;
}

.btn-operator {
  background: #ff9500;
  color: white;
}

.btn-operator:hover {
  background: #ffaa33;
}

.btn-equals {
  background: #00ff88;
  color: #1a1a1a;
}

.btn-equals:hover {
  background: #33ffaa;
}

.btn-clear {
  background: #ff3b30;
  color: white;
}

.btn-clear:hover {
  background: #ff5a52;
}

.btn-zero {
  grid-column: span 2;
}
</style>
