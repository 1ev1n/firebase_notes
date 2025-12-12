# Firebase Notes App

Приложение для работы с заметками на Flutter с использованием Firebase Cloud Firestore.

## Описание проекта

Это Flutter-приложение демонстрирует интеграцию с Firebase Cloud Firestore для реализации полноценных CRUD операций (создание, чтение, обновление, удаление) заметок с синхронизацией в реальном времени.

## Технологии

- **Flutter** - кроссплатформенный фреймворк для разработки мобильных приложений
- **Firebase Core** (`firebase_core: ^3.6.0`) - базовая библиотека для работы с Firebase
- **Cloud Firestore** (`cloud_firestore: ^5.4.4`) - NoSQL база данных для хранения и синхронизации заметок

## Структура проекта

```
lib/
├── main.dart                 # Точка входа, инициализация Firebase
├── firebase_options.dart      # Конфигурация Firebase (генерируется через CLI)
├── models/
│   └── note.dart             # Модель данных Note
└── pages/
    └── notes_page.dart       # Основной экран с CRUD операциями
```

## Настройка Firebase

### Вариант А: Использование FlutterFire CLI (рекомендуется)

1. Установите FlutterFire CLI (один раз на машину):
   ```bash
   dart pub global activate flutterfire_cli
   ```

2. Авторизуйтесь в Google (откроется браузер):
   ```bash
   flutterfire configure
   ```

3. Выберите/создайте проект Firebase и платформы (Android, iOS - при наличии macOS, Web - опционально).

4. В корне проекта появится файл `lib/firebase_options.dart` с автоматически настроенными параметрами.

### Вариант Б: Ручная настройка (альтернатива)

1. Создайте проект на [Firebase Console](https://console.firebase.google.com)

2. Добавьте приложение Android (package: `com.example.firebase_notes_app_grigorev`), скачайте `google-services.json` в `android/app/`

3. Для iOS добавьте приложение, скачайте `GoogleService-Info.plist` в `ios/Runner/`

4. Вручную создайте `lib/firebase_options.dart` с вашими credentials

## Настройка Cloud Firestore

1. В Firebase Console перейдите в раздел **Firestore Database**

2. Создайте базу данных в режиме **тестовом режиме** (для учебных целей)

3. Создайте коллекцию `notes` со следующими полями:
   - `title` (string) - заголовок заметки
   - `content` (string) - содержимое заметки
   - `createdAt` (timestamp) - дата создания
   - `updatedAt` (timestamp) - дата обновления

### Правила безопасности Firestore (учебные)

Для учебных целей используются временно ослабленные правила:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      // Разрешить чтение/запись всем в рамках практики
      allow read, write: if true;
    }
  }
}
```

**⚠️ ВАЖНО:** В продакшене эти правила недопустимы, так как открывают БД всему интернету. Для продакшена необходимо использовать:
- Аутентификацию (`firebase_auth`)
- Правила вида: `allow read, write: if request.auth != null;`
- Или более строгие правила: `allow read, write: if request.auth.uid == userId;`

## Установка зависимостей

```bash
flutter pub get
```

## Запуск приложения

```bash
flutter run
```

## Функциональность

### Реализованные CRUD операции:

1. **Create (Создание)** - добавление новой заметки через диалоговое окно
2. **Read (Чтение)** - отображение списка заметок в реальном времени через `StreamBuilder`
3. **Update (Обновление)** - редактирование существующей заметки по нажатию
4. **Delete (Удаление)** - удаление заметки с подтверждением

### Дополнительные возможности:

- ✅ Валидация (нельзя создать заметку с пустым заголовком)
- ✅ Обработка ошибок с отображением через Snackbar
- ✅ Уведомления об успешных операциях
- ✅ Подтверждение удаления через диалог
- ✅ Форматирование даты создания заметки
- ✅ Пустое состояние при отсутствии заметок
- ✅ Индикатор загрузки
- ✅ Сортировка заметок по дате создания (новые сверху)

## Контрольные точки

### Контрольная точка 1: Проект компилируется и запускается
- ✅ Проект создан и настроен
- ✅ Зависимости добавлены в `pubspec.yaml`
- ✅ Приложение запускается без ошибок

### Контрольная точка 2: Firebase настроен
- ✅ В проекте есть `firebase_options.dart`
- ✅ Сборка проходит без ошибок
- ⚠️ Требуется выполнить `flutterfire configure` для генерации актуального файла

### Контрольная точка 3: Firebase инициализирован
- ✅ `Firebase.initializeApp()` вызывается в `main.dart`
- ✅ Приложение запускается без падений на старте

### Контрольная точка 4: Firestore настроен
- ✅ Коллекция `notes` создана в Firebase Console
- ✅ Правила безопасности установлены (учебные)
- ✅ Можно создавать документы через консоль Firebase

### Контрольная точка 5: CRUD работает
- ✅ Добавление заметки создает документ в `notes`
- ✅ Список обновляется в реальном времени
- ✅ Редактирование изменяет документ
- ✅ Удаление работает корректно

## Скриншоты

Для отчета необходимо сделать скриншоты:
1. Настроенного проекта Firebase (страница проекта или Firestore с коллекцией notes)
2. Запущенного приложения со списком (пустого или с данными)
3. После добавления заметки (элемент появился в списке)
4. После редактирования (обновленный заголовок/текст)
5. После удаления (элемент исчез)

## Безопасность

### Что нужно изменить в продакшене:

1. **Аутентификация:**
   ```dart
   // Добавить firebase_auth в pubspec.yaml
   // Реализовать анонимный вход или email/password
   await FirebaseAuth.instance.signInAnonymously();
   ```

2. **Правила Firestore:**
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /notes/{noteId} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```

3. **Владение данными пользователя:**
   - Хранить заметки в `users/{uid}/notes/{noteId}`
   - Правила: `allow read, write: if request.auth.uid == userId;`

## Частые проблемы и решения

### `com.google.gms.google-services` не найден
- Проверьте, что FlutterFire CLI обновил Gradle-скрипты Android
- Выполните: `flutter clean && flutter pub get`

### `Permission denied` при обращении к Firestore
- Проверьте актуальные правила безопасности в Firebase Console
- Убедитесь, что выбрана правильная БД (Firestore, а не Realtime Database)

### iOS: приложение падает на старте
- Убедитесь, что добавили `GoogleService-Info.plist` в `Runner`
- Проверьте, что Firebase инициализирован через `Firebase.initializeApp`

### Не видно Android-устройство
- Перепроверьте шаги из ПЗ №1 по установке SDK и эмулятора
- Проверьте USB-отладку для физического устройства

## Дополнительно

Для получения дополнительных баллов можно реализовать:
- Аутентификацию пользователей (`firebase_auth`)
- Владение данными (заметки в `users/{uid}/notes/`)
- Улучшенную валидацию и UX

## Ссылки

- [Официальная документация FlutterFire](https://firebase.flutter.dev/)
- [Документация Cloud Firestore](https://firebase.google.com/docs/firestore)
- [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/)

## Автор

Проект выполнен в рамках практического занятия №8 по работе с базами данных и интеграции Firebase.
