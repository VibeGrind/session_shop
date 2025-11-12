# LZT Market API - Полная документация для интеграции

## Базовая информация

- **Base URI**: `https://api.lzt.market`
- **Протокол**: OAuth 2.0 (RFC 6749)
- **Формат данных**: JSON
- **Документация**: https://github.com/NztForum/Lolzteam-Public-API

---

## 1. Аутентификация

### 1.1. Получение API токена

API использует OAuth 2.0 с различными grant types:

**Поддерживаемые методы авторизации:**
- Authorization code (код авторизации)
- Implicit (неявный)
- Refresh token (токен обновления)
- JWT bearer

**Не поддерживаются:**
- User credentials (учетные данные пользователя)
- Client credentials (учетные данные клиента)

### 1.2. Необходимые Scope

Для работы с Market API требуется комбинированный scope:

```
read+post+market
```

**Доступные scope:**
- `read` - Доступ на чтение контента
- `post` - Разрешение на создание/изменение контента
- `usercp` - Доступ к панели управления пользователя
- `conversate` - Возможности обмена сообщениями
- `admincp` - Административные функции
- `market` - Функции маркетплейса

### 1.3. Конфигурация токенов

| Параметр | Значение |
|----------|----------|
| **Access token TTL** | 180 дней |
| **Authorization code TTL** | 30 секунд |
| **Refresh token TTL** | 180 дней |
| **Authorization endpoint** | `/oauth/authorize` |
| **Token exchange endpoint** | `/oauth/token` |

### 1.4. Использование токена в запросах

#### Метод 1: Bearer Header (рекомендуется)

```bash
curl -X GET "https://api.lzt.market/telegram" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

#### Метод 2: Query Parameter

```bash
curl -X GET "https://api.lzt.market/telegram?oauth_token=YOUR_ACCESS_TOKEN"
```

### 1.5. Двухфакторная аутентификация (2FA)

Если у пользователя включена 2FA:

1. Отправьте стандартные учетные данные на `/oauth/token`
2. Получите HTTP 202 с заголовком `X-Api-Tfa-Providers`
3. Повторно отправьте с параметрами:
   - `tfa_provider`
   - `tfa_trigger`
   - `code` (код верификации)

### 1.6. Пример получения токена

```javascript
// POST https://api.lzt.market/oauth/token
const response = await fetch('https://api.lzt.market/oauth/token', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    grant_type: 'authorization_code',
    client_id: 'YOUR_CLIENT_ID',
    client_secret: 'YOUR_CLIENT_SECRET',
    code: 'AUTHORIZATION_CODE',
    redirect_uri: 'YOUR_REDIRECT_URI'
  })
});

const data = await response.json();
// data.access_token - ваш токен доступа
```

---

## 2. Endpoints для Telegram аккаунтов

### 2.1. GET /telegram - Получение списка Telegram аккаунтов

**Endpoint:** `GET https://api.lzt.market/telegram`

**Описание:** Получает список Telegram аккаунтов с возможностью фильтрации

#### Параметры запроса (Query Parameters)

| Параметр | Тип | Описание |
|----------|-----|----------|
| `pmin` | integer | Минимальная цена (включительно) |
| `pmax` | integer | Максимальная цена (включительно) |
| `title` | string | Поисковый термин в заголовке аккаунта |
| `page` | integer | Номер страницы для пагинации |
| `scam` | boolean | Фильтр по наличию scam badge |
| `spam` | boolean | Фильтр по наличию spam ban |
| `password` | boolean | Фильтр по статусу облачного пароля |
| `premium` | boolean | Фильтр по статусу Premium подписки |
| `country[]` | array | Массив разрешенных стран |
| `not_country[]` | array | Массив исключаемых стран |
| `daybreak` | integer | Порог дней, когда аккаунт был offline |

#### Пример запроса

```bash
curl -X GET "https://api.lzt.market/telegram?pmin=100&pmax=500&premium=true&page=1" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

```javascript
// JavaScript пример
const params = new URLSearchParams({
  pmin: '100',
  pmax: '500',
  premium: 'true',
  'country[]': ['US', 'CA'],
  page: '1'
});

const response = await fetch(`https://api.lzt.market/telegram?${params}`, {
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN'
  }
});

const data = await response.json();
```

#### Формат ответа

```json
{
  "items": [
    {
      "item_id": 12345,
      "item_state": "active",
      "published_date": 1634567890,
      "title": "Premium Telegram Account +7900 | 2FA | Email",
      "description": "High quality account with email access",
      "price": 250,
      "login": "hidden_until_purchase",
      "view_count": 42,
      "information": "Additional account details",
      "item_origin": "brute",
      "update_stat_date": 1634567890,
      "refreshed_date": 1634567890
    }
  ],
  "totalItems": 150,
  "totalItemsPrice": 37500,
  "perPage": 20,
  "page": 1,
  "searchUrl": "/telegram?pmin=100&pmax=500&premium=true"
}
```

### 2.2. GET /telegram/params - Параметры поиска

**Endpoint:** `GET https://api.lzt.market/telegram/params`

**Описание:** Получает доступные параметры поиска для категории Telegram

#### Пример запроса

```bash
curl -X GET "https://api.lzt.market/telegram/params" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

#### Ответ

Возвращает список доступных параметров с их типами, допустимыми значениями и описаниями.

### 2.3. GET /:itemId - Детали конкретного аккаунта

**Endpoint:** `GET https://api.lzt.market/:itemId`

**Описание:** Получает подробную информацию о конкретном аккаунте

#### Пример запроса

```bash
curl -X GET "https://api.lzt.market/12345" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

```javascript
// JavaScript пример
const itemId = 12345;
const response = await fetch(`https://api.lzt.market/${itemId}`, {
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN'
  }
});

const accountData = await response.json();
```

---

## 3. Endpoints для покупки

### 3.1. POST /:itemId/fast-buy - Быстрая покупка

**Endpoint:** `POST https://api.lzt.market/:itemId/fast-buy`

**Описание:** Моментальная покупка аккаунта без предварительного резервирования

#### Обязательные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `price` | integer | **Обязательный**. Текущая цена аккаунта в валюте пользователя |

#### Опциональные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `buy_without_validation` | integer | Установите `1` для пропуска валидации (риск безопасности) |

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/12345/fast-buy" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "price": 250,
    "buy_without_validation": 0
  }'
```

```javascript
// JavaScript пример
const itemId = 12345;
const response = await fetch(`https://api.lzt.market/${itemId}/fast-buy`, {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    price: 250,
    buy_without_validation: 0
  })
});

const purchaseData = await response.json();
```

#### Формат ответа

```json
{
  "status": "ok",
  "item": {
    "item_id": 12345,
    "item_state": "sold",
    "price": 250,
    "title": "Premium Telegram Account",
    "login": "actual_login_here",
    "loginData": {
      "login": "actual_login_here",
      "password": "actual_password_here",
      "encoded_login": "base64_encoded_login",
      "encoded_password": "base64_encoded_password"
    }
  },
  "system_info": {
    "visitor_id": 999,
    "time": 1634567890
  }
}
```

### 3.2. POST /:itemId/reserve - Резервирование аккаунта (Шаг 1)

**Endpoint:** `POST https://api.lzt.market/:itemId/reserve`

**Описание:** Резервирует аккаунт на 5 минут (300 секунд) для проверки и подтверждения покупки

#### Обязательные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `price` | integer | **Обязательный**. Текущая цена аккаунта |

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/12345/reserve" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "price": 250
  }'
```

```javascript
// JavaScript пример - Полный процесс покупки с резервированием
async function purchaseWithReserve(itemId, price, accessToken) {
  // Шаг 1: Резервирование
  const reserveResponse = await fetch(`https://api.lzt.market/${itemId}/reserve`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ price })
  });

  const reserveData = await reserveResponse.json();
  console.log('Reserved until:', new Date(reserveData.reserve_end_date * 1000));

  // Шаг 2: Проверка аккаунта
  const checkResponse = await fetch(`https://api.lzt.market/${itemId}/check-account`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    }
  });

  const checkData = await checkResponse.json();

  if (checkData.status !== 'ok') {
    console.error('Account validation failed');
    return null;
  }

  // Шаг 3: Подтверждение покупки
  const confirmResponse = await fetch(`https://api.lzt.market/${itemId}/confirm-buy`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      buy_without_validation: 0
    })
  });

  const purchaseData = await confirmResponse.json();
  return purchaseData;
}

// Использование
const result = await purchaseWithReserve(12345, 250, 'YOUR_ACCESS_TOKEN');
```

#### Формат ответа

```json
{
  "status": "ok",
  "reserve_end_date": 1634568190,
  "item": {
    "item_id": 12345,
    "item_state": "reserved",
    "price": 250,
    "title": "Premium Telegram Account"
  },
  "system_info": {
    "visitor_id": 999,
    "time": 1634567890
  }
}
```

### 3.3. POST /:itemId/check-account - Проверка аккаунта (Шаг 2)

**Endpoint:** `POST https://api.lzt.market/:itemId/check-account`

**Описание:** Проверяет валидность зарезервированного аккаунта. Невалидные аккаунты автоматически снимают резервирование

#### Параметры

Параметры не требуются.

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/12345/check-account" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json"
```

#### Формат ответа

```json
{
  "status": "ok",
  "message": "Account is valid",
  "system_info": {
    "visitor_id": 999,
    "time": 1634567900
  }
}
```

### 3.4. POST /:itemId/confirm-buy - Подтверждение покупки (Шаг 3)

**Endpoint:** `POST https://api.lzt.market/:itemId/confirm-buy`

**Описание:** Завершает покупку зарезервированного аккаунта и получает полные данные для входа

#### Опциональные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `buy_without_validation` | integer | Опциональный флаг обхода проверки безопасности |

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/12345/confirm-buy" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "buy_without_validation": 0
  }'
```

#### Формат ответа

```json
{
  "status": "ok",
  "item": {
    "item_id": 12345,
    "item_state": "sold",
    "price": 250,
    "title": "Premium Telegram Account",
    "description": "High quality account",
    "loginData": {
      "login": "+79001234567",
      "password": "actual_password",
      "encoded_login": "Kzc5MDAxMjM0NTY3",
      "encoded_password": "YWN0dWFsX3Bhc3N3b3Jk",
      "previous_passwords": ["old_pass1", "old_pass2"]
    }
  },
  "system_info": {
    "visitor_id": 999,
    "time": 1634567910
  }
}
```

### 3.5. POST /:itemId/cancel-reserve - Отмена резервирования

**Endpoint:** `POST https://api.lzt.market/:itemId/cancel-reserve`

**Описание:** Отменяет резервирование аккаунта до истечения 5-минутного окна

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/12345/cancel-reserve" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json"
```

```javascript
// JavaScript пример
const response = await fetch(`https://api.lzt.market/${itemId}/cancel-reserve`, {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN',
    'Content-Type': 'application/json'
  }
});
```

---

## 4. Endpoints для работы с балансом

### 4.1. GET /me - Получение баланса и информации о пользователе

**Endpoint:** `GET https://api.lzt.market/me`

**Описание:** Возвращает информацию об аутентифицированном пользователе, включая баланс

#### Пример запроса

```bash
curl -X GET "https://api.lzt.market/me" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

```javascript
// JavaScript пример
const response = await fetch('https://api.lzt.market/me', {
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN'
  }
});

const userData = await response.json();
console.log('Balance:', userData.user.balance);
console.log('Hold:', userData.user.hold);
```

#### Формат ответа

```json
{
  "user": {
    "user_id": 12345,
    "balance": 5000,
    "hold": 250,
    "user_email": "user@example.com",
    "user_register_date": 1500000000,
    "user_unread_notification_count": 3
  },
  "isIsolatedMarket": false,
  "system_info": {
    "visitor_id": 999,
    "time": 1634567890
  }
}
```

**Поля ответа:**
- `balance` - Доступный баланс пользователя
- `hold` - Средства, находящиеся в холде (заморожены)
- `user_email` - Email пользователя
- `user_register_date` - Дата регистрации (Unix timestamp)
- `user_unread_notification_count` - Количество непрочитанных уведомлений

### 4.2. POST /balance/transfer - Перевод средств

**Endpoint:** `POST https://api.lzt.market/balance/transfer`

**Описание:** Переводит средства другому пользователю

#### Обязательные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `user_id` ИЛИ `username` | integer/string | Идентификатор получателя (ID или username) |
| `amount` | number | Сумма перевода |
| `currency` | string | Валюта: `cny`, `usd`, `rub`, `eur`, `uah`, `kzt`, `byn`, `gbp` |
| `secret_answer` | string | Секретный ответ для верификации аккаунта |

#### Опциональные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `comment` | string | Комментарий к переводу (максимум 255 символов) |
| `transfer_hold` | boolean | Флаг для установки холда |
| `hold_length_value` | integer | Длительность холда (используется с `hold_length_option`) |
| `hold_length_option` | string | Единица времени холда: `hour`, `day`, `week`, `month`, `year` |

#### Пример запроса

```bash
curl -X POST "https://api.lzt.market/balance/transfer" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 67890,
    "amount": 100,
    "currency": "usd",
    "secret_answer": "my_secret_answer",
    "comment": "Payment for services",
    "transfer_hold": true,
    "hold_length_value": 3,
    "hold_length_option": "day"
  }'
```

```javascript
// JavaScript пример
async function transferFunds(recipientId, amount, currency, secretAnswer, accessToken) {
  const response = await fetch('https://api.lzt.market/balance/transfer', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      user_id: recipientId,
      amount: amount,
      currency: currency,
      secret_answer: secretAnswer,
      comment: 'Payment for Telegram accounts',
      transfer_hold: false
    })
  });

  return await response.json();
}

// Использование
const result = await transferFunds(
  67890,
  100,
  'usd',
  'my_secret_answer',
  'YOUR_ACCESS_TOKEN'
);
```

#### Формат ответа

```json
{
  "status": "ok",
  "message": "Transfer completed successfully",
  "system_info": {
    "visitor_id": 999,
    "time": 1634567890
  }
}
```

### 4.3. GET /user/:userId/payments - История платежей

**Endpoint:** `GET https://api.lzt.market/user/:userId/payments`

**Описание:** Получает историю транзакций с возможностью фильтрации

#### Параметры запроса

| Параметр | Тип | Описание |
|----------|-----|----------|
| `type` | string | Тип операции для фильтрации |
| `pmin` | number | Минимальная сумма |
| `pmax` | number | Максимальная сумма |
| `page` | integer | Номер страницы |
| `operation_date_from` | timestamp | Дата начала периода |
| `operation_date_to` | timestamp | Дата окончания периода |
| `show_payment_stats` | boolean | Включить статистику платежей |

#### Пример запроса

```bash
curl -X GET "https://api.lzt.market/user/12345/payments?pmin=10&pmax=1000&page=1" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

```javascript
// JavaScript пример
const userId = 12345;
const params = new URLSearchParams({
  pmin: '10',
  pmax: '1000',
  page: '1',
  show_payment_stats: 'true'
});

const response = await fetch(
  `https://api.lzt.market/user/${userId}/payments?${params}`,
  {
    headers: {
      'Authorization': 'Bearer YOUR_ACCESS_TOKEN'
    }
  }
);

const paymentsData = await response.json();
```

### 4.4. Поддерживаемые валюты

| Код | Валюта |
|-----|--------|
| `cny` | Китайский юань (Chinese Yuan) |
| `usd` | Доллар США (US Dollar) |
| `rub` | Российский рубль (Russian Ruble) |
| `eur` | Евро (Euro) |
| `uah` | Украинская гривна (Ukrainian Hryvnia) |
| `kzt` | Казахстанский тенге (Kazakhstani Tenge) |
| `byn` | Белорусский рубль (Belarusian Ruble) |
| `gbp` | Британский фунт (British Pound) |

### 4.5. Автоматическое пополнение баланса

**Статус:** Информация об автоматическом пополнении баланса не задокументирована в официальной документации API.

Для пополнения баланса необходимо использовать веб-интерфейс LZT Market или обратиться в службу поддержки.

---

## 5. Webhooks и уведомления

**Статус:** ❌ **НЕ ПОДДЕРЖИВАЕТСЯ**

К сожалению, официальная документация LZT Market API **не содержит информации** о:
- Webhook endpoints
- Callback механизмах
- Real-time уведомлениях
- Event subscriptions
- Push notifications для покупок или изменений баланса

### Альтернативные решения для отслеживания событий:

#### 1. Polling (Опрос)

```javascript
// Проверка новых покупок каждые 30 секунд
async function pollForNewOrders(userId, accessToken) {
  let lastCheckTime = Date.now() / 1000;

  setInterval(async () => {
    const response = await fetch(
      `https://api.lzt.market/user/${userId}/orders`,
      {
        headers: { 'Authorization': `Bearer ${accessToken}` }
      }
    );

    const data = await response.json();

    // Фильтруем заказы новее последней проверки
    const newOrders = data.items.filter(
      item => item.published_date > lastCheckTime
    );

    if (newOrders.length > 0) {
      console.log('New orders:', newOrders);
      // Обработка новых заказов
    }

    lastCheckTime = Date.now() / 1000;
  }, 30000); // 30 секунд (с учетом rate limits)
}
```

#### 2. Проверка баланса

```javascript
// Мониторинг изменений баланса
let previousBalance = null;

async function monitorBalance(accessToken) {
  setInterval(async () => {
    const response = await fetch('https://api.lzt.market/me', {
      headers: { 'Authorization': `Bearer ${accessToken}` }
    });

    const data = await response.json();
    const currentBalance = data.user.balance;

    if (previousBalance !== null && currentBalance !== previousBalance) {
      const change = currentBalance - previousBalance;
      console.log(`Balance changed: ${change > 0 ? '+' : ''}${change}`);
      // Trigger notification
    }

    previousBalance = currentBalance;
  }, 60000); // 1 минута
}
```

---

## 6. Rate Limits и ограничения

### 6.1. Лимиты запросов

| Тип запросов | Лимит | Задержка между запросами | HTTP код ошибки |
|--------------|-------|--------------------------|-----------------|
| **Стандартные запросы** | 20 запросов/минуту | 3 секунды | 429 |
| **Поисковые запросы** | 10 запросов/минуту | 6 секунд | 429 |

### 6.2. Обработка Rate Limit ошибок

```javascript
async function apiRequestWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);

    if (response.status === 429) {
      // Rate limit exceeded
      const retryAfter = response.headers.get('Retry-After') || 60;
      console.log(`Rate limit exceeded. Retrying after ${retryAfter} seconds...`);

      await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
      continue;
    }

    return response;
  }

  throw new Error('Max retries exceeded');
}

// Использование
const response = await apiRequestWithRetry(
  'https://api.lzt.market/telegram',
  {
    headers: { 'Authorization': 'Bearer YOUR_ACCESS_TOKEN' }
  }
);
```

### 6.3. Рекомендации по соблюдению лимитов

1. **Используйте задержки между запросами:**

```javascript
function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

// Для стандартных запросов
await delay(3000); // 3 секунды

// Для поисковых запросов
await delay(6000); // 6 секунд
```

2. **Кэшируйте результаты:**

```javascript
const cache = new Map();
const CACHE_TTL = 60000; // 1 минута

async function cachedRequest(url, options) {
  const cacheKey = url;
  const cached = cache.get(cacheKey);

  if (cached && Date.now() - cached.timestamp < CACHE_TTL) {
    return cached.data;
  }

  const response = await fetch(url, options);
  const data = await response.json();

  cache.set(cacheKey, {
    data: data,
    timestamp: Date.now()
  });

  return data;
}
```

3. **Используйте очередь запросов:**

```javascript
class RequestQueue {
  constructor(delayMs) {
    this.queue = [];
    this.delayMs = delayMs;
    this.processing = false;
  }

  async add(requestFn) {
    return new Promise((resolve, reject) => {
      this.queue.push({ requestFn, resolve, reject });
      this.process();
    });
  }

  async process() {
    if (this.processing || this.queue.length === 0) return;

    this.processing = true;
    const { requestFn, resolve, reject } = this.queue.shift();

    try {
      const result = await requestFn();
      resolve(result);
    } catch (error) {
      reject(error);
    }

    await delay(this.delayMs);
    this.processing = false;
    this.process();
  }
}

// Использование
const standardQueue = new RequestQueue(3000); // 3 секунды
const searchQueue = new RequestQueue(6000); // 6 секунд

const result = await standardQueue.add(() =>
  fetch('https://api.lzt.market/me', {
    headers: { 'Authorization': 'Bearer YOUR_ACCESS_TOKEN' }
  }).then(r => r.json())
);
```

---

## 7. Примеры запросов и ответов

### 7.1. Полный пример: Поиск и покупка Telegram аккаунта

```javascript
class LZTMarketClient {
  constructor(accessToken) {
    this.baseUrl = 'https://api.lzt.market';
    this.accessToken = accessToken;
    this.requestQueue = new RequestQueue(3000);
  }

  async request(endpoint, options = {}) {
    const url = `${this.baseUrl}${endpoint}`;
    const headers = {
      'Authorization': `Bearer ${this.accessToken}`,
      'Content-Type': 'application/json',
      ...options.headers
    };

    return this.requestQueue.add(async () => {
      const response = await fetch(url, { ...options, headers });

      if (!response.ok) {
        throw new Error(`API Error: ${response.status} ${response.statusText}`);
      }

      return response.json();
    });
  }

  // Поиск Telegram аккаунтов
  async searchTelegramAccounts(filters = {}) {
    const params = new URLSearchParams(filters);
    return this.request(`/telegram?${params}`);
  }

  // Получение информации о пользователе
  async getMe() {
    return this.request('/me');
  }

  // Быстрая покупка
  async fastBuy(itemId, price) {
    return this.request(`/${itemId}/fast-buy`, {
      method: 'POST',
      body: JSON.stringify({ price })
    });
  }

  // Покупка с резервированием
  async purchaseWithReservation(itemId, price) {
    // Шаг 1: Резервирование
    const reservation = await this.request(`/${itemId}/reserve`, {
      method: 'POST',
      body: JSON.stringify({ price })
    });

    console.log('Reserved until:', new Date(reservation.reserve_end_date * 1000));

    // Шаг 2: Проверка
    const validation = await this.request(`/${itemId}/check-account`, {
      method: 'POST'
    });

    if (validation.status !== 'ok') {
      throw new Error('Account validation failed');
    }

    // Шаг 3: Подтверждение
    const purchase = await this.request(`/${itemId}/confirm-buy`, {
      method: 'POST',
      body: JSON.stringify({ buy_without_validation: 0 })
    });

    return purchase;
  }

  // Перевод средств
  async transferFunds(recipientId, amount, currency, secretAnswer, comment = '') {
    return this.request('/balance/transfer', {
      method: 'POST',
      body: JSON.stringify({
        user_id: recipientId,
        amount,
        currency,
        secret_answer: secretAnswer,
        comment
      })
    });
  }

  // Получение истории платежей
  async getPaymentHistory(userId, filters = {}) {
    const params = new URLSearchParams(filters);
    return this.request(`/user/${userId}/payments?${params}`);
  }
}

// Использование
const client = new LZTMarketClient('YOUR_ACCESS_TOKEN');

// 1. Проверка баланса
const userData = await client.getMe();
console.log('Current balance:', userData.user.balance);

// 2. Поиск Premium Telegram аккаунтов
const searchResults = await client.searchTelegramAccounts({
  pmin: 100,
  pmax: 500,
  premium: true,
  'country[]': 'US'
});

console.log(`Found ${searchResults.totalItems} accounts`);

// 3. Покупка первого найденного аккаунта
if (searchResults.items.length > 0) {
  const firstAccount = searchResults.items[0];

  try {
    const purchase = await client.purchaseWithReservation(
      firstAccount.item_id,
      firstAccount.price
    );

    console.log('Purchase successful!');
    console.log('Login:', purchase.item.loginData.login);
    console.log('Password:', purchase.item.loginData.password);
  } catch (error) {
    console.error('Purchase failed:', error);
  }
}
```

### 7.2. Пример: Мониторинг новых Telegram аккаунтов

```javascript
class TelegramAccountMonitor {
  constructor(client, filters) {
    this.client = client;
    this.filters = filters;
    this.lastCheckTime = Date.now() / 1000;
    this.checkInterval = 30000; // 30 секунд
  }

  async start(onNewAccounts) {
    setInterval(async () => {
      try {
        const results = await this.client.searchTelegramAccounts(this.filters);

        // Фильтруем новые аккаунты
        const newAccounts = results.items.filter(
          item => item.published_date > this.lastCheckTime
        );

        if (newAccounts.length > 0) {
          console.log(`Found ${newAccounts.length} new accounts`);
          onNewAccounts(newAccounts);
        }

        this.lastCheckTime = Date.now() / 1000;
      } catch (error) {
        console.error('Monitor error:', error);
      }
    }, this.checkInterval);
  }
}

// Использование
const monitor = new TelegramAccountMonitor(client, {
  pmin: 100,
  pmax: 300,
  premium: true
});

monitor.start(async (newAccounts) => {
  console.log('New accounts detected:', newAccounts);

  // Автоматическая покупка первого подходящего аккаунта
  const account = newAccounts[0];

  try {
    const purchase = await client.fastBuy(account.item_id, account.price);
    console.log('Auto-purchased:', purchase);
  } catch (error) {
    console.error('Auto-purchase failed:', error);
  }
});
```

### 7.3. Пример: Обработка ошибок

```javascript
class LZTMarketError extends Error {
  constructor(status, message, response) {
    super(message);
    this.status = status;
    this.response = response;
  }
}

async function safeApiRequest(url, options) {
  try {
    const response = await fetch(url, options);
    const data = await response.json();

    if (!response.ok) {
      switch (response.status) {
        case 400:
          throw new LZTMarketError(400, 'Bad Request: Invalid parameters', data);
        case 401:
          throw new LZTMarketError(401, 'Unauthorized: Invalid or expired token', data);
        case 403:
          throw new LZTMarketError(403, 'Forbidden: Insufficient permissions', data);
        case 404:
          throw new LZTMarketError(404, 'Not Found: Item does not exist', data);
        case 429:
          throw new LZTMarketError(429, 'Rate Limit Exceeded', data);
        case 500:
          throw new LZTMarketError(500, 'Internal Server Error', data);
        default:
          throw new LZTMarketError(response.status, 'Unknown Error', data);
      }
    }

    return data;
  } catch (error) {
    if (error instanceof LZTMarketError) {
      console.error(`LZT Market API Error [${error.status}]: ${error.message}`);
      console.error('Response:', error.response);

      // Специальная обработка rate limit
      if (error.status === 429) {
        console.log('Waiting 60 seconds before retry...');
        await delay(60000);
        return safeApiRequest(url, options);
      }
    }

    throw error;
  }
}
```

### 7.4. Пример: TypeScript интеграция

```typescript
interface LZTMarketConfig {
  accessToken: string;
  baseUrl?: string;
}

interface TelegramSearchFilters {
  pmin?: number;
  pmax?: number;
  title?: string;
  page?: number;
  scam?: boolean;
  spam?: boolean;
  password?: boolean;
  premium?: boolean;
  country?: string[];
  not_country?: string[];
  daybreak?: number;
}

interface AccountItem {
  item_id: number;
  item_state: string;
  published_date: number;
  title: string;
  description: string;
  price: number;
  login?: string;
  view_count: number;
  information: string;
  item_origin: string;
  update_stat_date: number;
  refreshed_date: number;
}

interface SearchResponse {
  items: AccountItem[];
  totalItems: number;
  totalItemsPrice: number;
  perPage: number;
  page: number;
  searchUrl: string;
}

interface UserData {
  user: {
    user_id: number;
    balance: number;
    hold: number;
    user_email: string;
    user_register_date: number;
    user_unread_notification_count: number;
  };
  isIsolatedMarket: boolean;
  system_info: {
    visitor_id: number;
    time: number;
  };
}

interface PurchaseResponse {
  status: string;
  item: AccountItem & {
    loginData: {
      login: string;
      password: string;
      encoded_login: string;
      encoded_password: string;
      previous_passwords?: string[];
    };
  };
  system_info: {
    visitor_id: number;
    time: number;
  };
}

class LZTMarketAPI {
  private baseUrl: string;
  private accessToken: string;

  constructor(config: LZTMarketConfig) {
    this.baseUrl = config.baseUrl || 'https://api.lzt.market';
    this.accessToken = config.accessToken;
  }

  private async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const url = `${this.baseUrl}${endpoint}`;
    const headers = {
      'Authorization': `Bearer ${this.accessToken}`,
      'Content-Type': 'application/json',
      ...options.headers
    };

    const response = await fetch(url, { ...options, headers });

    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }

    return response.json();
  }

  async getMe(): Promise<UserData> {
    return this.request<UserData>('/me');
  }

  async searchTelegram(filters: TelegramSearchFilters): Promise<SearchResponse> {
    const params = new URLSearchParams(
      Object.entries(filters).map(([k, v]) => [k, String(v)])
    );
    return this.request<SearchResponse>(`/telegram?${params}`);
  }

  async fastBuy(itemId: number, price: number): Promise<PurchaseResponse> {
    return this.request<PurchaseResponse>(`/${itemId}/fast-buy`, {
      method: 'POST',
      body: JSON.stringify({ price })
    });
  }
}

// Использование
const api = new LZTMarketAPI({
  accessToken: 'YOUR_ACCESS_TOKEN'
});

const userData = await api.getMe();
console.log('Balance:', userData.user.balance);

const accounts = await api.searchTelegram({
  pmin: 100,
  pmax: 500,
  premium: true
});

console.log(`Found ${accounts.totalItems} accounts`);
```

---

## 8. Дополнительные Endpoints

### 8.1. GET / - Последние аккаунты

```bash
curl -X GET "https://api.lzt.market/" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.2. GET /user/:userId/items - Аккаунты пользователя

```bash
curl -X GET "https://api.lzt.market/user/12345/items" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.3. GET /user/:userId/orders - Купленные аккаунты

```bash
curl -X GET "https://api.lzt.market/user/12345/orders" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.4. GET /fave - Избранные аккаунты

```bash
curl -X GET "https://api.lzt.market/fave" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.5. GET /viewed - Просмотренные аккаунты

```bash
curl -X GET "https://api.lzt.market/viewed" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.6. POST /:itemId/star - Добавить в избранное

```bash
curl -X POST "https://api.lzt.market/12345/star" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 8.7. DELETE /:itemId/star - Удалить из избранного

```bash
curl -X DELETE "https://api.lzt.market/12345/star" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

---

## 9. Категории аккаунтов

Доступные категории на LZT Market (используйте как `categoryName` в `/:categoryName`):

- `steam` - Steam аккаунты
- `vk` - ВКонтакте
- `origin` - Origin (EA)
- `warface` - Warface
- `uplay` - Ubisoft Connect
- `fortnite` - Fortnite
- `instagram` - Instagram
- `battlenet` - Battle.net
- `epicgames` - Epic Games
- `valorant` - Valorant
- `world-of-tanks` - World of Tanks
- `genshin-impact` - Genshin Impact
- `tarkov` - Escape from Tarkov
- `tiktok` - TikTok
- `discord` - Discord
- `telegram` - **Telegram**
- `youtube` - YouTube
- `spotify` - Spotify

---

## 10. Best Practices

### 10.1. Безопасность

1. **Никогда не храните токен в коде**
```javascript
// ❌ Плохо
const token = 'your_token_here';

// ✅ Хорошо
const token = process.env.LZT_MARKET_TOKEN;
```

2. **Используйте HTTPS**
```javascript
const baseUrl = 'https://api.lzt.market'; // Всегда HTTPS
```

3. **Проверяйте валидацию аккаунтов**
```javascript
// Используйте reserve -> check -> confirm вместо fast-buy
// для критически важных покупок
```

### 10.2. Производительность

1. **Кэшируйте статические данные**
```javascript
// Кэшируйте параметры категорий
const params = await cachedRequest('/telegram/params');
```

2. **Используйте пагинацию**
```javascript
// Не загружайте все сразу
const page1 = await client.searchTelegram({ page: 1 });
const page2 = await client.searchTelegram({ page: 2 });
```

3. **Batch операции**
```javascript
// Группируйте запросы с задержками
const accounts = [id1, id2, id3];
for (const id of accounts) {
  await getAccountDetails(id);
  await delay(3000);
}
```

### 10.3. Обработка ошибок

```javascript
try {
  const purchase = await client.fastBuy(itemId, price);
} catch (error) {
  if (error.status === 404) {
    console.log('Account already sold');
  } else if (error.status === 402) {
    console.log('Insufficient balance');
  } else {
    console.error('Unknown error:', error);
  }
}
```

---

## 11. Заключение

### Ключевые моменты:

✅ **Поддерживается:**
- OAuth 2.0 аутентификация
- Поиск и фильтрация Telegram аккаунтов
- Быстрая покупка и покупка с резервированием
- Управление балансом и переводы
- 8 валют для операций
- История платежей

❌ **Не поддерживается:**
- Webhooks для уведомлений
- Автоматическое пополнение через API
- Real-time события

⚠️ **Важные ограничения:**
- Rate limit: 20 запросов/минуту (стандартные)
- Rate limit: 10 запросов/минуту (поиск)
- Резервирование: 5 минут (300 секунд)
- Токен действителен: 180 дней

### Рекомендуемый workflow для покупки:

1. `GET /me` - Проверить баланс
2. `GET /telegram` - Найти подходящий аккаунт
3. `POST /:itemId/reserve` - Зарезервировать (5 минут)
4. `POST /:itemId/check-account` - Проверить валидность
5. `POST /:itemId/confirm-buy` - Подтвердить покупку
6. `GET /user/:userId/orders` - Проверить в списке купленных

---

## 12. Полезные ссылки

- **GitHub Repository**: https://github.com/NztForum/Lolzteam-Public-API
- **Market API Docs**: https://github.com/NztForum/Lolzteam-Public-API/blob/master/docs/market_api.markdown
- **Forum API Docs**: https://github.com/NztForum/Lolzteam-Public-API/blob/master/docs/api.markdown
- **LZT Market**: https://lzt.market
- **LZT Forum**: https://lolz.live

---

**Документация подготовлена:** 2025-11-12
**Версия:** 1.0
**Источник:** LZT Market Public API Documentation
