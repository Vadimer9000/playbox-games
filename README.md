# PlayBox Games 🎮

Android-приложение со сборником мини-игр и сетевым взаимодействием.

Написано на **Kotlin** с использованием **Jetpack Compose** (`com.playbox.games`).

---

## 📁 Структура проекта

```text
playbox-games/
├── .github/workflows/
│   └── build-apk.yml                # CI/CD: сборка APK через GitHub Actions
├── app/src/main/
│   ├── AndroidManifest.xml          # Манифест приложения и разрешения
│   ├── java/com/playbox/games/
│   │   ├── data/                    # Локальные данные и настройки
│   │   ├── games/                   # Логика и механики мини-игр
│   │   ├── model/                   # Модели данных и состояний
│   │   ├── network/                 # Сетевой слой (мультиплеер / API)
│   │   └── ui/
│   │       ├── components/          # Переиспользуемые UI-компоненты
│   │       ├── screens/             # Экраны меню и игр
│   │       └── theme/               # Тема, цвета и типографика
│   └── res/                         # Ресурсы (иконки, строки, темы)
├── build.gradle.kts                 # Корневая конфигурация Gradle
├── settings.gradle.kts              # Настройки модулей проекта
└── gradle/libs.versions.toml        # Каталог версий зависимостей
```

---

## 🚀 Сборка

Сборка APK выполняется автоматически через GitHub Actions (`.github/workflows/build-apk.yml`).
