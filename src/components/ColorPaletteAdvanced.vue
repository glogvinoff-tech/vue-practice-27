<template>
  <div class="palette-advanced">
    <!-- Заголовок -->
    <header class="app-header">
      <h1>🎨 Продвинутый генератор палитр</h1>
      <p>Vue 3 + Vite • Практика 28: Продвинутый функционал</p>
    </header>

    <!-- Вкладки для навигации -->
    <div class="tabs">
      <button 
        v-for="tab in tabs" 
        :key="tab.id"
        @click="activeTab = tab.id"
        :class="{ active: activeTab === tab.id }"
        class="tab-button"
      >
        {{ tab.name }}
      </button>
    </div>

    <!-- Содержимое вкладок -->
    <div class="tab-content">
      <!-- Вкладка 1: Генерация -->
      <div v-if="activeTab === 'generator'" class="generator-tab">
        <div class="advanced-controls">
          <!-- Выбор базового цвета -->
          <div class="control-group">
            <label>Базовый цвет:</label>
            <input 
              type="color" 
              v-model="baseColor" 
              @input="generateFromBaseColor"
              class="color-picker"
            >
            <div class="color-preview" :style="{ backgroundColor: baseColor }"></div>
            <span class="color-value">{{ baseColor }}</span>
          </div>

          <!-- Выбор типа палитры -->
          <div class="control-group">
            <label>Тип палитры:</label>
            <select v-model="paletteType" @change="generateFromSettings" class="select-input">
              <option value="analogous">Аналогичная</option>
              <option value="monochromatic">Монохромная</option>
              <option value="triadic">Триада</option>
              <option value="complementary">Комплементарная</option>
              <option value="split-complementary">Раздельно-комплементарная</option>
              <option value="tetradic">Тетрада</option>
              <option value="square">Квадратная</option>
            </select>
          </div>

          <!-- Выбор настроения -->
          <div class="control-group">
            <label>Настроение:</label>
            <select v-model="mood" @change="generateFromSettings" class="select-input">
              <option value="calm">Спокойные</option>
              <option value="energetic">Энергичные</option>
              <option value="professional">Профессиональные</option>
              <option value="playful">Игривые</option>
              <option value="elegant">Элегантные</option>
              <option value="natural">Натуральные</option>
            </select>
          </div>

          <button @click="generateRandomAdvanced" class="generate-btn">
            🎲 Случайная продвинутая палитра
          </button>
        </div>

        <!-- Основная палитра -->
        <div class="advanced-palette">
          <div 
            v-for="(color, index) in palette" 
            :key="index"
            class="advanced-color-card"
            :style="{ backgroundColor: color.hex }"
          >
            <!-- Информация о цвете -->
            <div class="color-info">
              <div class="color-formats">
                <div class="hex">{{ color.hex }}</div>
                <div class="rgb">rgb({{ color.r }}, {{ color.g }}, {{ color.b }})</div>
                <div class="hsl">hsl({{ color.h }}, {{ color.s }}%, {{ color.l }}%)</div>
              </div>
              
              <!-- Контрастность -->
              <div class="contrast-info" v-if="index > 0">
                <div class="contrast-ratio" 
                     :class="getContrastClass(color, palette[0])">
                  Контраст: {{ calculateContrast(color, palette[0]).toFixed(2) }}:1
                </div>
                <div class="wcag-rating">
                  {{ getWCAGRating(color, palette[0]) }}
                </div>
              </div>
            </div>

            <!-- Действия с цветом -->
            <div class="color-actions">
              <button @click="copyColor(color, 'hex')" class="action-btn">
                📋 HEX
              </button>
              <button @click="copyColor(color, 'rgb')" class="action-btn">
                📋 RGB
              </button>
              <button @click="copyColor(color, 'hsl')" class="action-btn">
                📋 HSL
              </button>
              <button @click="lockColor(index)" class="action-btn" 
                      :class="{ locked: color.locked }">
                {{ color.locked ? '🔒' : '🔓' }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Вкладка 2: Анализатор -->
      <div v-else-if="activeTab === 'analyzer'" class="analyzer-tab">
        <h3>📊 Анализатор доступности</h3>
        
        <div class="contrast-grid">
          <div class="contrast-header">
            <div class="header-cell"></div>
            <div v-for="(color, index) in palette" :key="index" class="header-cell">
              <div class="color-sample" :style="{ backgroundColor: color.hex }"></div>
              <span class="color-label">{{ color.hex }}</span>
            </div>
          </div>
          
          <div v-for="(rowColor, rowIndex) in palette" :key="rowIndex" class="contrast-row">
            <div class="row-header">
              <div class="color-sample" :style="{ backgroundColor: rowColor.hex }"></div>
              <span class="color-label">{{ rowColor.hex }}</span>
            </div>
            
            <div v-for="(colColor, colIndex) in palette" :key="colIndex" class="contrast-cell">
              <div 
                class="contrast-value"
                :class="getContrastClass(rowColor, colColor)"
              >
                {{ calculateContrast(rowColor, colColor).toFixed(2) }}:1
              </div>
              <div class="wcag-rating">
                {{ getWCAGRating(rowColor, colColor) }}
              </div>
            </div>
          </div>
        </div>

        <div class="accessibility-summary">
          <h4>Рекомендации по доступности (WCAG):</h4>
          <ul>
            <li><strong>AAA</strong> (7:1+) - Отличная доступность для текста любого размера</li>
            <li><strong>AA</strong> (4.5:1+) - Хорошая доступность для обычного текста</li>
            <li><strong>A</strong> (3:1+) - Минимальная доступность для крупного текста</li>
            <li><strong>Недостаточно</strong> (&lt;3:1) - Проблемы с доступностью</li>
          </ul>
        </div>
      </div>

      <!-- Вкладка 3: Библиотека -->
      <div v-else-if="activeTab === 'library'" class="library-tab">
        <h3>📚 Библиотека палитр</h3>
        
        <div class="library-controls">
          <input 
            v-model="newCollectionName" 
            placeholder="Название коллекции"
            class="collection-input"
            @keyup.enter="saveCollection"
          >
          <button @click="saveCollection" class="save-collection-btn">
            💾 Сохранить текущую палитру
          </button>
          
          <input 
            v-model="searchQuery" 
            placeholder="Поиск по названию или тегам"
            class="search-input"
          >
        </div>

        <div v-if="collections.length === 0" class="empty-library">
          <p>Библиотека пуста. Сохраните первую палитру!</p>
        </div>

        <div v-else class="collections-grid">
          <div 
            v-for="collection in filteredCollections" 
            :key="collection.id"
            class="collection-card"
          >
            <div class="collection-header">
              <h4>{{ collection.name }}</h4>
              <span class="collection-date">{{ formatDate(collection.timestamp) }}</span>
            </div>
            
            <div class="collection-palette">
              <div 
                v-for="(color, index) in collection.palette" 
                :key="index"
                class="collection-color"
                :style="{ backgroundColor: color.hex }"
                :title="color.hex"
              ></div>
            </div>
            
            <div class="collection-info">
              <span class="collection-type">{{ collection.type }}</span>
              <span class="collection-mood">{{ collection.mood }}</span>
            </div>
            
            <div class="collection-actions">
              <button @click="loadCollection(collection)" class="load-btn">
                📂 Загрузить
              </button>
              <button @click="exportCollection(collection)" class="export-btn">
                📤 Экспорт
              </button>
              <button @click="deleteCollection(collection.id)" class="delete-btn">
                🗑️ Удалить
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Вкладка 4: Экспорт -->
      <div v-else-if="activeTab === 'export'" class="export-tab">
        <h3>📤 Экспорт палитр</h3>
        
        <div class="export-format-selector">
          <button 
            v-for="format in exportFormats" 
            :key="format.id"
            @click="selectedFormat = format.id"
            :class="{ active: selectedFormat === format.id }"
            class="format-button"
          >
            {{ format.name }}
          </button>
        </div>

        <div class="export-preview">
          <h4>Предпросмотр:</h4>
          <pre class="export-code">{{ exportCode }}</pre>
          
          <div class="export-actions">
            <button @click="copyExportCode" class="copy-btn">
              📋 Копировать код
            </button>
            <button @click="downloadExport" class="download-btn">
              ⬇️ Скачать файл
            </button>
          </div>
        </div>

        <div class="export-options">
          <label class="option-label">
            <input type="checkbox" v-model="includeComments" class="option-checkbox">
            Включать комментарии
          </label>
          
          <label class="option-label">
            <input type="checkbox" v-model="includeVariables" class="option-checkbox">
            Генерировать CSS переменные
          </label>
          
          <div class="option-group">
            <label>Имя файла:</label>
            <input v-model="fileName" class="filename-input">
            <span class="file-extension">.{{ selectedFormat === 'css' ? 'css' : selectedFormat === 'scss' ? 'scss' : 'js' }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Цветовой круг -->
    <div v-if="activeTab === 'generator'" class="color-wheel-section">
      <h3>Цветовой круг</h3>
      <div class="color-wheel-container">
        <canvas ref="colorWheelCanvas" class="color-wheel"></canvas>
        <div class="wheel-points">
          <div 
            v-for="(color, index) in palette" 
            :key="index"
            class="wheel-point"
            :style="{
              left: `${50 + 40 * Math.cos((color.h * Math.PI) / 180)}%`,
              top: `${50 + 40 * Math.sin((color.h * Math.PI) / 180)}%`,
              backgroundColor: color.hex
            }"
          ></div>
        </div>
      </div>
    </div>

    <!-- Уведомление -->
    <transition name="fade">
      <div v-if="showNotification" class="notification">
        {{ notificationMessage }}
      </div>
    </transition>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch, nextTick } from 'vue'

export default {
  name: 'ColorPaletteAdvanced',
  
  setup() {
    const colorWheelCanvas = ref(null)

    // Реактивные данные
    const activeTab = ref('generator')
    const palette = ref([])
    const baseColor = ref('#667eea')
    const paletteType = ref('analogous')
    const mood = ref('professional')
    const showNotification = ref(false)
    const notificationMessage = ref('')
    
    // Библиотека
    const collections = ref([])
    const newCollectionName = ref('')
    const searchQuery = ref('')
    
    // Экспорт
    const selectedFormat = ref('css')
    const includeComments = ref(true)
    const includeVariables = ref(true)
    const fileName = ref('color-palette')

    // Табы
    const tabs = ref([
      { id: 'generator', name: '🧬 Генерация' },
      { id: 'analyzer', name: '📊 Анализатор' },
      { id: 'library', name: '📚 Библиотека' },
      { id: 'export', name: '📤 Экспорт' }
    ])

    // Форматы экспорта
    const exportFormats = ref([
      { id: 'css', name: 'CSS' },
      { id: 'scss', name: 'SCSS' },
      { id: 'tailwind', name: 'Tailwind' },
      { id: 'css-code', name: 'CSS код' }
    ])

    // Вычисляемые свойства
    const filteredCollections = computed(() => {
      if (!searchQuery.value.trim()) return collections.value
      
      const query = searchQuery.value.toLowerCase()
      return collections.value.filter(collection => 
        collection.name.toLowerCase().includes(query) ||
        collection.type.toLowerCase().includes(query) ||
        collection.mood.toLowerCase().includes(query) ||
        collection.tags?.some(tag => tag.toLowerCase().includes(query))
      )
    })

    const exportCode = computed(() => {
      return generateExportCode(selectedFormat.value)
    })

    // Преобразование HEX в HSL
    const hexToHSL = (hex) => {
      let r = parseInt(hex.slice(1, 3), 16) / 255
      let g = parseInt(hex.slice(3, 5), 16) / 255
      let b = parseInt(hex.slice(5, 7), 16) / 255

      let max = Math.max(r, g, b)
      let min = Math.min(r, g, b)
      let h, s, l = (max + min) / 2

      if (max === min) {
        h = s = 0
      } else {
        let d = max - min
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min)
        
        switch (max) {
          case r: h = (g - b) / d + (g < b ? 6 : 0); break
          case g: h = (b - r) / d + 2; break
          case b: h = (r - g) / d + 4; break
        }
        h /= 6
      }

      return {
        h: Math.round(h * 360),
        s: Math.round(s * 100),
        l: Math.round(l * 100)
      }
    }

    // Преобразование HSL в HEX
    const hslToHex = (h, s, l) => {
      h /= 360
      s /= 100
      l /= 100

      let r, g, b

      if (s === 0) {
        r = g = b = l
      } else {
        const hue2rgb = (p, q, t) => {
          if (t < 0) t += 1
          if (t > 1) t -= 1
          if (t < 1/6) return p + (q - p) * 6 * t
          if (t < 1/2) return q
          if (t < 2/3) return p + (q - p) * (2/3 - t) * 6
          return p
        }

        const q = l < 0.5 ? l * (1 + s) : l + s - l * s
        const p = 2 * l - q

        r = hue2rgb(p, q, h + 1/3)
        g = hue2rgb(p, q, h)
        b = hue2rgb(p, q, h - 1/3)
      }

      const toHex = (x) => {
        const hex = Math.round(x * 255).toString(16)
        return hex.length === 1 ? '0' + hex : hex
      }

      return `#${toHex(r)}${toHex(g)}${toHex(b)}`
    }

    // Генерация палитры на основе настроек
    const generateFromSettings = () => {
      const baseHSL = hexToHSL(baseColor.value)
      const colors = []
      
      // Настройки по типу палитры
      const typeSettings = {
        analogous: [0, 30, 60, 90, 120],
        monochromatic: [0, 10, 20, 30, 40],
        triadic: [0, 120, 240],
        complementary: [0, 180],
        'split-complementary': [0, 150, 210],
        tetradic: [0, 90, 180, 270],
        square: [0, 90, 180, 270]
      }

      // Настройки по настроению
      const moodSettings = {
        calm: { sRange: [20, 40], lRange: [40, 60] },
        energetic: { sRange: [60, 80], lRange: [50, 70] },
        professional: { sRange: [30, 50], lRange: [30, 50] },
        playful: { sRange: [70, 90], lRange: [60, 80] },
        elegant: { sRange: [10, 30], lRange: [20, 40] },
        natural: { sRange: [40, 60], lRange: [50, 70] }
      }

      const hues = typeSettings[paletteType.value] || typeSettings.analogous
      const moodSetting = moodSettings[mood.value] || moodSettings.professional

      hues.forEach((hueOffset, index) => {
        // Сохраняем закрепленные цвета
        if (palette.value[index]?.locked) {
          colors.push(palette.value[index])
          return
        }

        const newH = (baseHSL.h + hueOffset) % 360
        const newS = moodSetting.sRange[0] + Math.random() * (moodSetting.sRange[1] - moodSetting.sRange[0])
        const newL = moodSetting.lRange[0] + Math.random() * (moodSetting.lRange[1] - moodSetting.lRange[0])

        const hex = hslToHex(newH, newS, newL)
        const rgb = hexToRGB(hex)
        
        colors.push({
          hex,
          ...rgb,
          h: newH,
          s: newS,
          l: newL,
          locked: false,
          copied: false
        })
      })

      palette.value = colors
      drawColorWheel()
      showNotificationMessage(`Сгенерирована ${paletteType.value} палитра`)
    }

    // Генерация из базового цвета
    const generateFromBaseColor = () => {
      generateFromSettings()
    }

    // Случайная продвинутая генерация
    const generateRandomAdvanced = () => {
      // Случайный базовый цвет
      baseColor.value = `#${Math.floor(Math.random() * 16777215).toString(16).padStart(6, '0')}`
      
      // Случайный тип палитры
      const types = ['analogous', 'monochromatic', 'triadic', 'complementary', 'split-complementary', 'tetradic', 'square']
      paletteType.value = types[Math.floor(Math.random() * types.length)]
      
      // Случайное настроение
      const moods = ['calm', 'energetic', 'professional', 'playful', 'elegant', 'natural']
      mood.value = moods[Math.floor(Math.random() * moods.length)]
      
      generateFromSettings()
    }

    // HEX в RGB
    const hexToRGB = (hex) => {
      const r = parseInt(hex.slice(1, 3), 16)
      const g = parseInt(hex.slice(3, 5), 16)
      const b = parseInt(hex.slice(5, 7), 16)
      return { r, g, b }
    }

    // Расчет контрастности
    const calculateContrast = (color1, color2) => {
      const luminance1 = getLuminance(color1)
      const luminance2 = getLuminance(color2)
      
      const brightest = Math.max(luminance1, luminance2)
      const darkest = Math.min(luminance1, luminance2)
      
      return (brightest + 0.05) / (darkest + 0.05)
    }

    // Получение яркости
    const getLuminance = (color) => {
      const r = color.r / 255
      const g = color.g / 255
      const b = color.b / 255
      
      const rs = r <= 0.03928 ? r / 12.92 : Math.pow((r + 0.055) / 1.055, 2.4)
      const gs = g <= 0.03928 ? g / 12.92 : Math.pow((g + 0.055) / 1.055, 2.4)
      const bs = b <= 0.03928 ? b / 12.92 : Math.pow((b + 0.055) / 1.055, 2.4)
      
      return 0.2126 * rs + 0.7152 * gs + 0.0722 * bs
    }

    // Класс контрастности
    const getContrastClass = (color1, color2) => {
      const contrast = calculateContrast(color1, color2)
      
      if (contrast >= 7) return 'excellent'
      if (contrast >= 4.5) return 'good'
      if (contrast >= 3) return 'acceptable'
      return 'poor'
    }

    // Рейтинг WCAG
    const getWCAGRating = (color1, color2) => {
      const contrast = calculateContrast(color1, color2)
      
      if (contrast >= 7) return 'AAA (Отлично)'
      if (contrast >= 4.5) return 'AA (Хорошо)'
      if (contrast >= 3) return 'A (Достаточно)'
      return 'Недостаточно'
    }

    // Копирование цвета
    const copyColor = async (color, format) => {
      let textToCopy
      
      switch(format) {
        case 'hex':
          textToCopy = color.hex
          break
        case 'rgb':
          textToCopy = `rgb(${color.r}, ${color.g}, ${color.b})`
          break
        case 'hsl':
          textToCopy = `hsl(${color.h}, ${color.s}%, ${color.l}%)`
          break
        default:
          textToCopy = color.hex
      }
      
      try {
        await navigator.clipboard.writeText(textToCopy)
        showNotificationMessage(`Скопировано: ${textToCopy}`)
      } catch (err) {
        console.error('Ошибка копирования:', err)
        showNotificationMessage('Ошибка копирования')
      }
    }

    // Закрепление цвета
    const lockColor = (index) => {
      palette.value[index].locked = !palette.value[index].locked
      showNotificationMessage(
        palette.value[index].locked 
          ? 'Цвет закреплен 🔒' 
          : 'Цвет разблокирован 🔓'
      )
    }

    // Сохранение коллекции
    const saveCollection = () => {
      if (!palette.value.length) {
        showNotificationMessage('Сначала сгенерируйте палитру!')
        return
      }

      const name = newCollectionName.value.trim() || 
                   `Палитра ${new Date().toLocaleDateString('ru-RU')}`
      
      const collection = {
        id: Date.now(),
        name: name,
        palette: palette.value.map(c => ({
          hex: c.hex,
          r: c.r,
          g: c.g,
          b: c.b,
          h: c.h,
          s: c.s,
          l: c.l
        })),
        type: paletteType.value,
        mood: mood.value,
        baseColor: baseColor.value,
        tags: [],
        timestamp: new Date().toISOString()
      }
      
      collections.value.push(collection)
      localStorage.setItem('colorCollections', JSON.stringify(collections.value))
      newCollectionName.value = ''
      showNotificationMessage('Коллекция сохранена!')
    }

    // Загрузка коллекции
    const loadCollection = (collection) => {
      palette.value = collection.palette.map(c => ({
        ...c,
        locked: false,
        copied: false
      }))
      baseColor.value = collection.baseColor
      paletteType.value = collection.type
      mood.value = collection.mood
      activeTab.value = 'generator'
      showNotificationMessage(`Загружена коллекция "${collection.name}"`)
      drawColorWheel()
    }

    // Удаление коллекции
    const deleteCollection = (id) => {
      if (confirm('Удалить эту коллекцию?')) {
        collections.value = collections.value.filter(c => c.id !== id)
        localStorage.setItem('colorCollections', JSON.stringify(collections.value))
        showNotificationMessage('Коллекция удалена')
      }
    }

    // Экспорт коллекции
    const exportCollection = (collection) => {
      palette.value = collection.palette
      baseColor.value = collection.baseColor
      activeTab.value = 'export'
      showNotificationMessage('Готово к экспорту!')
    }

    // Генерация кода экспорта
    const generateExportCode = (format) => {
      const colors = palette.value
      if (!colors.length) return '// Сначала сгенерируйте палитру'
      
      let code = ''
      const comment = includeComments.value ? '// ' : ''
      const nl = '\n'
      
      switch(format) {
        case 'css':
          code += `${comment}CSS переменные для цветовой палитры${nl}${nl}`
          code += ':root {'
          
          colors.forEach((color, i) => {
            if (includeVariables.value) {
              code += `${nl}  --color-${i + 1}: ${color.hex};`
              code += `${nl}  --color-${i + 1}-rgb: ${color.r}, ${color.g}, ${color.b};`
            }
          })
          
          if (includeVariables.value) {
            code += `${nl}${nl}  /* Основные цвета */`
            code += `${nl}  --primary-color: var(--color-1);`
            code += `${nl}  --secondary-color: var(--color-2);`
            code += `${nl}  --accent-color: var(--color-3);`
            code += `${nl}  --background-color: var(--color-4);`
            code += `${nl}  --text-color: var(--color-5);`
          }
          
          code += `${nl}}`
          break
          
        case 'scss':
          code += `${comment}SCSS переменные для цветовой палитры${nl}${nl}`
          
          colors.forEach((color, i) => {
            if (includeVariables.value) {
              code += `$color-${i + 1}: ${color.hex};${nl}`
              code += `$color-${i + 1}-rgb: ${color.r}, ${color.g}, ${color.b};${nl}`
            }
          })
          
          if (includeVariables.value) {
            code += `${nl}${comment}Основные цвета${nl}`
            code += `$primary-color: $color-1;${nl}`
            code += `$secondary-color: $color-2;${nl}`
            code += `$accent-color: $color-3;${nl}`
            code += `$background-color: $color-4;${nl}`
            code += `$text-color: $color-5;${nl}`
          }
          break
          
        case 'tailwind':
          code += `${comment}Tailwind конфигурация${nl}${nl}`
          code += 'module.exports = {'
          code += `${nl}  theme: {`
          code += `${nl}    extend: {`
          code += `${nl}      colors: {`
          code += `${nl}        primary: {`
          
          colors.forEach((color, i) => {
            code += `${nl}          ${i + 1}: '${color.hex}',`
          })
          
          code += `${nl}        }`
          code += `${nl}      }`
          code += `${nl}    }`
          code += `${nl}  }`
          code += `${nl}}`
          break
          
        case 'css-code':
          code += `${comment}Готовые CSS классы${nl}${nl}`
          
          colors.forEach((color, i) => {
            code += `.color-${i + 1} { color: ${color.hex}; }${nl}`
            code += `.bg-color-${i + 1} { background-color: ${color.hex}; }${nl}`
            code += `.border-color-${i + 1} { border-color: ${color.hex}; }${nl}`
          })
          
          code += `${nl}${comment}Компоненты${nl}`
          code += `.primary-button {`
          code += `${nl}  background-color: ${colors[0]?.hex || '#667eea'};`
          code += `${nl}  color: white;`
          code += `${nl}  padding: 10px 20px;`
          code += `${nl}  border-radius: 5px;`
          code += `${nl}}`
          break
      }
      
      return code
    }

    // Копирование кода экспорта
    const copyExportCode = async () => {
      try {
        await navigator.clipboard.writeText(exportCode.value)
        showNotificationMessage('Код экспорта скопирован!')
      } catch (err) {
        console.error('Ошибка копирования:', err)
        showNotificationMessage('Ошибка копирования')
      }
    }

    // Скачивание файла экспорта
    const downloadExport = () => {
      const extension = selectedFormat.value === 'css' ? 'css' : 
                       selectedFormat.value === 'scss' ? 'scss' : 'js'
      const filename = `${fileName.value}.${extension}`
      const blob = new Blob([exportCode.value], { type: 'text/plain' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = filename
      document.body.appendChild(a)
      a.click()
      document.body.removeChild(a)
      URL.revokeObjectURL(url)
      showNotificationMessage(`Файл ${filename} скачан!`)
    }

    // Форматирование даты
    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('ru-RU')
    }

    // Рисование цветового круга
    const drawColorWheel = () => {
      nextTick(() => {
        const canvas = colorWheelCanvas.value
        if (!canvas) return
        
        const ctx = canvas.getContext('2d')
        const width = canvas.width
        const height = canvas.height
        const centerX = width / 2
        const centerY = height / 2
        const radius = Math.min(width, height) / 2 - 10
        
        // Очищаем canvas
        ctx.clearRect(0, 0, width, height)
        
        // Рисуем цветовой круг
        for (let angle = 0; angle < 360; angle += 1) {
          const startAngle = (angle - 0.5) * Math.PI / 180
          const endAngle = (angle + 0.5) * Math.PI / 180
          
          for (let r = 0; r < radius; r += 1) {
            const saturation = r / radius
            const color = hslToHex(angle, saturation * 100, 50)
            
            ctx.beginPath()
            ctx.moveTo(centerX, centerY)
            ctx.arc(centerX, centerY, r, startAngle, endAngle)
            ctx.closePath()
            
            ctx.fillStyle = color
            ctx.fill()
          }
        }
        
        // Центральный круг (белый)
        ctx.beginPath()
        ctx.arc(centerX, centerY, radius * 0.3, 0, Math.PI * 2)
        ctx.fillStyle = 'white'
        ctx.fill()
      })
    }

    // Показ уведомления
    const showNotificationMessage = (message) => {
      notificationMessage.value = message
      showNotification.value = true
      
      setTimeout(() => {
        showNotification.value = false
      }, 3000)
    }

    // Инициализация
    onMounted(() => {
      // Загружаем сохраненные коллекции
      const saved = localStorage.getItem('colorCollections')
      if (saved) {
        collections.value = JSON.parse(saved)
      }
      
      // Генерируем начальную палитру
      generateFromSettings()
      
      // Устанавливаем размер canvas
      nextTick(() => {
        if (colorWheelCanvas.value) {
          colorWheelCanvas.value.width = 400
          colorWheelCanvas.value.height = 400
          drawColorWheel()
        }
      })
    })

    // Наблюдатель за палитрой
    watch(palette, () => {
      drawColorWheel()
    }, { deep: true })

    return {
      // Refs
      colorWheelCanvas,
      activeTab,
      palette,
      baseColor,
      paletteType,
      mood,
      showNotification,
      notificationMessage,
      collections,
      newCollectionName,
      searchQuery,
      selectedFormat,
      includeComments,
      includeVariables,
      fileName,
      tabs,
      exportFormats,
      
      // Computed
      filteredCollections,
      exportCode,
      
      // Methods
      generateFromBaseColor,
      generateFromSettings,
      generateRandomAdvanced,
      calculateContrast,
      getContrastClass,
      getWCAGRating,
      copyColor,
      lockColor,
      saveCollection,
      loadCollection,
      deleteCollection,
      exportCollection,
      copyExportCode,
      downloadExport,
      formatDate,
      drawColorWheel
    }
  }
}
</script>

<style scoped>
.palette-advanced {
  max-width: 1400px;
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
  margin-bottom: 1.5rem;
}

.tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.tab-button {
  padding: 12px 24px;
  background-color: white;
  border: 2px solid #667eea;
  color: #667eea;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: all 0.3s ease;
  min-width: 150px;
}

.tab-button:hover {
  background-color: #667eea;
  color: white;
  transform: translateY(-2px);
}

.tab-button.active {
  background-color: #667eea;
  color: white;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.tab-content {
  background-color: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

/* Генератор */
.advanced-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
  margin-bottom: 2rem;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.control-group label {
  font-weight: bold;
  color: #333;
  font-size: 0.95rem;
}

.color-picker {
  width: 60px;
  height: 60px;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  padding: 0;
}

.color-preview {
  width: 30px;
  height: 30px;
  border-radius: 5px;
  margin-top: 5px;
  border: 1px solid #ddd;
}

.color-value {
  font-family: monospace;
  font-size: 0.9rem;
  color: #666;
}

.select-input {
  padding: 10px;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  font-size: 1rem;
  background-color: white;
  transition: border-color 0.3s;
}

.select-input:focus {
  outline: none;
  border-color: #667eea;
}

.generate-btn {
  padding: 15px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-size: 1.1rem;
  font-weight: bold;
  transition: transform 0.3s, box-shadow 0.3s;
  align-self: center;
}

.generate-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.advanced-palette {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 2rem;
}

.advanced-color-card {
  height: 220px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 20px;
  position: relative;
  transition: transform 0.3s;
}

.advanced-color-card:hover {
  transform: translateY(-5px);
}

.color-info {
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 15px;
  border-radius: 8px;
  backdrop-filter: blur(5px);
}

.color-formats {
  font-family: monospace;
  font-size: 0.85rem;
  margin-bottom: 10px;
}

.color-formats div {
  margin-bottom: 3px;
}

.contrast-info {
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid rgba(255,255,255,0.2);
}

.contrast-ratio {
  font-weight: bold;
  padding: 5px 10px;
  border-radius: 5px;
  font-size: 0.9rem;
  display: inline-block;
  margin-right: 10px;
}

.contrast-ratio.excellent {
  background-color: #28a745;
  color: white;
}

.contrast-ratio.good {
  background-color: #17a2b8;
  color: white;
}

.contrast-ratio.acceptable {
  background-color: #ffc107;
  color: black;
}

.contrast-ratio.poor {
  background-color: #dc3545;
  color: white;
}

.wcag-rating {
  font-size: 0.85rem;
  opacity: 0.9;
  margin-top: 5px;
}

.color-actions {
  display: flex;
  gap: 8px;
  justify-content: center;
}

.action-btn {
  padding: 8px 15px;
  background-color: rgba(255, 255, 255, 0.9);
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.2s;
}

.action-btn:hover {
  background-color: white;
  transform: scale(1.05);
}

.action-btn.locked {
  background-color: #28a745;
  color: white;
}

/* Анализатор */
.contrast-grid {
  display: grid;
  grid-template-columns: 120px repeat(5, 1fr);
  gap: 1px;
  background-color: #ddd;
  border: 1px solid #ddd;
  margin: 2rem 0;
  overflow-x: auto;
}

.contrast-header, .contrast-row {
  display: contents;
}

.header-cell, .row-header, .contrast-cell {
  background-color: white;
  padding: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 80px;
}

.row-header {
  font-weight: bold;
  position: sticky;
  left: 0;
  z-index: 1;
}

.color-sample {
  width: 40px;
  height: 40px;
  border-radius: 5px;
  border: 1px solid #ddd;
  margin-bottom: 5px;
}

.color-label {
  font-family: monospace;
  font-size: 0.8rem;
  text-align: center;
  word-break: break-all;
}

.contrast-value {
  font-weight: bold;
  font-size: 0.9rem;
  margin-bottom: 5px;
  padding: 3px 6px;
  border-radius: 3px;
}

.accessibility-summary {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  margin-top: 2rem;
}

.accessibility-summary ul {
  list-style-type: none;
  padding: 0;
}

.accessibility-summary li {
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.accessibility-summary li:last-child {
  border-bottom: none;
}

/* Библиотека */
.library-controls {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 15px;
  margin-bottom: 2rem;
  align-items: end;
}

.collection-input, .search-input {
  padding: 10px;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  font-size: 1rem;
}

.save-collection-btn {
  padding: 10px 20px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}

.empty-library {
  text-align: center;
  padding: 4rem;
  color: #666;
  font-style: italic;
}

.collections-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.collection-card {
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  transition: transform 0.3s;
}

.collection-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.collection-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 15px;
}

.collection-header h4 {
  margin: 0;
  color: #333;
  flex: 1;
}

.collection-date {
  font-size: 0.8rem;
  color: #666;
  white-space: nowrap;
  margin-left: 10px;
}

.collection-palette {
  display: flex;
  height: 40px;
  border-radius: 5px;
  overflow: hidden;
  margin-bottom: 15px;
}

.collection-color {
  flex: 1;
  transition: flex 0.3s;
}

.collection-color:hover {
  flex: 2;
}

.collection-info {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.collection-type, .collection-mood {
  padding: 3px 8px;
  background-color: #e9ecef;
  border-radius: 15px;
  font-size: 0.8rem;
  color: #666;
}

.collection-actions {
  display: flex;
  gap: 10px;
}

.load-btn, .export-btn, .delete-btn {
  flex: 1;
  padding: 8px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 0.9rem;
}

.load-btn {
  background-color: #17a2b8;
  color: white;
}

.export-btn {
  background-color: #6c757d;
  color: white;
}

.delete-btn {
  background-color: #dc3545;
  color: white;
}

/* Экспорт */
.export-format-selector {
  display: flex;
  gap: 10px;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.format-button {
  padding: 10px 20px;
  background-color: white;
  border: 2px solid #667eea;
  color: #667eea;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s;
}

.format-button:hover {
  background-color: #667eea;
  color: white;
}

.format-button.active {
  background-color: #667eea;
  color: white;
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
}

.export-preview {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 2rem;
}

.export-code {
  background-color: #282c34;
  color: #abb2bf;
  padding: 20px;
  border-radius: 5px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  line-height: 1.5;
  margin: 1rem 0;
  max-height: 300px;
  overflow-y: auto;
}

.export-actions {
  display: flex;
  gap: 15px;
  margin-top: 1rem;
}

.copy-btn, .download-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

.copy-btn {
  background-color: #17a2b8;
  color: white;
}

.download-btn {
  background-color: #28a745;
  color: white;
}

.export-options {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.option-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}

.option-checkbox {
  width: 18px;
  height: 18px;
}

.option-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.filename-input {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 5px;
  flex: 1;
}

.file-extension {
  color: #666;
  font-family: monospace;
}

/* Цветовой круг */
.color-wheel-section {
  background-color: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.color-wheel-section h3 {
  margin-bottom: 20px;
  color: #333;
  text-align: center;
}

.color-wheel-container {
  position: relative;
  width: 400px;
  height: 400px;
  margin: 0 auto;
}

.color-wheel {
  width: 100%;
  height: 100%;
  border-radius: 50%;
}

.wheel-points {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.wheel-point {
  position: absolute;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 3px solid white;
  box-shadow: 0 2px 10px rgba(0,0,0,0.3);
  transform: translate(-50%, -50%);
}

/* Уведомление */
.notification {
  position: fixed;
  bottom: 30px;
  right: 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px 30px;
  border-radius: 10px;
  box-shadow: 0 6px 25px rgba(0,0,0,0.2);
  z-index: 1000;
  font-weight: bold;
  max-width: 300px;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Адаптивность */
@media (max-width: 768px) {
  .tabs {
    flex-direction: column;
  }
  
  .tab-button {
    width: 100%;
  }
  
  .advanced-controls {
    grid-template-columns: 1fr;
  }
  
  .advanced-palette {
    grid-template-columns: 1fr;
  }
  
  .color-wheel-container {
    width: 300px;
    height: 300px;
  }
  
  .app-header h1 {
    font-size: 2rem;
  }
  
  .contrast-grid {
    grid-template-columns: 100px repeat(3, 1fr);
    font-size: 0.8rem;
  }
  
  .collections-grid {
    grid-template-columns: 1fr;
  }
  
  .library-controls {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .color-wheel-container {
    width: 250px;
    height: 250px;
  }
  
  .contrast-grid {
    grid-template-columns: 80px repeat(2, 1fr);
  }
}
</style>