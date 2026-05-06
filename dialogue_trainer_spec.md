# 📱 Проект: Диалог-Тренер (Dialogue Trainer PWA)
## Платформа сборки: FlutterFlow (рекомендуемая) + Firebase/Supabase
## Стиль: Glassmorphism / Apple Human Interface / Google Material 3

---

## 1. 🎨 Глобальная Дизайн-Система (Design System)

### Цветовая палитра
- **Фон (Light):** Linear Gradient `#F8FAFC` (top) → `#EEF2FF` (bottom)
- **Фон (Dark):** Linear Gradient `#0F172A` (top) → `#1E293B` (bottom)
- **Акцент (Primary):** `#3B82F6` (Apple Blue)
- **Текст (Light):** `#0F172A` (Slate 900)
- **Текст (Dark):** `#F1F5F9` (Slate 100)
- **Поверхности (Glass):** `rgba(255, 255, 255, 0.65)` + `backdrop-filter: blur(12px)`

### Типографика
- **Шрифт:** Inter / Google Sans / System UI
- **H1:** 32px / Line-height 40px / Bold
- **H2:** 24px / Line-height 32px / SemiBold
- **Body:** 16px / Line-height 24px / Regular
- **Caption:** 14px / Line-height 20px / Medium

### Компоненты UI
- **Карточки:** Border-radius 16px, Border 1px solid rgba(255,255,255,0.3), Shadow 0 4px 20px rgba(0,0,0,0.08)
- **Кнопки:** Border-radius 12px, Height 48px, Transition 0.2s ease
- **Навигация:** 
  - Mobile: Bottom Navigation Bar (Height 60px, Blur effect)
  - Desktop: Sidebar Rail (Width 80px, Collapsible)

---

## 2. 🧩 Структура Экранов и Wireframes

### Экран 1: Онбординг (Onboarding)
**Цель:** Сбор данных о пользователе для персонализации.
- **Компоновка:**
  - [Header]: Логотип "Диалог-Тренер" (минималистичный).
  - [Hero Image]: Иллюстрация (Lottie), меняющаяся в зависимости от выбранного этапа.
  - [Step Indicator]: 3 точки (прогресс).
  - [Content Area]:
    - Text: "Кто ты?"
    - Segmented Control / Cards Grid: 
      - 🧸 Детский сад (3-7)
      - 🎒 Школа (7-14)
      - 🎓 Университет (18-22)
      - 💼 Взрослый (22+)
  - [Footer Button]: "Продолжить" (Primary, Full width).
- **Логика:** При выборе сохраняется `age_group` в Profile, переход на Home.

### Экран 2: Главная (Home Dashboard)
**Цель:** Быстрый доступ к тренировкам и мотивация.
- **Компоновка:**
  - [App Bar]: Приветствие ("Привет, [Имя]!"), Аватар, Переключатель Темы.
  - [Streak Card]: Glassmorphism card. Огонь 🔥 + "Серия: 5 дней".
  - [Section: "Продолжить"]: Горизонтальный список (ListView) последних сценариев.
  - [Section: "Рекомендуемое"]: Сетка карточек (GridView) с фильтрами по возрасту.
    - Карточка сценария: Иконка темы, Название, Бейдж сложности (Цветной чипс), Время.
  - [Bottom Nav]: Дом | Каталог | Прогресс | Профиль.

### Экран 3: Каталог Сценариев (Scenario Library)
**Цель:** Поиск и выбор ситуации.
- **Компоновка:**
  - [Search Bar]: Поле ввода с иконкой лупы, скругление 12px.
  - [Filter Chips]: Горизонтальный скролл (Буллинг, Учитель, Родители, Свидание, Работа).
  - [List View]: Вертикальный список карточек.
    - Каждая карточка: Заголовок, Описание (2 строки), Рейтинг сложности (звезды/уровни).
  - [Floating Action Button]: "Случайный сценарий" (опционально).

### Экран 4: Чат-Симулятор (Chat Interface) — *Ключевой*
**Цель:** Отработка диалога с AI.
- **Компоновка:**
  - [App Bar]: Название сценария, Кнопка "Стоп/Выход", Индикатор статуса AI (печатает/слушает).
  - [Chat Area]: ListView с сообщениями.
    - Сообщение пользователя: Выравнивание справа, цвет `#3B82F6`, белый текст.
    - Сообщение AI: Выравнивание слева, стеклянный фон, темный текст.
    - *Micro-interaction:* Анимация появления сообщений (Slide Up + Fade In).
  - [Real-time Tips Overlay]: Плавающий виджет сверху чата (исчезающий). Текст: "💡 Попробуй 'Я-сообщение'".
  - [Input Area]:
    - Text Field: Multiline, авто-высота.
    - Mic Button: Круглая, градиент, анимация пульсации при записи.
    - Send Button: Иконка самолетика, активна только при тексте.
  - [Voice Visualizer]: Волновая диаграмма (Waveform) при активном голосовом вводе.

### Экран 5: Фидбек и Результаты (Post-Session)
**Цель:** Анализ прошедшего диалога.
- **Компоновка:**
  - [Header]: "Тренировка завершена!".
  - [Score Cards]: 4 карточки в сетке 2x2.
    - Уверенность (0-100%), Эмпатия, Аргументация, Спокойствие.
    - Визуализация: Круговой прогресс-бар или радиальный график.
  - [AI Summary]: Текстовый блок с рекомендациями ("Ты хорошо слушал, но перебивал").
  - [Action Buttons]: "Попробовать снова", "Дальше", "Поделиться".

### Экран 6: Прогресс (Dashboard & Analytics)
**Цель:** Долгосрочная мотивация.
- **Компоновка:**
  - [Chart]: Линейный график развития навыков за неделю (FL Chart Widget).
  - [Badges Grid]: Разблокированные достижения (серые = заблокированы).
  - [History List]: Список пройденных сценариев с датами и оценками.

---

## 3. 🗄️ Структура Данных (Firebase/Supabase Schema)

### Коллекция: `users`
```json
{
  "uid": "string (PK)",
  "email": "string",
  "display_name": "string",
  "age_group": "string (enum: preschool, school, uni, adult)",
  "role": "string (enum: learner, parent, teacher)",
  "created_at": "timestamp",
  "settings": {
    "theme": "light/dark",
    "voice_enabled": "boolean",
    "notifications": "boolean"
  },
  "stats": {
    "streak_days": "int",
    "total_sessions": "int",
    "avg_score_confidence": "float",
    "avg_score_empathy": "float"
  }
}
```

### Коллекция: `scenarios`
```json
{
  "id": "string (PK)",
  "title": "string",
  "description": "string",
  "age_group_min": "string",
  "category": "string (bullying, family, study, work)",
  "difficulty": "int (1-5)",
  "estimated_time": "int (minutes)",
  "ai_system_prompt": "text", 
  "icon_ref": "string (asset path)",
  "is_premium": "boolean"
}
```

### Коллекция: `sessions`
```json
{
  "id": "string (PK)",
  "user_id": "string (FK -> users)",
  "scenario_id": "string (FK -> scenarios)",
  "start_time": "timestamp",
  "end_time": "timestamp",
  "transcript": "array of objects [{role: 'user'|'ai', text: '...', timestamp: int}]",
  "scores": {
    "confidence": "float",
    "empathy": "float",
    "argumentation": "float",
    "stability": "float"
  },
  "feedback_text": "string",
  "badges_earned": "array of strings"
}
```

### Коллекция: `tips_library`
```json
{
  "id": "string (PK)",
  "trigger_keywords": "array of strings",
  "tip_text": "string",
  "context": "string (conflict, negotiation, apology)",
  "age_appropriate": "boolean"
}
```

---

## 4. 🔌 Интеграции и AI Настройки

### AI Конфигурация (OpenAI / Gemini через API Call)
**Endpoint:** `POST https://api.openai.com/v1/chat/completions` (или аналог для Gemini)

**System Prompt Template (Динамический):**
```text
Ты — эмпатичный, но требовательный тренер по коммуникации. 
Твоя роль: {scenario_role} (например: "Строгий учитель" или "Расстроенный друг").
Контекст ситуации: {scenario_description}.
Возраст пользователя: {user_age_group}. Адаптируй лексику под этот возраст.

Правила поведения:
1. Не давай готовых решений. Задавай уточняющие вопросы.
2. Реагируй на эмоции пользователя (если он грубит — защищайся, если мягкий — открывайся).
3. Держи диалог короткими репликами (1-3 предложения).
4. Если пользователь зашел в тупик, дай небольшую подсказку в роли персонажа.
5. После команды "[END_SESSION]" (скрытая триггер-фраза) сформируй JSON-отчет с оценками по шкале 0-100 для: confidence, empathy, argumentation, stability и кратким текстовым фидбеком.

Формат ответа во время игры: Обычный текст.
Формат ответа в конце: Строгий JSON объект.
```

### Voice Integration (Web Speech API / Native)
- **STT (Speech-to-Text):** Использовать нативный виджет распознавания речи FlutterFlow. Язык: `ru-RU`.
- **TTS (Text-to-Speech):** Виджет Text-to-Speech. Голос: Выбирать нейтральный, приятный (например, "Milena" или аналог).
- **Логика:** Кнопка микрофона активирует слушание → Текст попадает в Input Field → Авто-отправка через 1 сек тишины.

---

## 5. 🛠️ Пошаговая Инструкция по Сборке (FlutterFlow)

### Этап 1: Настройка проекта
1. Создать новый проект в FlutterFlow.
2. В настройках проекта включить **Firebase** (Auth, Firestore) или **Supabase**.
3. Подключить **API Calls**: Создать группу "AI_Service", добавить вызов к LLM провайдеру. Добавить Header `Authorization: Bearer YOUR_KEY`.
4. Настроить **Theme**: Задать глобальные цвета (Primary, Background), шрифты (Inter), скругления (16px).

### Этап 2: База данных
1. Перейти в раздел Firestore/Database.
2. Создать коллекции (`users`, `scenarios`, `sessions`) согласно JSON-схеме выше.
3. Заполнить коллекцию `scenarios` тестовыми данными (5-10 сценариев для разных возрастов).

### Этап 3: Верстка экранов (UI)
1. **Global Widgets:** Создать компоненты `GlassCard`, `PrimaryButton`, `AppBarCustom`.
2. **Onboarding Page:** Сверстать выбор возраста. Сохранять выбор в `CurrentUserDocument`.
3. **Home Page:** Использовать `ListView` и `GridView`. Привязать данные из `Scenarios` collection с фильтром `age_group <= current_user_age`.
4. **Chat Page:**
   - Создать переменные страницы: `chatHistory` (List<String>), `isLoading` (Boolean).
   - Виджет `Column` для сообщений. Цикл `ListView.builder` по истории чата.
   - Поле ввода + Кнопка отправки.
   - Действие кнопки: 
     1. Добавить сообщение пользователя в список.
     2. Сделать API Call к AI (передав историю переписки).
     3. Обновить список сообщением AI.
     4. Проверить наличие JSON в ответе (конец игры) → Навигация на экран Фидбека.

### Этап 4: Логика и Аналитика
1. **Feedback Logic:** На экране результатов распарсить JSON от AI. Отобразить значения в виджетах `CircularPercentIndicator`.
2. **Progress:** На дашборде использовать `FLChart` (Line Chart), передавая данные из подколлекции `sessions` пользователя.
3. **Gamification:** Action Flow при завершении сессии: обновить поле `streak_days` в документе пользователя.

### Этап 5: PWA и Деплой
1. В настройках проекта включить **Web App**.
2. Настроить `manifest.json`: Иконки, название, цвет темы.
3. Включить сервис-воркер для офлайн-доступа (кэширование оболочки).
4. Deploy to Web (хостинг FlutterFlow или экспорт кода для Vercel/Netlify).

---

## 6. 💡 Рекомендации по No-Code Виджетам

| Функция | Рекомендуемый Виджет/Плагин (FlutterFlow) | Альтернатива (Bubble/Glide) |
| :--- | :--- | :--- |
| **Чат интерфейс** | Custom Column + ListView Builder | Repeating Group (Bubble) |
| **Графики** | FL Chart (Line, Pie, Bar) | Chart Element (Glide) |
| **AI Запросы** | API Call Component (JSON Parse) | API Connector (Bubble) |
| **Голос ввод** | Speech To Text (Native Action) | Voice Input Plugin |
| **Анимации** | Lottie Animation Widget | Lottie File |
| **Хранение файлов** | Firebase Storage | AWS S3 Connector |
| **Уведомления** | Firebase Cloud Messaging | OneSignal Plugin |

---

## 7. Примеры Сценариев для Базы Данных

1. **"Двойка у доски"** (Школа)
   - *Роль AI:* Строгий учитель математики.
   - *Задача:* Объяснить причину неудачи, не перекладывая вину, и договориться о пересдаче.
   
2. **"Новый в классе"** (Университет)
   - *Роль AI:* Студент-староста, немного высокомерный.
   - *Задача:* Влиться в коллектив, узнать расписание, не показаться навязчивым.

3. **"Разговор о повышении"** (Взрослый)
   - *Роль AI:* Занятый директор, скептически настроенный.
   - *Задача:* Аргументированно доказать свою ценность цифрами, сохранить уважительный тон.

---
*Документ подготовлен для реализации на платформе FlutterFlow. Архитектура адаптирована для масштабирования и поддержки PWA стандартов.*
