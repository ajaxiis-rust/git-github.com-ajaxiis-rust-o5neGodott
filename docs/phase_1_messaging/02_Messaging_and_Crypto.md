# Фаза 1, Шаг 2: Отправка и Шифрование Сообщений

**Цель:** Реализовать логику отправки, получения и шифрования личных сообщений.

## Задачи

1.  **Rust Core:**
    *   **Структура `ChatMessage`:**
        *   `message_id: String` (UUID или хэш контента).
        *   `timestamp: u64` (Unix time).
        *   `sender_id: String`.
        *   `content: String` (зашифрованный текст).
        *   `signature: String` (подпись `hash(timestamp + content)`).
    *   **Изменения в `PathManager` / `EncryptedSession`:**
        *   Методы `encrypt` и `decrypt` теперь работают с сериализованной структурой `ChatMessage`.
    *   **GDExtension API:**
        *   **Сигналы:**
            *   `private_message_received(from_contact_id: String, message_json: String)`.
        *   **Функции:**
            *   `send_private_message(contact_id: String, message_content: String) -> bool`:
                1.  Создает `ChatMessage`.
                2.  Сериализует в JSON.
                3.  Вызывает `encrypt()` из `EncryptedSession`.
                4.  Возвращает зашифрованный payload в Godot для отправки по сети.

2.  **Godot Frontend:**
    *   **Интеграция с `ChatPanel.gd`:**
        *   При нажатии кнопки "Отправить":
            1.  Вызвать `send_private_message()` из GDExtension.
            2.  Полученный зашифрованный payload отправить через RPC-вызов пиру.
            3.  Добавить сообщение в UI как "отправленное, не доставлено".
    *   **Обработка Входящих Сообщений:**
        *   Создать RPC-функцию, которая принимает зашифрованный payload.
        *   В этой функции вызвать метод GDExtension для дешифровки.
        *   GDExtension после успешной дешифровки и проверки подписи должен испустить сигнал `private_message_received`.
        *   `ChatPanel.gd` (или главный скрипт) слушает этот сигнал и добавляет полученное сообщение в `RichTextLabel` активного чата.

## Ожидаемый Результат

Два пользователя могут обмениваться текстовыми сообщениями в реальном времени. Все сообщения, передаваемые по сети, зашифрованы. UI отображает как отправленные, так и полученные сообщения.
