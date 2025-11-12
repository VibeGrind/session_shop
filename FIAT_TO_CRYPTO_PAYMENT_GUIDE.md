# Прием платежей с карт (фиат) → получение криптовалюты

## 📋 Оглавление

1. [Главная проблема](#главная-проблема)
2. [Вариант 1: Telegram Payment Providers (YooKassa, Stripe)](#вариант-1-telegram-payment-providers)
3. [Вариант 2: Фиат-крипто шлюзы (Alchemy Pay, MoonPay)](#вариант-2-фиат-крипто-шлюзы)
4. [Вариант 3: P2P платформы (Binance P2P API)](#вариант-3-p2p-платформы)
5. [Вариант 4: Гибридный подход (РЕКОМЕНДУЕТСЯ)](#вариант-4-гибридный-подход-рекомендуется)
6. [Сравнительная таблица](#сравнительная-таблица)
7. [Примеры кода](#примеры-кода)

---

## 🚨 Главная проблема

### ❌ **Почти ВСЕ** фиат→крипто решения требуют KYC/документы

**Причина:** Финансовое регулирование. Когда вы принимаете платежи с банковских карт (фиат), вы попадаете под:
- Anti-Money Laundering (AML) законы
- Know Your Customer (KYC) требования
- Лицензионные требования платежных систем

### ⚠️ Реальность 2025 года:

```
Карты (фиат) → Крипта = ПОЧТИ ВСЕГДА требует KYC
```

**Исключения:**
1. P2P платформы с ручным управлением
2. Прием фиата → вручную конвертация в крипту
3. Использование посредников (рискованно)

---

## Вариант 1: Telegram Payment Providers

### Описание
Официальные платежные провайдеры Telegram для приема платежей с карт через ботов и Mini Apps.

### Доступные провайдеры

#### 🇷🇺 Для России: **YooKassa** (ЮKassa)

**Что это:**
- Платежная система Сбербанка
- Прием карт МИР, Visa, Mastercard
- СБП (Система Быстрых Платежей)
- Рубли (RUB)

**Особенности:**
- ✅ Работает с рублями
- ✅ Официальная интеграция с Telegram
- ✅ Комиссия от 2.8% за транзакцию
- ❌ **Выплаты только в рублях на банковский счет**
- ❌ Требуется ИП или ООО (самозанятый не подходит)
- ❌ Нет прямого вывода в крипту

**Как это работает:**
```
Клиент → карта (RUB) → YooKassa → ваш банк (RUB)
```

Затем вы **вручную** конвертируете рубли в крипту через:
- Binance P2P
- Bybit P2P
- EXMO
- Garantex

#### 🌍 Международный: **Stripe**

**Что это:**
- Крупнейший платежный процессор
- Работает по всему миру
- Поддержка USD, EUR, GBP и др.

**Особенности:**
- ✅ Комиссия 2.9% + $0.30
- ✅ Простая интеграция
- ❌ **Выплаты только в фиат на банковский счет**
- ❌ Требуется компания/ИП
- ❌ НЕ работает с резидентами РФ (санкции)
- ❌ Нет прямого вывода в крипту

#### 🌍 Другие российские провайдеры

**CloudPayments**
- Комиссия от 2.8%
- Рубли, карты
- Требуется ИП/ООО
- Выплаты в фиат

**Робокасса**
- Комиссия от 3.9%
- Рубли, карты, электронные кошельки
- Требуется ИП/ООО
- Выплаты в фиат

### Код интеграции YooKassa

```javascript
// 1. Создание платежа через Telegram Bot API
const invoice = await bot.api.createInvoiceLink({
  title: 'Пополнение баланса',
  description: 'Пополнение на 1000 рублей',
  payload: JSON.stringify({ userId: '123', amount: 1000 }),
  provider_token: 'YOOKASSA_PROVIDER_TOKEN', // Получить в @BotFather
  currency: 'RUB',
  prices: [{ label: 'Пополнение', amount: 100000 }] // В копейках (1000 руб = 100000)
});

// 2. В Mini App открываем инвойс
window.Telegram.WebApp.openInvoice(invoice, (status) => {
  if (status === 'paid') {
    // Платеж успешен, начисляем баланс
  }
});

// 3. Обработка webhook от Telegram
app.post('/webhook/telegram', async (req, res) => {
  const update = req.body;

  if (update.pre_checkout_query) {
    // Подтверждаем платеж
    await bot.api.answerPreCheckoutQuery(
      update.pre_checkout_query.id,
      true
    );
  }

  if (update.message?.successful_payment) {
    const payment = update.message.successful_payment;
    const { userId, amount } = JSON.parse(payment.invoice_payload);

    // Начисляем баланс пользователю
    await creditUserBalance(userId, amount);

    // Деньги придут на ваш банковский счет YooKassa
    // Далее вручную конвертируете в крипту
  }

  res.sendStatus(200);
});
```

### Документация
- YooKassa: https://yookassa.ru/telegram/
- Telegram Payments API: https://core.telegram.org/bots/payments
- Stripe: https://stripe.com/docs

---

## Вариант 2: Фиат-крипто шлюзы

### Описание
Специализированные сервисы, которые принимают карты и **автоматически** конвертируют в крипту.

### ⚠️ ВАЖНО: Все требуют KYC для мерчантов

### Сравнение провайдеров

| Провайдер | KYC | Комиссия | Криптовалюты | Для мерчантов | API |
|-----------|-----|----------|-------------|---------------|-----|
| **Alchemy Pay** | ✅ Да | 3-5% | 50+ | ✅ Да | ✅ Да |
| **MoonPay** | ✅ Да | 4.5% | 90+ | ✅ Да | ✅ Да |
| **Transak** | ✅ Да | 3-5% | 100+ | ✅ Да | ✅ Да |
| **Simplex** | ✅ Да | 3.5-5% | 90+ | ✅ Да | ✅ Да |
| **Mercuryo** | ✅ Да | 3.95% | 30+ | ✅ Да | ✅ Да |
| **Banxa** | ✅ Да | 3-5% | 60+ | ✅ Да | ✅ Да |

### Требования для мерчантов:

Для всех этих сервисов вам нужно:
1. ✅ Зарегистрировать компанию (ИП/ООО/LLC)
2. ✅ Пройти KYC (паспорт, документы компании)
3. ✅ Подтвердить бизнес-модель
4. ✅ Получить одобрение (1-2 недели)
5. ⚠️ Возможны требования к лицензиям

### Как это работает:

```
Клиент → карта (USD/EUR/RUB)
       ↓
[Alchemy Pay / MoonPay / Transak]
       ↓
Проверка KYC клиента (автоматически)
       ↓
Конвертация фиат → крипта
       ↓
Ваш криптокошелек (USDT/BTC/ETH)
```

### Пример: Alchemy Pay API

```javascript
// 1. Регистрация на https://dashboard.alchemypay.org
// 2. Получение API ключа после прохождения KYC

const ALCHEMY_API_KEY = 'your_api_key';
const ALCHEMY_APP_ID = 'your_app_id';

// Создание платежа
async function createFiatToCryptoPayment(amount, currency, cryptoCurrency) {
  const response = await fetch('https://api.alchemypay.org/open/api/v1/order/create', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Api-Key': ALCHEMY_API_KEY
    },
    body: JSON.stringify({
      appId: ALCHEMY_APP_ID,
      merchantOrderNo: `order_${Date.now()}`,
      fiatCurrency: currency, // USD, EUR, RUB
      cryptoCurrency: cryptoCurrency, // USDT, BTC, ETH
      fiatAmount: amount,
      address: 'YOUR_CRYPTO_WALLET_ADDRESS',
      network: 'TRC20', // или ERC20, BEP20
      callbackUrl: 'https://yourdomain.com/webhook/alchemy'
    })
  });

  const data = await response.json();
  return data.paymentUrl; // URL для оплаты картой
}

// Использование
const paymentUrl = await createFiatToCryptoPayment(
  100, // $100
  'USD',
  'USDT'
);

// Открываем в Telegram WebApp
window.Telegram.WebApp.openLink(paymentUrl);
```

### Пример: Transak Widget

```html
<!-- Простая интеграция через виджет -->
<script src="https://global.transak.com/sdk/v1.2/transak.js"></script>

<script>
  const transak = new window.TransakSDK({
    apiKey: 'YOUR_API_KEY',
    environment: 'PRODUCTION',
    cryptoCurrencyList: 'USDT,BTC,ETH',
    fiatCurrency: 'USD',
    defaultCryptoAmount: 100,
    walletAddress: 'YOUR_WALLET_ADDRESS',
    hostURL: window.location.origin,
    widgetHeight: '600px',
    widgetWidth: '400px'
  });

  transak.init();

  // События
  transak.on(transak.EVENTS.TRANSAK_ORDER_SUCCESSFUL, (orderData) => {
    console.log('Payment successful:', orderData);
    // Начислить баланс пользователю
  });
</script>
```

### Документация
- Alchemy Pay: https://docs.alchemypay.org/
- MoonPay: https://www.moonpay.com/developers
- Transak: https://docs.transak.com/
- Simplex: https://www.simplex.com/developers

---

## Вариант 3: P2P платформы

### Описание
Использование P2P бирж (Binance P2P, Bybit P2P) с API для автоматизации.

### Как это работает:

```
1. Клиент переводит рубли на ваш банковский счет (Сбербанк, Тинькофф)
2. Вы получаете уведомление
3. Автоматически покупаете USDT через Binance P2P API
4. Переводите USDT клиенту (или на внутренний баланс)
```

### ✅ Преимущества
- Без KYC для мерчанта (если используете свой личный аккаунт)
- Низкие комиссии (0-0.1%)
- Поддержка рублей
- Полная автоматизация возможна

### ❌ Недостатки
- Сложная техническая реализация
- Риски блокировки банковского счета (частые переводы)
- Нужно следить за ликвидностью на P2P
- Ручное управление ордерами

### Архитектура

```
┌─────────────────────┐
│  Telegram Mini App  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Backend Server     │
│                     │
│  1. Генерирует      │
│     реквизиты для   │
│     перевода        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Клиент переводит   │
│  рубли на ваш счет  │
│  (Сбербанк/Тинькофф)│
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Банк API /         │
│  Webhook уведомляет │
│  о поступлении      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Backend:           │
│  1. Проверяет сумму │
│  2. Покупает USDT   │
│     через Binance   │
│     P2P API         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Начисление баланса │
│  клиенту в USDT     │
└─────────────────────┘
```

### Код: Binance P2P API (неофициальный)

```typescript
// ВНИМАНИЕ: Неофициальный API, может измениться

class BinanceP2PService {
  private apiUrl = 'https://p2p.binance.com/bapi/c2c/v2/friendly/c2c';

  // Поиск объявлений на покупку USDT за рубли
  async findUSDTOffers(amount: number, paymentMethod: string = 'TinkoffNew') {
    const response = await fetch(`${this.apiUrl}/adv/search`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        asset: 'USDT',
        fiat: 'RUB',
        merchantCheck: true,
        page: 1,
        payTypes: [paymentMethod], // TinkoffNew, RosBankNew, RaiffeisenBank
        publisherType: null,
        rows: 10,
        tradeType: 'BUY'
      })
    });

    const data = await response.json();
    return data.data; // Массив объявлений
  }

  // Покупка USDT (требует авторизации через Binance аккаунт)
  async buyUSDT(advNo: string, amount: number) {
    // Для этого нужно использовать официальный Binance API
    // с вашим API ключом после прохождения KYC на Binance

    // Псевдокод:
    const binance = new BinanceAPI(API_KEY, API_SECRET);
    const order = await binance.createP2POrder({
      advNo: advNo,
      tradeType: 'BUY',
      asset: 'USDT',
      fiatUnit: 'RUB',
      totalPrice: amount
    });

    return order;
  }
}

// Использование
const p2p = new BinanceP2PService();

// 1. Получили перевод от клиента на 10000 рублей
const amount = 10000;

// 2. Ищем лучшее предложение на Binance P2P
const offers = await p2p.findUSDTOffers(amount);
const bestOffer = offers[0]; // Сортировать по цене

// 3. Покупаем USDT
const order = await p2p.buyUSDT(bestOffer.adv.advNo, amount);

// 4. После подтверждения сделки - начисляем USDT клиенту
```

### Альтернативы Binance P2P:

1. **Bybit P2P** - https://www.bybit.com/p2p/
   - API: https://bybit-exchange.github.io/docs/v5/otc
   - Комиссия: 0%

2. **EXMO** (Россия) - https://exmo.com/
   - API: https://documenter.getpostman.com/view/10287440/SzYXWKPi
   - Работает с рублями

3. **Garantex** (Россия) - https://garantex.org/
   - API: https://garantex.org/api/v2/doc
   - Специализация на RUB

### Документация
- Binance P2P (неофициальный): https://github.com/binance-converter/binance-p2p-api
- Bybit OTC: https://bybit-exchange.github.io/docs/v5/otc
- EXMO: https://documenter.getpostman.com/view/10287440/SzYXWKPi

---

## Вариант 4: Гибридный подход (РЕКОМЕНДУЕТСЯ) ⭐

### Концепция

Предложите пользователям **несколько способов оплаты** с разными условиями:

```
┌─────────────────────────────────────────┐
│      СПОСОБЫ ПОПОЛНЕНИЯ БАЛАНСА         │
├─────────────────────────────────────────┤
│                                         │
│  1. 💳 Карта (RUB) → YooKassa           │
│     Комиссия: 2.8% + время обработки   │
│     Курс: рыночный + 5% (ваша наценка) │
│                                         │
│  2. 🪙 Криптовалюта (TON/USDT)          │
│     Комиссия: ~$0.01                    │
│     Курс: рыночный                      │
│     Бонус: +3% к балансу                │
│                                         │
│  3. 🔄 P2P перевод (ручной)             │
│     Комиссия: 0%                        │
│     Курс: рыночный + 3%                 │
│     Время: до 30 минут                  │
│                                         │
└─────────────────────────────────────────┘
```

### Преимущества:

1. **Для пользователей:**
   - Удобство (карты)
   - Экономия (крипта с бонусом)
   - Выбор

2. **Для вас:**
   - Охват аудитории (все могут оплатить)
   - Минимизация комиссий (стимул к крипте)
   - Легальность (официальные методы)

### Архитектура

```
┌──────────────────────────────────────┐
│      Telegram Mini App (Svelte 5)    │
│                                      │
│  ┌────────────┐ ┌────────────┐     │
│  │  Карта RUB │ │ TON/USDT   │     │
│  │  (YooKassa)│ │ (TON Conn) │     │
│  └─────┬──────┘ └─────┬──────┘     │
└────────┼──────────────┼─────────────┘
         │              │
         ▼              ▼
┌────────────────┐ ┌────────────┐
│   YooKassa     │ │ TON Wallet │
│   (рубли)      │ │ (USDT)     │
└────────┬───────┘ └─────┬──────┘
         │               │
         ▼               │
┌────────────────┐       │
│ Ваш банк (RUB) │       │
└────────┬───────┘       │
         │               │
         ▼               │
┌────────────────┐       │
│ Binance P2P    │       │
│ (RUB → USDT)   │       │
└────────┬───────┘       │
         │               │
         └───────┬───────┘
                 ▼
        ┌────────────────┐
        │ Ваш кошелек    │
        │ (USDT)         │
        └────────────────┘
```

### Код: Универсальный компонент оплаты

```typescript
// src/routes/deposit/+page.svelte
<script lang="ts">
  import { tonWalletStore } from '$lib/stores/ton-wallet.svelte';
  import { paymentStore } from '$lib/stores/payment.svelte';

  let amount = $state(100);
  let paymentMethod = $state<'card' | 'crypto' | 'p2p'>('crypto');

  // Расчет итоговой суммы с учетом комиссий
  const finalAmount = $derived(() => {
    switch (paymentMethod) {
      case 'card':
        // YooKassa 2.8% + ваша наценка 5% за конвертацию
        return amount * 1.078;
      case 'crypto':
        // TON/USDT - без комиссии, + бонус 3%
        return amount * 0.97; // Платит меньше, получает 100
      case 'p2p':
        // P2P - наценка 3%
        return amount * 1.03;
      default:
        return amount;
    }
  });

  async function handleDeposit() {
    if (paymentMethod === 'card') {
      // YooKassa через Telegram Payments
      await paymentStore.createCardPayment(amount);
    } else if (paymentMethod === 'crypto') {
      // TON Connect
      if (!tonWalletStore.isConnected) {
        await tonWalletStore.connect();
      }
      await tonWalletStore.sendUSDTPayment(finalAmount(), 'user_123');
    } else if (paymentMethod === 'p2p') {
      // Показываем реквизиты для перевода
      await paymentStore.showP2PInstructions(amount);
    }
  }
</script>

<div class="deposit-page">
  <h1>Пополнение баланса</h1>

  <!-- Выбор суммы -->
  <div class="amount-selector">
    <input type="number" bind:value={amount} min="100" step="100" />
    <span>₽</span>
  </div>

  <!-- Выбор способа оплаты -->
  <div class="payment-methods">
    <!-- Карта -->
    <button
      class:active={paymentMethod === 'card'}
      onclick={() => paymentMethod = 'card'}
    >
      <div class="icon">💳</div>
      <div class="title">Банковская карта</div>
      <div class="details">
        Комиссия 7.8%<br />
        К оплате: {finalAmount().toFixed(2)} ₽
      </div>
    </button>

    <!-- Крипта -->
    <button
      class:active={paymentMethod === 'crypto'}
      onclick={() => paymentMethod = 'crypto'}
      class="recommended"
    >
      <div class="badge">⭐ Рекомендуем</div>
      <div class="icon">🪙</div>
      <div class="title">Криптовалюта</div>
      <div class="details">
        Бонус +3%<br />
        К оплате: {finalAmount().toFixed(2)} USDT<br />
        <span class="bonus">+{(amount * 0.03).toFixed(2)} ₽ бонус</span>
      </div>
    </button>

    <!-- P2P -->
    <button
      class:active={paymentMethod === 'p2p'}
      onclick={() => paymentMethod = 'p2p'}
    >
      <div class="icon">🔄</div>
      <div class="title">P2P перевод</div>
      <div class="details">
        Комиссия 3%<br />
        К оплате: {finalAmount().toFixed(2)} ₽<br />
        <span class="note">Обработка до 30 мин</span>
      </div>
    </button>
  </div>

  <!-- Кнопка оплаты -->
  <button class="pay-button" onclick={handleDeposit}>
    {#if paymentMethod === 'card'}
      Оплатить картой
    {:else if paymentMethod === 'crypto'}
      Оплатить криптой
    {:else}
      Получить реквизиты
    {/if}
  </button>

  <!-- Информация -->
  <div class="info">
    <h3>Почему криптовалюта выгоднее?</h3>
    <ul>
      <li>✅ Мгновенное зачисление (5-10 секунд)</li>
      <li>✅ Минимальная комиссия (~$0.01)</li>
      <li>✅ Бонус +3% к балансу</li>
      <li>✅ Анонимность</li>
    </ul>
  </div>
</div>

<style>
  .recommended {
    border: 2px solid #31a24c;
    position: relative;
  }

  .badge {
    position: absolute;
    top: -10px;
    right: 10px;
    background: #31a24c;
    color: white;
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: bold;
  }

  .bonus {
    color: #31a24c;
    font-weight: bold;
  }

  .note {
    color: #999;
    font-size: 12px;
  }
</style>
```

### Backend: Обработка карточных платежей

```typescript
// backend/payment-processor.ts

class PaymentProcessor {
  // Обработка платежа с YooKassa
  async processCardPayment(userId: string, amountRUB: number) {
    // 1. Получаем рубли на счет YooKassa
    // (автоматически через webhook)

    // 2. Конвертируем в USDT через Binance P2P
    const usdtAmount = await this.convertRUBtoUSDT(amountRUB);

    // 3. Начисляем баланс пользователю
    await this.creditUserBalance(userId, usdtAmount);

    // 4. Уведомляем пользователя
    await this.notifyUser(userId, usdtAmount);
  }

  private async convertRUBtoUSDT(amountRUB: number): Promise<number> {
    // Используем Binance P2P API
    const binance = new BinanceP2PService();

    // Находим лучшее предложение
    const offers = await binance.findUSDTOffers(amountRUB);
    const bestOffer = offers[0];

    // Покупаем USDT
    const order = await binance.buyUSDT(bestOffer.adv.advNo, amountRUB);

    // Возвращаем количество USDT
    return order.quantity;
  }

  private async creditUserBalance(userId: string, amount: number) {
    // Начисляем баланс в базе данных
    await db.users.update(userId, {
      balance: { increment: amount }
    });
  }

  private async notifyUser(userId: string, amount: number) {
    // Отправляем уведомление в Telegram
    await bot.api.sendMessage(
      userId,
      `✅ Баланс пополнен!\n💰 Сумма: ${amount} USDT\n⚡ Доступно для покупки`
    );
  }
}
```

---

## Сравнительная таблица

| Метод | KYC | Документы | Карты RUB | Выход в крипту | Комиссия | Сложность | Время внедрения |
|-------|-----|-----------|-----------|----------------|----------|-----------|----------------|
| **YooKassa** | ✅ | ИП/ООО | ✅ | ❌ Вручную | 2.8% | Низкая | 1-2 дня |
| **Stripe** | ✅ | Компания | ❌ | ❌ Вручную | 2.9% | Низкая | 1-2 дня |
| **CloudPayments** | ✅ | ИП/ООО | ✅ | ❌ Вручную | 2.8% | Низкая | 1-2 дня |
| **Alchemy Pay** | ✅ | Компания | ✅ | ✅ Авто | 3-5% | Средняя | 1-2 недели |
| **MoonPay** | ✅ | Компания | ✅ | ✅ Авто | 4.5% | Средняя | 1-2 недели |
| **Transak** | ✅ | Компания | ✅ | ✅ Авто | 3-5% | Средняя | 1-2 недели |
| **Binance P2P** | ⚠️ | Нет* | ✅ | ✅ Авто** | 0-0.1% | Высокая | 1-2 недели |
| **TON Connect** | ❌ | Нет | ❌ | ✅ | ~$0.01 | Средняя | 3-5 дней |
| **Гибрид (YooKassa + TON)** | ⚠️ | ИП/ООО* | ✅ | ✅ | 2.8% / $0.01 | Средняя | 1 неделя |

*Binance P2P: KYC только на бирже (личный аккаунт)
**Автоматизация требует разработки

---

## 🎯 Рекомендации для вашего случая

### Оптимальная стратегия:

#### Вариант A: **Минимальный старт** (без документов)

```
1. TON Connect + USDT (основной метод)
   - Криптовалюта напрямую
   - Без KYC/документов
   - Комиссия $0.01

2. Инструкция для оплаты картой (вручную):
   "Переведите на карту Тинькофф: 1234 5678 9012 3456
    После перевода отправьте скриншот боту"
   - Вы получаете рубли
   - Вручную конвертируете через Binance P2P
   - Начисляете баланс
```

**Плюсы:**
- ✅ Быстрый старт (1-3 дня)
- ✅ Без документов и KYC
- ✅ Минимальные затраты

**Минусы:**
- ❌ Ручная обработка карточных платежей
- ❌ Риск блокировки банковского счета

---

#### Вариант B: **Полуавтоматический** (требует ИП/ООО)

```
1. YooKassa (карты RUB) - автоматически
   ↓
2. Webhook → получили рубли
   ↓
3. Автоматическая покупка USDT через Binance P2P API
   ↓
4. Начисление баланса пользователю

+

5. TON Connect (крипта) - для продвинутых пользователей с бонусом
```

**Плюсы:**
- ✅ Автоматическая обработка
- ✅ Охват всех пользователей (карты + крипта)
- ✅ Легально (через ИП/ООО)

**Минусы:**
- ❌ Требуется ИП/ООО (от 10000₽ регистрация)
- ❌ Комиссия 2.8% YooKassa
- ❌ Сложнее внедрение (1-2 недели)

---

#### Вариант C: **Премиум** (требует компанию + KYC)

```
1. Alchemy Pay / Transak (карты → крипта автоматически)
   - Клиент платит картой
   - Вы получаете крипту

+

2. TON Connect (прямая крипта)
```

**Плюсы:**
- ✅ Полная автоматизация карты→крипта
- ✅ Международные карты (USD, EUR)
- ✅ Высокий уровень сервиса

**Минусы:**
- ❌ Требуется компания + полный KYC
- ❌ Одобрение 1-2 недели
- ❌ Высокие комиссии (3-5%)

---

## 💡 Мой финальный совет:

### Начните с **Варианта A** (TON Connect + ручные переводы)

1. **Неделя 1-2**: Запуск с TON Connect
   - Основной метод оплаты
   - Без документов
   - 90% пользователей

2. **Неделя 3-4**: Добавить ручную обработку карт
   - Для тех, у кого нет крипты
   - 10% пользователей
   - Берете наценку 5-10%

3. **Месяц 2-3**: Если объемы растут → регистрация ИП + YooKassa
   - Автоматизация карточных платежей
   - Binance P2P API для конвертации
   - Масштабирование

### Конверсионная воронка:

```
100 посетителей
    ↓
70 - оплатили криптой (TON Connect)
    ↓
20 - запросили оплату картой (ручная обработка)
    ↓
10 - ушли (не смогли/не захотели)

= 90% конверсия
```

---

## 📚 Полезные ссылки

### Telegram Payments
- YooKassa: https://yookassa.ru/telegram/
- Telegram API: https://core.telegram.org/bots/payments
- CloudPayments: https://cloudpayments.ru/

### Фиат-крипто шлюзы
- Alchemy Pay: https://dashboard.alchemypay.org/
- MoonPay: https://www.moonpay.com/business
- Transak: https://transak.com/business
- Simplex: https://www.simplex.com/partners

### P2P биржи
- Binance P2P: https://p2p.binance.com/
- Bybit P2P: https://www.bybit.com/p2p/
- EXMO (RU): https://exmo.com/
- Garantex (RU): https://garantex.org/

### Криптовалюты
- TON: https://ton.org/
- TON Connect: https://docs.ton.org/develop/dapps/ton-connect/

### Регистрация бизнеса
- ИП онлайн: https://www.nalog.gov.ru/
- Самозанятый: https://npd.nalog.ru/

---

**Последнее обновление:** 12 ноября 2025
