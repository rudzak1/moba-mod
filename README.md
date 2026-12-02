# Minecraft MOBA (Fabric 1.20.1)

## Сборка
1. Установите JDK 17 и Gradle 8.x (или откройте папку в IntelliJ IDEA — она всё скачает сама).
2. В папке проекта один раз: `gradle wrapper --gradle-version 8.5`, затем `./gradlew build`
   (Windows: `gradlew.bat build`).
3. Готовый мод: `build/libs/moba-0.1.0.jar`.

## Установка
Fabric Loader 0.15+ для 1.20.1 + Fabric API 0.92.2+1.20.1 → положите их и `moba-0.1.0.jar` в папку `mods`.

## Игра
- `/moba hero pyromancer` или `/moba hero shadowblade`
- Способности: Z X C V (меняется в Управление → MOBA)
