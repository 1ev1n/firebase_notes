# Пошаговая инструкция по настройке проекта

## Шаг 1: Установка FlutterFire CLI

Выполните в терминале (один раз на вашем компьютере):

```bash
dart pub global activate flutterfire_cli
```

## Шаг 2: Настройка Firebase проекта

1. Убедитесь, что вы авторизованы в Google (откройте браузер и войдите в аккаунт Google)

2. Выполните команду в корне проекта:
```bash
flutterfire configure
```

3. Следуйте инструкциям:
   - Выберите существующий проект Firebase ИЛИ создайте новый
   - Выберите платформы (Android - обязательно, iOS - если есть Mac, Web - опционально)
   - CLI автоматически создаст файл `lib/firebase_options.dart` с правильными настройками

## Шаг 3: Создание базы данных Firestore

1. Откройте [Firebase Console](https://console.firebase.google.com)
2. Выберите ваш проект
3. Перейдите в раздел **Firestore Database**
4. Нажмите **"Create database"**
5. Выберите режим **"Start in test mode"** (для учебных целей)
6. Выберите регион (например, `europe-west` или `us-central`)
7. Нажмите **"Enable"**

## Шаг 4: Настройка правил безопасности

1. В Firebase Console перейдите в **Firestore Database** → **Rules**
2. Скопируйте правила из файла `firestore.rules` в редактор правил
3. Нажмите **"Publish"**

**Учебные правила (для практики):**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

⚠️ **Внимание:** Эти правила открывают доступ всем. Используйте только для учебных целей!

## Шаг 5: Проверка структуры коллекции

Коллекция `notes` создастся автоматически при первом добавлении заметки через приложение. Но вы можете создать её вручную:

1. В Firebase Console → Firestore Database → **Data**
2. Нажмите **"Start collection"**
3. Collection ID: `notes`
4. Document ID: оставьте пустым (автоматически)
5. Добавьте поля:
   - `title` (string) - тестовое значение, например "Тест"
   - `content` (string) - тестовое значение
   - `createdAt` (timestamp) - выберите тип timestamp
   - `updatedAt` (timestamp) - выберите тип timestamp
6. Нажмите **"Save"**

## Шаг 6: Запуск приложения

```bash
flutter clean
flutter pub get
flutter run
```

## Проверка работы

После запуска приложения вы должны увидеть:
- ✅ Экран со списком заметок (пустой или с данными из Firestore)
- ✅ Кнопку "+" для добавления новой заметки
- ✅ Возможность редактировать заметки по нажатию
- ✅ Возможность удалять заметки

## Возможные проблемы

### Ошибка: "Firebase initialization error"
- Убедитесь, что выполнили `flutterfire configure`
- Проверьте, что файл `lib/firebase_options.dart` содержит реальные значения (не "YOUR_API_KEY")

### Ошибка: "Permission denied"
- Проверьте правила безопасности в Firebase Console
- Убедитесь, что выбрали Firestore (не Realtime Database)

### Ошибка: "Collection not found"
- Это нормально! Коллекция создастся автоматически при первом добавлении заметки

## Что дальше?

После успешной настройки:
1. Протестируйте все CRUD операции
2. Сделайте скриншоты для отчета
3. Обновите README с информацией о вашем проекте Firebase


