# Фаза 1, Шаг 1: UI Чата и Контактов

**Цель:** Создать пользовательский интерфейс для взаимодействия с чатом.

## Структура UI (Сцены Godot)

1.  **`ChatView.tscn` (Главный вид):**
    *   **Тип:** `Control`
    *   **Структура:** `HSplitContainer`
        *   **Левая часть:** `ContactList.tscn`
        *   **Правая часть:** `ChatPanel.tscn`

2.  **`ContactList.tscn` (Список контактов):**
    *   **Тип:** `PanelContainer`
    *   **Структура:** `VBoxContainer`
        *   `LineEdit` (для ввода `unique_id` нового контакта).
        *   `Button` ("Добавить контакт").
        *   `ScrollContainer`
            *   `VBoxContainer` (для динамического добавления `ContactEntry.tscn`).
    *   **Скрипт (`ContactList.gd`):**
        *   **Сигнал:** `contact_selected(contact_id)`.
        *   **Логика:**
            *   При нажатии на кнопку "Добавить" вызывает метод GDExtension `add_contact(id)`.
            *   При успешном добавлении (через сигнал из Rust) создает экземпляр `ContactEntry.tscn` и добавляет его в список.
            *   При клике на запись в списке испускает сигнал `contact_selected`.

3.  **`ContactEntry.tscn` (Запись в списке контактов):**
    *   **Тип:** `PanelContainer`
    *   **Структура:** `HBoxContainer`
        *   `TextureRect` (аватар).
        *   `Label` (имя/ID контакта).
        *   `Label` (статус онлайн/офлайн).
    *   **Скрипт (`ContactEntry.gd`):**
        *   Хранит `contact_id`.
        *   Обрабатывает клик и сообщает родительскому `ContactList`, что он выбран.

4.  **`ChatPanel.tscn` (Панель чата):**
    *   **Тип:** `VBoxContainer`
    *   **Структура:**
        *   `RichTextLabel` (для отображения истории сообщений).
        *   `HSplitContainer`
            *   `TextEdit` (для ввода сообщения).
            *   `Button` ("Отправить").
    *   **Скрипт (`ChatPanel.gd`):**
        *   **Функция `load_history(contact_id)`:**
            *   Вызывает метод GDExtension `get_message_history(contact_id)`.
            *   Очищает `RichTextLabel` и заполняет его полученной историей.
        *   **Логика:**
            *   При нажатии "Отправить" вызывает `send_private_message(contact_id, message_text)`.
            *   При получении нового сообщения (через сигнал из Rust) добавляет его в `RichTextLabel`.

## Ожидаемый Результат

Готовый, но пока не подключенный к логике, интерфейс чата. Пользователь может видеть список контактов, выбирать чат, вводить текст и нажимать кнопки.
