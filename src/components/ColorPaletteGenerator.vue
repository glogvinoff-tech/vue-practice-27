<template>
  <div class="palette-generator">
    <!-- Заголовок -->
    <header class="app-header">
      <h1>🎨 Генератор цветовых палитр</h1>
      <p>Vue 3 + Vite • Практика 27: Базовый функционал</p>
    </header>

    <!-- Основная панель управления -->
    <div class="controls-panel">
      <!-- Кнопка генерации -->
      <button @click="generatePalette" class="generate-btn">
        🎲 Случайная палитра
      </button>

      <!-- Выбор количества цветов -->
      <div class="control-group">
        <label>Количество цветов:</label>
        <select v-model="colorsCount" class="select-input">
          <option value="3">3</option>
          <option value="5">5</option>
          <option value="7">7</option>
        </select>
      </div>

      <!-- Переключение формата -->
      <div class="control-group">
        <label>Формат отображения:</label>
        <div class="format-switch">
          <button 
            @click="colorFormat = 'hex'" 
            :class="{ active: colorFormat === 'hex' }"
            class="format-btn"
          >
            HEX
          </button>
          <button 
            @click="colorFormat = 'rgb'" 
            :class="{ active: colorFormat === 'rgb' }"
            class="format-btn"
          >
            RGB
          </button>
        </div>
      </div>

      <!-- Кнопка сохранения -->
      <button @click="savePalette" class="save-btn">
        💾 Сохранить палитру
      </button>

      <!-- Кнопка загрузки -->
      <button @click="loadPalette" class="load-btn">
        📂 Загрузить сохранённую
      </button>
    </div>

    <!-- Отображение палитры -->
    <div class="palette-container">
      <div 
        v-for="(color, index) in palette" 
        :key="index"
        class="color-card"
        :style="{ backgroundColor: color.hex }"
        @click="copyToClipboard(color)"
      >
        <!-- Индикатор закрепления -->
        <button 
          @click.stop="toggleLock(index)"
          class="lock-btn"
          :class="{ locked: color.locked }"
        >
          {{ color.locked ? '🔒' : '🔓' }}
        </button>

        <!-- Цветовое значение -->
        <div class="color-value">
          <div v-if="colorFormat === 'hex'" class="hex-value">
            {{ color.hex }}
          </div>
          <div v-if="colorFormat === 'rgb'" class="rgb-value">
            rgb({{ color.r }}, {{ color.g }}, {{ color.b }})
          </div>
        </div>

        <!-- Индикатор копирования -->
        <div v-if="color.copied" class="copied-indicator">
          ✓ Скопировано!
        </div>
      </div>
    </div>

    <!-- Превью интерфейса -->
    <div class="preview-section">
      <h3>Превью интерфейса</h3>
      
      <div class="preview-controls">
        <button @click="previewBackground = previewBackground === 'light' ? 'dark' : 'light'"
                class="preview-toggle">
          {{ previewBackground === 'light' ? '🌙 Тёмный фон' : '☀️ Светлый фон' }}
        </button>
      </div>

      <div :class="['preview-container', previewBackground]">
        <!-- Mockup кнопки -->
        <button 
          class="preview-button"
          :style="{ 
            backgroundColor: palette[0]?.hex || '#007bff',
            color: getContrastColor(palette[0]?.hex || '#007bff')
          }"
        >
          Пример кнопки
        </button>

        <!-- Mockup карточки -->
        <div class="preview-card">
          <div 
            class="card-header"
            :style="{ 
              backgroundColor: palette[1]?.hex || '#6c757d',
              color: getContrastColor(palette[1]?.hex || '#6c757d')
            }"
          >
            <h4>Заголовок карточки</h4>
          </div>
          <div class="card-body">
            <p>Контент карточки с использованием цветов палитры.</p>
            <div 
              class="card-accent"
              :style="{ 
                backgroundColor: palette[2]?.hex || '#28a745',
                color: getContrastColor(palette[2]?.hex || '#28a745')
              }"
            >
              Акцентный элемент
            </div>
          </div>
        </div>

        <!-- Mockup заголовка -->
        <h2 
          class="preview-heading"
          :style="{ color: palette[3]?.hex || '#343a40' }"
        >
          Пример заголовка
        </h2>
      </div>
    </div>

    <!-- Уведомление -->
    <transition name="fade">
      <div v-if="showNotification" class="notification">
        {{ notificationMessage }}
      </div>
    </transition>

    <!-- Отладочная информация -->
    <div class="debug-info">
      <h3>Отладочная информация:</h3>
      <pre>{{ JSON.stringify({
        palette: palette.map(c => ({ 
          hex: c.hex, 
          locked: c.locked,
          r: c.r,
          g: c.g,
          b: c.b
        })),
        colorsCount,
        colorFormat,
        previewBackground,
        savedPalettes: savedPalettes.length
      }, null, 2) }}</pre>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'

export default {
  name: 'ColorPaletteGenerator',
  
  setup() {
    // Основные реактивные данные
    const palette = ref([])
    const colorsCount = ref(5)
    const colorFormat = ref('hex')
    const previewBackground = ref('light')
    const showNotification = ref(false)
    const notificationMessage = ref('')
    const savedPalettes = ref([])

    // Генерация случайного цвета
    const generateRandomColor = () => {
      const r = Math.floor(Math.random() * 256)
      const g = Math.floor(Math.random() * 256)
      const b = Math.floor(Math.random() * 256)
      
      return {
        hex: `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`,
        r, g, b,
        locked: false,
        copied: false
      }
    }

    // Генерация гармоничной палитры
    const generatePalette = () => {
      const newPalette = []
      const baseHue = Math.random() * 360
      
      for (let i = 0; i < colorsCount.value; i++) {
        // Если цвет закреплен, сохраняем его
        if (palette.value[i]?.locked) {
          newPalette.push(palette.value[i])
        } else {
          // Генерация гармоничного цвета
          const hue = (baseHue + (i * 60)) % 360
          const saturation = 50 + Math.random() * 30
          const lightness = 30 + Math.random() * 40
          
          const color = hslToRgb(hue, saturation, lightness)
          newPalette.push(color)
        }
      }
      
      palette.value = newPalette
      showNotificationMessage('Новая палитра сгенерирована!')
    }

    // Преобразование HSL в RGB
    const hslToRgb = (h, s, l) => {
      s /= 100
      l /= 100
      
      const c = (1 - Math.abs(2 * l - 1)) * s
      const x = c * (1 - Math.abs((h / 60) % 2 - 1))
      const m = l - c / 2
      
      let r, g, b
      
      if (h >= 0 && h < 60) {
        [r, g, b] = [c, x, 0]
      } else if (h >= 60 && h < 120) {
        [r, g, b] = [x, c, 0]
      } else if (h >= 120 && h < 180) {
        [r, g, b] = [0, c, x]
      } else if (h >= 180 && h < 240) {
        [r, g, b] = [0, x, c]
      } else if (h >= 240 && h < 300) {
        [r, g, b] = [x, 0, c]
      } else {
        [r, g, b] = [c, 0, x]
      }
      
      r = Math.round((r + m) * 255)
      g = Math.round((g + m) * 255)
      b = Math.round((b + m) * 255)
      
      return {
        hex: `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`,
        r, g, b,
        locked: false,
        copied: false
      }
    }

    // Копирование в буфер обмена
    const copyToClipboard = async (color) => {
      const textToCopy = colorFormat.value === 'hex' 
        ? color.hex 
        : `rgb(${color.r}, ${color.g}, ${color.b})`
      
      try {
        await navigator.clipboard.writeText(textToCopy)
        color.copied = true
        showNotificationMessage(`Скопировано: ${textToCopy}`)
        
        // Сбрасываем индикатор через 2 секунды
        setTimeout(() => {
          color.copied = false
        }, 2000)
      } catch (err) {
        console.error('Ошибка копирования:', err)
        showNotificationMessage('Ошибка копирования')
      }
    }

    // Закрепление/открепление цвета
    const toggleLock = (index) => {
      palette.value[index].locked = !palette.value[index].locked
      showNotificationMessage(
        palette.value[index].locked 
          ? 'Цвет закреплен 🔒' 
          : 'Цвет разблокирован 🔓'
      )
    }

    // Сохранение палитры в localStorage
    const savePalette = () => {
      const paletteToSave = {
        id: Date.now(),
        name: `Палитра ${new Date().toLocaleDateString('ru-RU')}`,
        colors: palette.value.map(c => ({
          hex: c.hex,
          r: c.r,
          g: c.g,
          b: c.b
        })),
        timestamp: new Date().toISOString()
      }
      
      savedPalettes.value.push(paletteToSave)
      localStorage.setItem('colorPalettes', JSON.stringify(savedPalettes.value))
      showNotificationMessage('Палитра сохранена в библиотеку!')
    }

    // Загрузка палитры из localStorage
    const loadPalette = () => {
      const saved = localStorage.getItem('colorPalettes')
      if (saved) {
        savedPalettes.value = JSON.parse(saved)
        if (savedPalettes.value.length > 0) {
          // Загружаем последнюю сохраненную палитру
          const lastPalette = savedPalettes.value[savedPalettes.value.length - 1]
          palette.value = lastPalette.colors.map(c => ({
            ...c,
            locked: false,
            copied: false
          }))
          showNotificationMessage('Палитра загружена из сохраненных!')
        }
      }
    }

    // Получение контрастного цвета (черный или белый)
    const getContrastColor = (hexColor) => {
      if (!hexColor) return '#ffffff'
      
      // Преобразование HEX в RGB
      const r = parseInt(hexColor.substr(1, 2), 16)
      const g = parseInt(hexColor.substr(3, 2), 16)
      const b = parseInt(hexColor.substr(5, 2), 16)
      
      // Формула яркости
      const brightness = (r * 299 + g * 587 + b * 114) / 1000
      
      return brightness > 128 ? '#000000' : '#ffffff'
    }

    // Показ уведомления
    const showNotificationMessage = (message) => {
      notificationMessage.value = message
      showNotification.value = true
      
      setTimeout(() => {
        showNotification.value = false
      }, 3000)
    }

    // Инициализация при загрузке
    onMounted(() => {
      // Загружаем сохраненные палитры
      loadPalette()
      
      // Генерируем начальную палитру
      generatePalette()
    })

    // Наблюдатель за количеством цветов
    watch(colorsCount, (newVal) => {
      if (palette.value.length > newVal) {
        // Уменьшаем количество цветов
        palette.value = palette.value.slice(0, newVal)
      } else if (palette.value.length < newVal) {
        // Увеличиваем количество цветов
        const colorsToAdd = newVal - palette.value.length
        for (let i = 0; i < colorsToAdd; i++) {
          palette.value.push(generateRandomColor())
        }
      }
    })

    return {
      palette,
      colorsCount,
      colorFormat,
      previewBackground,
      showNotification,
      notificationMessage,
      savedPalettes,
      generatePalette,
      copyToClipboard,
      toggleLock,
      savePalette,
      loadPalette,
      getContrastColor
    }
  }
}
</script>

<style scoped>
.palette-generator {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  text-align: center;
  border-radius: 10px;
  margin-bottom: 2rem;
}

.app-header h1 {
  margin-bottom: 0.5rem;
  font-size: 2.5rem;
}

.app-header p {
  opacity: 0.9;
  font-size: 1.1rem;
}

.controls-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.generate-btn, .save-btn, .load-btn {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: transform 0.2s, box-shadow 0.2s;
}

.generate-btn:hover, .save-btn:hover, .load-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.generate-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.save-btn {
  background-color: #28a745;
  color: white;
}

.load-btn {
  background-color: #17a2b8;
  color: white;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-group label {
  font-weight: bold;
  color: #333;
}

.select-input {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
}

.format-switch {
  display: flex;
  gap: 10px;
}

.format-btn {
  flex: 1;
  padding: 8px;
  border: 2px solid #ddd;
  background-color: white;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.2s;
}

.format-btn.active {
  background-color: #667eea;
  color: white;
  border-color: #667eea;
}

.palette-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 2rem;
}

.color-card {
  position: relative;
  height: 200px;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 15px;
}

.color-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.3);
}

.lock-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 50%;
  background-color: rgba(255, 255, 255, 0.9);
  cursor: pointer;
  font-size: 1.2rem;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.lock-btn.locked {
  background-color: #28a745;
  color: white;
}

.color-value {
  margin-top: auto;
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 8px;
  border-radius: 5px;
  font-family: monospace;
  font-size: 0.9rem;
}

.copied-indicator {
  position: absolute;
  bottom: 10px;
  left: 50%;
  transform: translateX(-50%);
  background-color: #28a745;
  color: white;
  padding: 5px 10px;
  border-radius: 20px;
  font-size: 0.8rem;
  animation: fadeIn 0.3s;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translate(-50%, 20px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}

.preview-section {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.preview-section h3 {
  margin-bottom: 15px;
  color: #333;
}

.preview-controls {
  margin-bottom: 20px;
}

.preview-toggle {
  padding: 10px 20px;
  background-color: #6c757d;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.preview-container {
  padding: 30px;
  border-radius: 10px;
  transition: background-color 0.3s;
}

.preview-container.light {
  background-color: #f8f9fa;
}

.preview-container.dark {
  background-color: #343a40;
}

.preview-button {
  padding: 12px 24px;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  margin-bottom: 20px;
  transition: opacity 0.2s;
}

.preview-button:hover {
  opacity: 0.9;
}

.preview-card {
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 20px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.card-header {
  padding: 15px;
}

.card-header h4 {
  margin: 0;
}

.card-body {
  padding: 20px;
  background-color: white;
}

.card-accent {
  padding: 10px;
  border-radius: 4px;
  margin-top: 10px;
  font-weight: bold;
}

.preview-heading {
  margin-top: 20px;
  transition: color 0.3s;
}

.notification {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background-color: #28a745;
  color: white;
  padding: 15px 25px;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  z-index: 1000;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.debug-info {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  margin-top: 2rem;
}

.debug-info h3 {
  margin-bottom: 15px;
  color: #333;
}

pre {
  background-color: white;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
  font-size: 0.9rem;
}

/* Адаптивность */
@media (max-width: 768px) {
  .controls-panel {
    grid-template-columns: 1fr;
  }
  
  .palette-container {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  }
  
  .color-card {
    height: 150px;
  }
  
  .app-header h1 {
    font-size: 2rem;
  }
}
</style>