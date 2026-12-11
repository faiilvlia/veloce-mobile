# План проекта Veloce Mobile

## 1. Выбранный стек технологий

- **Мобильный клиент:** React Native + Expo SDK + Expo Router (TypeScript)
- **Хранение данных на устройстве:** `expo-secure-store` (JWT-токены) и `@react-native-async-storage/async-storage` (корзина)
- **Бэкенд:** Django 6.1 + Django REST Framework + SimpleJWT (общий REST API с веб-версией)
- **Сборка:** Expo Go для разработки, EAS Build / Gradle для сборки APK
