<template>
  <div id="app">
    <!-- Главная навигация -->
    <header class="app-header">
      <h1>🎨 Vue 3 Практика - Генератор палитр</h1>
      <p>Изучаем Vue 3 Composition API, реактивность и компоненты</p>
    </header>

    <!-- Навигация между примерами -->
    <nav class="navigation">
      <button 
        @click="currentDemo = 'reactive'" 
        :class="{ active: currentDemo === 'reactive' }"
        class="nav-button"
      >
        Пример 1: Реактивность
      </button>
      <button 
        @click="currentDemo = 'conditional'" 
        :class="{ active: currentDemo === 'conditional' }"
        class="nav-button"
      >
        Пример 2: Списки и условия
      </button>
      <button 
        @click="currentDemo = 'events'" 
        :class="{ active: currentDemo === 'events' }"
        class="nav-button"
      >
        Пример 3: События
      </button>
      <button 
        @click="currentDemo = 'paletteBasic'" 
        :class="{ active: currentDemo === 'paletteBasic' }"
        class="nav-button"
      >
        🎨 Практика 27: Базовый генератор
      </button>
      <button 
        @click="currentDemo = 'paletteAdvanced'" 
        :class="{ active: currentDemo === 'paletteAdvanced' }"
        class="nav-button"
      >
        🚀 Практика 28: Продвинутый генератор
      </button>
    </nav>

    <!-- Отображаем выбранный компонент -->
    <main class="main-content">
      <!-- Базовые примеры -->
      <ReactiveDemo v-if="currentDemo === 'reactive'" />
      <ConditionalListDemo v-else-if="currentDemo === 'conditional'" />
      <EventComputedDemo v-else-if="currentDemo === 'events'" />
      
      <!-- Генераторы палитр -->
      <ColorPaletteGenerator v-else-if="currentDemo === 'paletteBasic'" />
      <ColorPaletteAdvanced v-else-if="currentDemo === 'paletteAdvanced'" />
      
      <!-- Стартовая страница -->
      <div v-else class="welcome-message">
        <div class="welcome-content">
          <h2>👋 Добро пожаловать в практику Vue 3!</h2>
          <p>Выберите пример для изучения из навигации выше:</p>
          
          <div class="demo-cards">
            <div class="demo-card">
              <h3>🎯 Примеры основ</h3>
              <ul>
                <li>Реактивность и v-model</li>
                <li>Условный рендеринг</li>
                <li>Списки и события</li>
              </ul>
            </div>
            
            <div class="demo-card">
              <h3>🎨 Практика 27</h3>
              <ul>
                <li>Генерация палитр</li>
                <li>Копирование цветов</li>
                <li>Сохранение в localStorage</li>
                <li>Превью интерфейса</li>
              </ul>
            </div>
            
            <div class="demo-card">
              <h3>🚀 Практика 28</h3>
              <ul>
                <li>Продвинутая генерация</li>
                <li>Анализ доступности WCAG</li>
                <li>Библиотека коллекций</li>
                <li>Экспорт в CSS/SCSS/Tailwind</li>
              </ul>
            </div>
          </div>
          
          <div class="instructions">
            <h3>📋 Инструкции по запуску:</h3>
            <ol>
              <li>Выберите пример из навигации</li>
              <li>Изучите код компонентов</li>
              <li>Экспериментируйте с функционалом</li>
              <li>Проверьте работу в DevTools</li>
            </ol>
          </div>
        </div>
      </div>
    </main>

    <footer class="app-footer">
      <p>Vue 3 + Vite • Практика 27-28 • Генератор цветовых палитр</p>
    </footer>
  </div>
</template>

<script>
// Импортируем все компоненты
import { ref } from 'vue'
import ReactiveDemo from './components/ReactiveDemo.vue'
import ConditionalListDemo from './components/ConditionalListDemo.vue'
import EventComputedDemo from './components/EventComputedDemo.vue'
import ColorPaletteGenerator from './components/ColorPaletteGenerator.vue'
import ColorPaletteAdvanced from './components/ColorPaletteAdvanced.vue'

export default {
  name: 'App',
  
  // Регистрируем все компоненты
  components: {
    ReactiveDemo,
    ConditionalListDemo,
    EventComputedDemo,
    ColorPaletteGenerator,
    ColorPaletteAdvanced
  },

  setup() {
    // Текущий активный демо-компонент
    const currentDemo = ref('paletteBasic')

    return {
      currentDemo
    }
  }
}
</script>

<style>
/* Глобальные стили */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f5f5;
  color: #333;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Стили шапки */
.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  text-align: center;
}

.app-header h1 {
  margin-bottom: 0.5rem;
  font-size: 2.5rem;
}

.app-header p {
  opacity: 0.9;
  font-size: 1.1rem;
}

/* Навигация */
.navigation {
  display: flex;
  justify-content: center;
  gap: 1rem;
  padding: 1.5rem;
  background-color: white;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  flex-wrap: wrap;
}

.nav-button {
  padding: 0.75rem 1.5rem;
  border: 2px solid #667eea;
  background-color: transparent;
  color: #667eea;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.nav-button:hover {
  background-color: #667eea;
  color: white;
  transform: translateY(-2px);
}

.nav-button.active {
  background-color: #667eea;
  color: white;
}

/* Основное содержимое */
.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.welcome-message {
  text-align: center;
  padding: 2rem;
}

.welcome-content {
  max-width: 800px;
  margin: 0 auto;
}

.welcome-content h2 {
  margin-bottom: 1rem;
  color: #333;
}

.welcome-content > p {
  margin-bottom: 2rem;
  color: #666;
  font-size: 1.1rem;
}

.demo-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin: 3rem 0;
}

.demo-card {
  background-color: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  text-align: left;
  transition: transform 0.3s;
}

.demo-card:hover {
  transform: translateY(-5px);
}

.demo-card h3 {
  color: #667eea;
  margin-bottom: 1rem;
  font-size: 1.3rem;
}

.demo-card ul {
  list-style-type: none;
  padding: 0;
}

.demo-card li {
  padding: 0.5rem 0;
  border-bottom: 1px solid #eee;
  color: #555;
}

.demo-card li:last-child {
  border-bottom: none;
}

.instructions {
  background-color: #f8f9fa;
  padding: 2rem;
  border-radius: 10px;
  margin-top: 2rem;
  text-align: left;
}

.instructions h3 {
  color: #333;
  margin-bottom: 1rem;
}

.instructions ol {
  padding-left: 1.5rem;
  color: #555;
}

.instructions li {
  margin-bottom: 0.5rem;
}

/* Подвал */
.app-footer {
  background-color: #333;
  color: white;
  text-align: center;
  padding: 1rem;
  margin-top: auto;
}

/* Адаптивность */
@media (max-width: 768px) {
  .navigation {
    flex-direction: column;
    align-items: center;
  }
  
  .nav-button {
    width: 90%;
    text-align: center;
  }
  
  .demo-cards {
    grid-template-columns: 1fr;
  }
  
  .app-header h1 {
    font-size: 2rem;
  }
}
</style>