# Мастерская The Long Drive

В главном меню откройте **МОДЫ → Источники** и добавьте `https://github.com/ivantrutnev81-maker/tld-mods-catalog`. Репозиторий содержит каталог для ветки new-test (Godot 4.8). [Пример мода](https://github.com/ivantrutnev81-maker/tld-mod-optimizer) · [Релизы](https://github.com/ivantrutnev81-maker/tld-mod-optimizer/releases).

## Добавить мод

1. В отдельном публичном репозитории разместите описание, mod.json и снимки своего мода. Используйте собственный уникальный id из строчных латинских букв, цифр и подчёркиваний.
2. Соберите PCK формата 4 с файлами только в `res://mods/<id>/`. Точка входа `boot.gd` наследует Node или CanvasLayer. В корень ZIP положите mod.json и файл, указанный в entry_pck. Пример [mod.json](https://github.com/ivantrutnev81-maker/tld-mod-optimizer/blob/main/mod.json). В нём sha256 проверяет PCK, dependencies содержит список id.
3. Опубликуйте ZIP как вложение GitHub Release с тегом vX.Y.Z. Для отката сохраняйте старые релизы. Добавьте запись по образцу [catalog.json](catalog.json). В каталоге sha256 относится к ZIP указанной версии. Указывайте прямые ссылки HTTPS на PNG, JPEG или WebP. Обновите updated_at.
4. Подключайте только доверенные источники. Установленные моды выполняют код с правами игры. Хеш проверяет целостность файла и не гарантирует безопасность кода.

Каталог не содержит ресурсов игры.
