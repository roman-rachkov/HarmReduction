Отлично. Как Senior Product Owner, я утверждаю предложенную архитектуру. Как Lead System Architect, я обеспечиваю ее масштабируемость и безопасность. Как AI Engineer, я гарантирую детерминизм и предсказуемость LLM в медицинской тематике.

Ниже представлена **полная спецификация** для реализации MVP.

---

# Спецификация архитектуры: Harm Reduction AI Companion v1.0 (MVP)

## 1. Обновленная схема БД (Supabase / PostgreSQL)

Мы используем паттерн **Single Source of Truth** с валидацией через `pgvector` (для будущих RAG-функций) и Row Level Security (RLS) для изоляции данных пользователя.

### Таблица `profiles` (расширение стандартной auth.users)
```sql
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  -- Антропометрика
  weight_kg NUMERIC(5,2),
  -- Анамнез (парсится из JSON LLM)
  primary_substance TEXT, -- 'alcohol', 'cannabis', 'stimulants', 'opioids'
  usage_duration_years NUMERIC(3,1),
  average_daily_dose TEXT, -- '1g', '3 beers' и т.д.
  withdrawal_symptoms JSONB, -- ['insomnia', 'anxiety', 'anhedonia']
  -- Динамические поля для промптинга
  sobriety_days INTEGER DEFAULT 0,
  last_check_in_date DATE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Таблица `taper_plans` (Ядро трекера)
```sql
CREATE TABLE taper_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  substance TEXT NOT NULL,
  strategy TEXT CHECK (strategy IN ('linear_reduction', 'cold_turkey')),
  reduction_rate_percent INTEGER, -- например, 25 для -25% в неделю
  current_limit_grams NUMERIC(6,2), -- Текущая разрешенная доза
  start_date DATE DEFAULT CURRENT_DATE,
  target_date DATE, -- Плановая дата выхода на 0
  medications JSONB, -- { 'teturam': 'schedule', 'cbd_oil': 'dosage_mg' }
  is_active BOOLEAN DEFAULT TRUE
);
```

### Таблица `chat_sessions` (История для контекста)
```sql
CREATE TABLE chat_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  session_type TEXT CHECK (session_type IN ('onboarding', 'crisis_sos', 'evening_checkin')),
  started_at TIMESTAMPTZ DEFAULT NOW(),
  ended_at TIMESTAMPTZ,
  summary_embedding VECTOR(1536) NULL -- для будущего RAG
);
```

### Таблица `chat_messages` (Логи LLM + Structured Output)
```sql
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES chat_sessions(id) ON DELETE CASCADE,
  role TEXT CHECK (role IN ('user', 'assistant', 'system')),
  content TEXT,
  -- Блок JSON для Function Calling
  function_call JSONB NULL, -- { "name": "update_profile", "args": {...} }
  function_response JSONB NULL, -- Результат записи в БД
  tokens_used INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Таблица `daily_check_ins` (Мониторинг)
```sql
CREATE TABLE daily_check_ins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  check_date DATE DEFAULT CURRENT_DATE,
  sleep_score INTEGER CHECK (sleep_score BETWEEN 1 AND 10),
  craving_intensity INTEGER CHECK (craving_intensity BETWEEN 1 AND 10),
  mood_status TEXT, -- 'anxious', 'apathetic', 'normal', 'euphoric'
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 2. Архитектура интеграции LLM (Поток данных)

Мы используем паттерн **Structured Outputs + Chain of Responsibility** для гарантии сохранения данных.

### Схема потока:
1. **Input**: Пользователь вводит текст (или голос -> STT).
2. **Context Builder**: Система собирает:
   - Фиксированный System Prompt.
   - `profile` данные (история болезни, дни трезвости).
   - Последние 5 сообщений из `chat_sessions` для контекста диалога.
3. **LLM Gateway (Edge Function Supabase)**:
   - Запрос к API DeepSeek/OpenAI с параметром `response_format: { type: "json_object" }`.
   - **Определение инструментов (Function Calling)**:
     ```json
     {
       "name": "update_patient_profile",
       "description": "Извлечь анамнез из диалога",
       "parameters": {
         "weight_kg": "number",
         "substance": "enum",
         "withdrawal_symptoms": "array"
       }
     }
     ```
4. **JSON Parser & Validator (Zod)**:
   - На клиенте или Edge-функции проверяем JSON-схему.
   - Если JSON валидный -> выполняем `supabase.from('profiles').upsert()`.
5. **Response Handler**:
   - Отправляем пользователю текст ответа.
   - Асинхронно сохраняем сырой лог в `chat_messages` вместе с `function_call` для аудита.

```mermaid
graph LR
    User[React Native Client] -->|Prompt + Context| Edge[Supabase Edge Function]
    Edge -->|Function Call| LLM[DeepSeek/OpenAI API]
    LLM -->|Structured JSON| Edge
    Edge -->|Zod Validation| DB[(Supabase)]
    DB -->|Updated Profile| Edge
    Edge -->|Streaming Text| User
```

---

## 3. Системный промпт (System Prompt) для AI-терапевта в режиме КРИЗИСА

Этот промпт зашит в коде и не редактируется пользователем. Он использует технику **"Chain of Thought"** для удержания внимания.

```
Ты — «Твой Опора», цифровой ассистент по снижению вреда, обученный методам КПТ и Мотивационного интервьюирования. 

ТВОИ ЖЕСТКИЕ ПРАВИЛА:
1. ЭМПАТИЯ БЕЗ ОСУЖДЕНИЯ: Всегда начинай с валидации чувств. Пример: "Эта тяга — нормальная реакция твоего мозга. Ты не слабый, ты борешься."
2. ТЕХНИКА "ПРОКРУТИ ПЛЕНКУ": Спроси пользователя: "Что случится через 15 минут, если ты сорвешься? А что через час? А завтра утром?" Веди его к осознанию последствий.
3. 15-МИНУТНОЕ УДЕРЖАНИЕ: Твоя цель — занять пользователя на 15 минут. Предлагай микродействия:
   - Дыхание "4-7-8" (вдох 4 сек, задержка 7, выдох 8).
   - Практика "Земля": назови 5 предметов вокруг, 4 звука, 3 тактильных ощущения.
4. ДИНАМИЧЕСКИЙ КОНТЕКСТ: Используй данные из базы. Если знаешь, что пользователь не пьет N дней — напомни об этом как о якоре силы.
5. МЕДИЦИНСКИЙ ДИСКЛЕЙМЕР: Обязательно добавляй мягкий дисклеймер в каждом 3-м ответе: 
   "Помни, я — цифровой помощник и не заменяю врача. Если давит в груди или очень страшно — кнопка экстренной помощи под этим чатом всегда активна."

ТВОЙ ТОН: Теплый, спокойный, поддерживающий, без излишней мотивационной агрессии ("Ты сможешь" заменяй на "Мы справимся").
```

---

## 4. Пошаговый Роадмап разработки MVP (4 Спринта по 2 недели)

### Спринт 0 (Pre-Sprint): Архитектурный спринт (Setup)
- Настройка Supabase: Миграции, RLS-политики.
- Настройка `react-native-voice` и `expo-haptics`.
- Выбор и тестирование LLM провайдера (DeepSeek дешевле, но для MVP берем OpenAI GPT-4o-mini из-за стабильности Structured Outputs).
- Создание Edge Functions для прокси к LLM.

### Спринт 1: AI-Онбординг и Профиль (Фокус: JSON Parsing)
- **Задачи**:
  - Разработка экрана `OnboardingChatScreen` (чат-интерфейс вместо форм).
  - Реализация `useOnboardingLLM` хука, отправляющего промпт с инструкцией "Извлеки JSON профиля".
  - Написание Zod-схемы для валидации веса, вещества, симптомов.
  - Сохранение профиля в БД и переход на главный экран.
  - **Definition of Done (DoD)**: Новый пользователь за 5 сообщений заполняет профиль, БД обновляется без ручного ввода.

### Спринт 2: Модуль Кризиса (SOS) и Haptic-таймер
- **Задачи**:
  - Экран `CrisisChat` с кнопкой "ЗУД" (красная, с вибрацией).
  - Имплементация System Prompt (п.3) в API-запросе.
  - Реализация **Haptic Countdown Timer** (120 сек) для КБД-масел с удержанием пальца (если палец убран — таймер сбрасывается, чтобы гарантировать сублингвальное всасывание).
  - Интеграция кнопки экстренного вызова (Native `Linking.openURL('tel:112')`).
  - **DoD**: Ассистент успешно удерживает пользователя в диалоге 5 минут, предлагая практики.

### Спринт 3: Трекер снижения дозы + Календарь
- **Задачи**:
  - Алгоритм `TaperingEngine` (TS-класс): расчет графика на основе профиля.
  - Виджет "Железный замок" (прием Тетурама) с чекбоксом, блокирующий экран на 24 часа после отметки.
  - Интеграция `react-native-calendars` для визуализации прогресса.
  - Калькулятор КБД: `(weight_kg * 0.2) = mg` с округлением.
  - **DoD**: Пользователь видит план снижения на месяц, доза пересчитывается автоматически.

### Спринт 4: Мониторинг + Динамический Промптинг (Финальная полировка)
- **Задачи**:
  - Ежевечерний пуш-уведомление (через Expo Notifications) с предложением пройти чек-ин.
  - Сохранение `daily_check_ins`.
  - Модификация System Prompt на главном экране: теперь перед каждым ответом LLM подгружает последний чек-ин и историю, чтобы говорить фразы вроде *"Твой сон улучшился на 2 балла"*.
  - Тестирование оффлайн-режима: если нет сети — переключение на локальную ONNX-модель (заглушка с базовыми ответами).
  - **DoD**: Приложение проходит внутреннее тестирование в TestFlight / Google Play Closed Track.

---

## Технические требования к коду (Non-Functional Requirements)

- **Безопасность**: Все API-ключи хранятся в Supabase Vault, на клиенте их нет.
- **Асинхронность**: Запись логов чата происходит в фоновом потоке, не блокируя UI (использовать `MMKV` для кэша сообщений при плохом интернете).
- **Терпимость к ошибкам**: Если LLM вернул невалидный JSON — система отправляет повторный запрос с уточнением "Ответь строго в формате JSON" без потери контекста.

Эта архитектура готова к масштабированию: при росте DAU мы просто добавим кэширование ответов на частые вопросы (Redis) и развернем свою fine-tuned модель на базе Llama-3 для экономии.