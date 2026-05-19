# GREEN-API WhatsApp Interface

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GREEN-API](https://img.shields.io/badge/GREEN--API-25D366?style=flat&logo=whatsapp&logoColor=white)

Веб-интерфейс для работы с [GREEN-API](https://green-api.com) WhatsApp API. Позволяет отправлять сообщения и файлы, а также получать информацию об инстансе прямо из браузера — без бэкенда и внешних зависимостей.

---

## Как использовать

**Шаг 1 — Получите учётные данные**

Зарегистрируйтесь на [green-api.com](https://green-api.com), создайте инстанс и скопируйте `idInstance` и `apiTokenInstance` из личного кабинета.

**Шаг 2 — Откройте интерфейс**

Откройте файл `index.html` в браузере. Введите `idInstance` и `apiTokenInstance` в соответствующие поля.

**Шаг 3 — Выполните запрос**

Выберите нужный метод, заполните дополнительные поля (если требуются) и нажмите кнопку. Ответ от API отобразится в поле ниже.

---

## Поддерживаемые методы

| Метод | Тип | Описание |
|---|---|---|
| `getSettings` | GET | Получить настройки инстанса |
| `getStateInstance` | GET | Получить состояние инстанса (авторизован / не авторизован) |
| `sendMessage` | POST | Отправить текстовое сообщение на номер телефона |
| `sendFileByUrl` | POST | Отправить файл по URL на номер телефона |

---

## Технологии

- **HTML5** — разметка и структура страницы
- **CSS3** — тёмная тема, адаптивная сетка, анимации
- **JavaScript** — Fetch API для запросов, валидация полей, форматирование ответов
- **GREEN-API** — REST API для работы с WhatsApp
