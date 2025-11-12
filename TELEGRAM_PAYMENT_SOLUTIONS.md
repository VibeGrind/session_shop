# Решения для приема платежей в Telegram Mini Apps

## 📋 Оглавление

1. [Обзор доступных решений](#обзор-доступных-решений)
2. [Вариант 1: Telegram Stars (Официальное решение)](#вариант-1-telegram-stars-официальное-решение)
3. [Вариант 2: TON Connect + TON/USDT (Рекомендуется)](#вариант-2-ton-connect--tonusdt-рекомендуется)
4. [Вариант 3: Криптошлюзы без KYC](#вариант-3-криптошлюзы-без-kyc)
5. [Вариант 4: Wallet Pay (Официальный Telegram)](#вариант-4-wallet-pay-официальный-telegram)
6. [Сравнительная таблица](#сравнительная-таблица)
7. [Рекомендуемое решение для вашего кейса](#рекомендуемое-решение-для-вашего-кейса)
8. [Примеры кода](#примеры-кода)

---

## Обзор доступных решений

### 🎯 Ваши требования:
- ✅ Без документов, ИП, ООО
- ✅ Быстро, просто, понятно
- ✅ Криптовалюта (деньги к вам напрямую)
- ✅ Для Telegram Mini Apps
- ✅ Пользователи пополняют баланс → вы покупаете аккаунты на lzt.market → перепродаете с наценкой

### ⚠️ Важное ограничение от Telegram (2025):

> **Все цифровые товары/услуги в Telegram Mini Apps ДОЛЖНЫ использовать Telegram Stars**
>
> Это требование App Store и Google Play. **НО:** Telegram Stars остаются внутри экосистемы Telegram и не выводятся в фиат/крипту напрямую.

**Вывод:** Telegram Stars **НЕ ПОДХОДЯТ** для вашего случая, т.к. вам нужны реальные деньги для покупки на lzt.market.

---

## Вариант 1: Telegram Stars (Официальное решение)

### Описание
Внутренняя валюта Telegram для покупки цифровых товаров.

### ✅ Преимущества
- Официальное решение Telegram
- Встроено в Telegram API
- Не требует дополнительных интеграций
- Соответствует политике App Store/Google Play

### ❌ Недостатки
- **Stars НЕ ВЫВОДЯТСЯ в крипту/фиат напрямую**
- Деньги остаются в экосистеме Telegram
- **НЕ ПОДХОДИТ для покупки на lzt.market**
- Можно использовать только для внутренних сервисов Telegram

### Когда использовать
Только если ваш сервис полностью работает внутри Telegram и не требует внешних расходов.

### Код интеграции

```javascript
// Создание инвойса с Telegram Stars
const response = await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/createInvoiceLink`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    title: 'Пополнение баланса',
    description: '100 рублей на баланс',
    payload: 'user_123_balance_100',
    currency: 'XTR', // Telegram Stars
    prices: [{ label: '100 рублей', amount: 100 }], // amount в Stars
    provider_token: '' // Пустой для Stars
  })
});

// В Mini App открываем инвойс
window.Telegram.WebApp.openInvoice(invoiceLink, (status) => {
  if (status === 'paid') {
    // Начислить баланс пользователю
  }
});
```

### Документация
- https://core.telegram.org/bots/payments-stars

---

## Вариант 2: TON Connect + TON/USDT (Рекомендуется) ⭐

### Описание
Прямая интеграция с TON блокчейном через TON Connect. Деньги приходят **напрямую на ваш криптокошелек**.

### ✅ Преимущества
- **Деньги напрямую к вам в кошелек** (TON, USDT, другие jettons)
- Без посредников и платформ
- Низкие комиссии (~0.01-0.05 TON за транзакцию)
- Мгновенные транзакции (~5 секунд)
- Полная анонимность (без KYC/документов)
- **TON - эксклюзивный блокчейн для Telegram Mini Apps с 2025 года**
- Встроенная поддержка в Telegram (большинство пользователей уже имеют TON кошельки)

### ❌ Недостатки
- Требует технической реализации
- Нужно самостоятельно отслеживать входящие платежи
- Волатильность криптовалют (можно использовать USDT для стабильности)

### Архитектура

```
[Клиент Telegram Mini App]
         ↓ (TON Connect)
[TON Wallet пользователя]
         ↓ (отправка TON/USDT)
[Ваш криптокошелек TON]
         ↓
[Backend проверяет транзакцию]
         ↓
[Начисление баланса пользователю]
```

### Поддерживаемые токены
- **TON** (нативная монета)
- **USDT** (стейблкоин, привязан к доллару)
- **USDC** (стейблкоин)
- Любые jettons на TON блокчейне

### Код интеграции

#### 1. Установка зависимостей

```bash
npm install @tonconnect/ui-react ton ton-core ton-crypto
```

#### 2. Frontend (Svelte 5)

```typescript
// src/lib/stores/ton-wallet.svelte.ts
import { TonConnectUI } from '@tonconnect/ui';

class TonWalletStore {
  tonConnectUI = $state<TonConnectUI | null>(null);
  walletAddress = $state<string | null>(null);
  isConnected = $derived(this.walletAddress !== null);

  async init() {
    this.tonConnectUI = new TonConnectUI({
      manifestUrl: 'https://yourdomain.com/tonconnect-manifest.json',
      buttonRootId: 'ton-connect-button'
    });

    this.tonConnectUI.onStatusChange((wallet) => {
      if (wallet) {
        this.walletAddress = wallet.account.address;
      } else {
        this.walletAddress = null;
      }
    });
  }

  async connect() {
    await this.tonConnectUI?.connectWallet();
  }

  async disconnect() {
    await this.tonConnectUI?.disconnect();
  }

  // Отправка USDT платежа
  async sendUSDTPayment(amount: number, userId: string) {
    const USDT_JETTON_MASTER = 'EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs';
    const YOUR_WALLET = 'YOUR_TON_WALLET_ADDRESS';

    // Формируем payload с user_id для идентификации платежа
    const comment = `deposit_${userId}_${Date.now()}`;

    const transaction = {
      validUntil: Math.floor(Date.now() / 1000) + 600, // 10 минут
      messages: [
        {
          address: USDT_JETTON_MASTER,
          amount: (amount * 1e9).toString(), // USDT в нано-единицах
          payload: comment // Комментарий для идентификации
        }
      ]
    };

    return await this.tonConnectUI?.sendTransaction(transaction);
  }
}

export const tonWalletStore = new TonWalletStore();
```

#### 3. Backend (Node.js) - Отслеживание платежей

```typescript
// backend/ton-payment-tracker.ts
import { TonClient, Address } from 'ton';
import { getHttpEndpoint } from '@orbs-network/ton-access';

class TonPaymentTracker {
  private client: TonClient;
  private yourWallet: Address;
  private processedTransactions = new Set<string>();

  async init() {
    const endpoint = await getHttpEndpoint({ network: 'mainnet' });
    this.client = new TonClient({ endpoint });
    this.yourWallet = Address.parse('YOUR_TON_WALLET_ADDRESS');
  }

  // Проверка новых транзакций каждые 5 секунд
  async startTracking() {
    setInterval(async () => {
      await this.checkNewTransactions();
    }, 5000);
  }

  async checkNewTransactions() {
    const transactions = await this.client.getTransactions(this.yourWallet, {
      limit: 10
    });

    for (const tx of transactions) {
      const txHash = tx.hash().toString('hex');

      if (this.processedTransactions.has(txHash)) {
        continue; // Уже обработали
      }

      // Проверяем входящую транзакцию
      if (tx.inMessage?.info.type === 'internal') {
        const amount = tx.inMessage.info.value.coins;
        const comment = tx.inMessage.body; // Парсим комментарий

        // Извлекаем user_id из комментария
        const match = comment?.match(/deposit_(\d+)_/);
        if (match) {
          const userId = match[1];
          const amountTON = Number(amount) / 1e9;

          // Начисляем баланс пользователю
          await this.creditUserBalance(userId, amountTON);

          this.processedTransactions.add(txHash);
        }
      }
    }
  }

  async creditUserBalance(userId: string, amount: number) {
    // Ваша логика начисления баланса
    console.log(`Credited ${amount} TON to user ${userId}`);
    // await db.users.update(userId, { balance: balance + amount });
  }
}

export const tracker = new TonPaymentTracker();
```

#### 4. tonconnect-manifest.json

```json
{
  "url": "https://yourdomain.com",
  "name": "Telegram Session Shop",
  "iconUrl": "https://yourdomain.com/icon.png",
  "termsOfUseUrl": "https://yourdomain.com/terms",
  "privacyPolicyUrl": "https://yourdomain.com/privacy"
}
```

### Готовый пример
GitHub: https://github.com/ton-community/tma-usdt-payments-demo

### Документация
- TON Connect: https://docs.ton.org/develop/dapps/ton-connect/
- Payments Processing: https://docs.ton.org/v3/guidelines/dapps/asset-processing/payments-processing
- TMA Demo: https://github.com/ton-community/tma-usdt-payments-demo

---

## Вариант 3: Криптошлюзы без KYC

### Описание
Сторонние платежные шлюзы, которые принимают крипту от пользователей и пересылают вам (минус комиссия).

### Сравнение провайдеров

| Провайдер | KYC | Комиссия | Криптовалют | Telegram интеграция | Минимум |
|-----------|-----|----------|-------------|---------------------|---------|
| **OxaPay** | ❌ Нет | 0.4% | 10+ (BTC, ETH, USDT, TON, TRX, LTC) | ✅ Отличная | Нет |
| **MaxelPay** | ❌ Нет* | 0.4% | 10+ блокчейнов | ✅ Есть | Нет |
| **NOWPayments** | ❌ Нет** | 0.5-1% | 300+ | ✅ Есть | Нет |
| **Cryptomus** | ⚠️ Да*** | 0.4-2% | 15+ | ✅ Есть | Нет |

*MaxelPay: позиционируется как No KYC, но есть упоминания о KYB процедурах
**NOWPayments: KYC не нужен для крипто-крипто, нужен для вывода в фиат
***Cryptomus: требует KYC для бизнес-кошелька

### ✅ Преимущества
- Готовое решение "из коробки"
- API и SDK
- Автоматическая обработка платежей
- Поддержка множества криптовалют
- Встроенные инструменты для Telegram

### ❌ Недостатки
- Комиссия 0.4-1% (дороже чем TON Connect)
- Зависимость от стороннего сервиса
- Возможны проблемы с доступностью

### Рекомендация: **OxaPay** ⭐

**Почему OxaPay:**
- Гарантированно без KYC (только email)
- Минимальная комиссия 0.4%
- Лучшая интеграция с Telegram
- Поддержка TON, USDT, BTC, ETH
- Автоматический обмен между криптовалютами

### Код интеграции OxaPay

#### 1. Регистрация и настройка

1. Зайти на https://oxapay.com
2. Зарегистрироваться через Telegram или email
3. Получить API ключ в личном кабинете
4. Настроить webhook URL для уведомлений

#### 2. Backend (Node.js)

```typescript
// backend/oxapay-integration.ts
import crypto from 'crypto';

const OXAPAY_API_KEY = 'your_api_key';
const OXAPAY_MERCHANT_ID = 'your_merchant_id';

// Создание платежного инвойса
async function createPaymentInvoice(
  userId: string,
  amount: number,
  currency: 'USDT' | 'BTC' | 'TON' = 'USDT'
) {
  const response = await fetch('https://api.oxapay.com/merchants/request', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      merchant: OXAPAY_MERCHANT_ID,
      amount: amount,
      currency: currency,
      lifeTime: 30, // 30 минут на оплату
      feePaidByPayer: 1, // Комиссию платит плательщик
      underPaidCover: 2, // Принимать платежи с недоплатой до 2%
      callbackUrl: `https://yourdomain.com/api/oxapay/callback`,
      returnUrl: `https://yourdomain.com/payment-success`,
      description: `Пополнение баланса для пользователя ${userId}`,
      orderId: `deposit_${userId}_${Date.now()}` // Уникальный ID
    })
  });

  const data = await response.json();

  return {
    paymentUrl: data.payLink, // Ссылка для оплаты
    trackId: data.trackId // ID для отслеживания
  };
}

// Webhook обработчик
async function handleOxaPayWebhook(req: Request) {
  const payload = await req.json();

  // Проверка подписи
  const signature = req.headers.get('signature');
  const calculatedSignature = crypto
    .createHmac('sha256', OXAPAY_API_KEY)
    .update(JSON.stringify(payload))
    .digest('hex');

  if (signature !== calculatedSignature) {
    throw new Error('Invalid signature');
  }

  // Обработка платежа
  if (payload.status === 'Paid') {
    const orderId = payload.orderId; // deposit_123_1234567890
    const amount = payload.amount;
    const currency = payload.currency;

    // Извлекаем user_id
    const match = orderId.match(/deposit_(\d+)_/);
    if (match) {
      const userId = match[1];

      // Начисляем баланс
      await creditUserBalance(userId, amount, currency);
    }
  }

  return { success: true };
}

// Проверка статуса платежа
async function checkPaymentStatus(trackId: string) {
  const response = await fetch('https://api.oxapay.com/merchants/inquiry', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      merchant: OXAPAY_MERCHANT_ID,
      trackId: trackId
    })
  });

  return await response.json();
}
```

#### 3. Frontend (Svelte 5)

```typescript
// src/lib/stores/payment.svelte.ts
class PaymentStore {
  isLoading = $state(false);
  paymentUrl = $state<string | null>(null);

  async createDeposit(amount: number, currency: 'USDT' | 'BTC' | 'TON') {
    this.isLoading = true;

    try {
      const response = await fetch('/api/payments/create', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ amount, currency })
      });

      const data = await response.json();
      this.paymentUrl = data.paymentUrl;

      // Открываем в Telegram WebApp
      if (window.Telegram?.WebApp) {
        window.Telegram.WebApp.openLink(data.paymentUrl);
      } else {
        window.open(data.paymentUrl, '_blank');
      }
    } catch (error) {
      console.error('Payment error:', error);
    } finally {
      this.isLoading = false;
    }
  }
}

export const paymentStore = new PaymentStore();
```

### Документация OxaPay
- API Docs: https://docs.oxapay.com/
- Telegram Integration: https://oxapay.com/blog/crypto-payment-gateway-for-telegram/

---

## Вариант 4: Wallet Pay (Официальный Telegram)

### Описание
Официальное криптоплатежное решение от Telegram.

### ✅ Преимущества
- Официальное решение Telegram
- Встроено в Telegram
- Поддержка крипты и фиата

### ❌ Недостатки
- **Требуется одобрение Telegram** (очередь ~200 компаний)
- Процесс подачи заявки
- Возможны требования к бизнесу
- Долгое ожидание

### Статус
На начало 2025 года - в стадии бета-тестирования.

### Документация
- https://pay.wallet.tg/

---

## Сравнительная таблица

| Критерий | Telegram Stars | TON Connect | Криптошлюзы (OxaPay) | Wallet Pay |
|----------|---------------|-------------|---------------------|------------|
| **Без KYC/документов** | ✅ | ✅ | ✅ | ⚠️ Требует заявки |
| **Быстрая интеграция** | ✅ Легко | ⚠️ Средне | ✅ Легко | ❌ Долго |
| **Деньги к вам** | ❌ Нет | ✅ Да | ✅ Да | ✅ Да |
| **Комиссия** | ~5-10% | ~0.01-0.05 TON | 0.4-1% | Неизвестно |
| **Для покупки на lzt.market** | ❌ | ✅ | ✅ | ✅ |
| **Сложность разработки** | Низкая | Средняя | Низкая | Низкая |
| **Поддержка USDT** | ❌ | ✅ | ✅ | ✅ |
| **Анонимность** | ⚠️ | ✅ | ✅ | ⚠️ |

---

## Рекомендуемое решение для вашего кейса

### 🎯 Лучший вариант: **TON Connect + USDT** (основной) + **OxaPay** (дополнительный)

### Почему эта комбинация:

#### 1. **TON Connect + USDT** (Основной метод)
- ✅ **Минимальные комиссии** (~$0.01 за транзакцию)
- ✅ **Деньги напрямую к вам** (без посредников)
- ✅ **USDT стабилен** (привязан к доллару, нет волатильности)
- ✅ **Встроен в Telegram** (пользователи уже имеют TON кошельки)
- ✅ **Полный контроль** над средствами

#### 2. **OxaPay** (Для пользователей без TON кошелька)
- ✅ **Поддержка BTC, ETH, других криптовалют**
- ✅ **Готовое решение** (меньше разработки)
- ✅ **Автоконвертация** в нужную криптовалюту
- ✅ **Telegram Bot** для удобства

### Архитектура решения

```
┌─────────────────────────────────────────────────────┐
│          Telegram Mini App (Svelte 5)               │
│                                                     │
│  ┌──────────────────┐  ┌──────────────────┐       │
│  │  TON Connect     │  │  OxaPay Button   │       │
│  │  (USDT/TON)      │  │  (BTC/ETH/др)    │       │
│  └────────┬─────────┘  └────────┬─────────┘       │
└───────────┼────────────────────┼──────────────────┘
            │                    │
            ▼                    ▼
┌───────────────────┐  ┌──────────────────┐
│  Ваш TON кошелек  │  │  OxaPay Gateway  │
│                   │  │                  │
│  USDT/TON         │  │  → Ваш кошелек   │
│  (комиссия ~$0.01)│  │  (комиссия 0.4%) │
└───────────────────┘  └──────────────────┘
            │                    │
            └──────────┬─────────┘
                       ▼
            ┌────────────────────┐
            │  Backend Server    │
            │                    │
            │  Отслеживание      │
            │  транзакций +      │
            │  webhook OxaPay    │
            └──────────┬─────────┘
                       ▼
            ┌────────────────────┐
            │  Database          │
            │                    │
            │  Баланс юзеров     │
            └────────────────────┘
```

### Workflow пополнения баланса

1. **Пользователь выбирает сумму** в Mini App
2. **Пользователь выбирает способ оплаты:**
   - **TON Connect** → Прямая оплата USDT/TON
   - **OxaPay** → Оплата через BTC/ETH/другие криптовалюты
3. **Backend отслеживает платеж:**
   - TON: проверка транзакций каждые 5 секунд
   - OxaPay: webhook уведомление
4. **Баланс начисляется пользователю**
5. **Пользователь покупает Telegram аккаунты** в вашем магазине
6. **Вы покупаете на lzt.market** и передаете пользователю

### Конвертация валют

Для автоматического обмена криптовалют используйте:
- **ChangeNOW API** (без KYC, мгновенный обмен)
- **SimpleSwap API** (без KYC)
- **StealthEX API** (анонимный)

```typescript
// Пример: конвертация BTC → USDT для пополнения lzt.market
async function convertToUSDT(btcAmount: number) {
  const response = await fetch('https://api.changenow.io/v1/exchange-amount/btc_usdt', {
    method: 'GET',
    params: { amount: btcAmount }
  });

  const data = await response.json();
  return data.estimatedAmount; // USDT
}
```

---

## Примеры кода

### Полный пример Mini App с TON Connect

```typescript
// src/routes/+page.svelte
<script lang="ts">
  import { onMount } from 'svelte';
  import { tonWalletStore } from '$lib/stores/ton-wallet.svelte';
  import { paymentStore } from '$lib/stores/payment.svelte';

  let depositAmount = $state(100);
  let selectedCurrency = $state<'USDT' | 'TON' | 'BTC'>('USDT');

  onMount(async () => {
    await tonWalletStore.init();
  });

  async function handleDeposit() {
    if (selectedCurrency === 'USDT' || selectedCurrency === 'TON') {
      // TON Connect платеж
      if (!tonWalletStore.isConnected) {
        await tonWalletStore.connect();
      }
      await tonWalletStore.sendUSDTPayment(depositAmount, 'user_123');
    } else {
      // OxaPay платеж
      await paymentStore.createDeposit(depositAmount, selectedCurrency);
    }
  }
</script>

<div class="container">
  <h1>Пополнение баланса</h1>

  <!-- Выбор суммы -->
  <div class="amount-input">
    <label>Сумма (USDT):</label>
    <input type="number" bind:value={depositAmount} min="10" step="10" />
  </div>

  <!-- Выбор валюты -->
  <div class="currency-select">
    <button
      class:active={selectedCurrency === 'USDT'}
      onclick={() => selectedCurrency = 'USDT'}
    >
      USDT (TON)
    </button>
    <button
      class:active={selectedCurrency === 'TON'}
      onclick={() => selectedCurrency = 'TON'}
    >
      TON
    </button>
    <button
      class:active={selectedCurrency === 'BTC'}
      onclick={() => selectedCurrency = 'BTC'}
    >
      BTC (OxaPay)
    </button>
  </div>

  <!-- Кнопка оплаты -->
  {#if selectedCurrency === 'USDT' || selectedCurrency === 'TON'}
    {#if tonWalletStore.isConnected}
      <button onclick={handleDeposit} class="pay-button">
        Оплатить {depositAmount} {selectedCurrency}
      </button>
      <p>Кошелек: {tonWalletStore.walletAddress}</p>
    {:else}
      <button onclick={() => tonWalletStore.connect()} class="connect-button">
        Подключить TON кошелек
      </button>
    {/if}
  {:else}
    <button onclick={handleDeposit} class="pay-button">
      Оплатить через OxaPay
    </button>
  {/if}

  <!-- Информация -->
  <div class="info">
    <p>✅ Комиссия TON/USDT: ~$0.01</p>
    <p>✅ Комиссия BTC: 0.4% (OxaPay)</p>
    <p>⚡ Зачисление: 5-30 секунд</p>
  </div>
</div>

<style>
  .container {
    max-width: 600px;
    margin: 0 auto;
    padding: 20px;
  }

  .pay-button {
    background: #0088cc;
    color: white;
    padding: 15px 30px;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
  }

  .connect-button {
    background: #31a24c;
    color: white;
    padding: 15px 30px;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
  }

  .currency-select {
    display: flex;
    gap: 10px;
    margin: 20px 0;
  }

  .currency-select button {
    flex: 1;
    padding: 10px;
    border: 2px solid #ddd;
    border-radius: 8px;
    background: white;
    cursor: pointer;
  }

  .currency-select button.active {
    border-color: #0088cc;
    background: #e6f3ff;
  }

  .info {
    margin-top: 20px;
    padding: 15px;
    background: #f5f5f5;
    border-radius: 8px;
  }

  .info p {
    margin: 5px 0;
    font-size: 14px;
  }
</style>
```

### Backend API

```typescript
// backend/api/payments/create.ts
import { createPaymentInvoice } from '../../oxapay-integration';
import { getUserId } from '../../auth';

export async function POST(request: Request) {
  const { amount, currency } = await request.json();
  const userId = await getUserId(request);

  if (!userId) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  // Создаем инвойс в OxaPay
  const invoice = await createPaymentInvoice(userId, amount, currency);

  return Response.json({
    paymentUrl: invoice.paymentUrl,
    trackId: invoice.trackId
  });
}

// backend/api/oxapay/callback.ts
import { handleOxaPayWebhook } from '../../oxapay-integration';

export async function POST(request: Request) {
  try {
    await handleOxaPayWebhook(request);
    return Response.json({ success: true });
  } catch (error) {
    console.error('Webhook error:', error);
    return Response.json({ error: 'Invalid webhook' }, { status: 400 });
  }
}
```

---

## 💡 Итоговые рекомендации

### Для вашего случая (магазин Telegram сессий):

1. **Основной метод**: TON Connect + USDT
   - Минимальные комиссии
   - Деньги напрямую к вам
   - Встроено в Telegram

2. **Дополнительный метод**: OxaPay
   - Для пользователей с BTC/ETH
   - Готовое решение
   - Комиссия 0.4%

3. **НЕ использовать**: Telegram Stars
   - Деньги не выводятся
   - Не подходит для покупки на lzt.market

### Преимущества комбинированного подхода:

- ✅ **Охват аудитории**: TON пользователи + BTC/ETH пользователи
- ✅ **Минимальные затраты**: большинство через TON (комиссия $0.01)
- ✅ **Быстрая разработка**: OxaPay готовый SDK
- ✅ **Полный контроль**: деньги сразу у вас
- ✅ **Без документов**: обе опции анонимны

### Дополнительные фишки:

1. **Бонусы за пополнение через TON**:
   ```
   Пополнение через TON/USDT: +5% бонус
   Пополнение через BTC/ETH: стандартно
   ```

2. **Автообмен криптовалют** через ChangeNOW API:
   - Пользователь платит BTC
   - Вы получаете USDT
   - Без регистрации/KYC

3. **Уведомления в Telegram**:
   ```typescript
   await telegram.sendMessage(userId,
     '✅ Баланс пополнен!\n💰 Сумма: 100 USDT\n⚡ Доступно для покупки'
   );
   ```

---

## 📚 Полезные ссылки

### TON
- Документация: https://docs.ton.org
- TON Connect: https://github.com/ton-connect/sdk
- USDT Demo: https://github.com/ton-community/tma-usdt-payments-demo
- TON API: https://toncenter.com/api/v2/

### Криптошлюзы
- OxaPay: https://oxapay.com
- OxaPay API: https://docs.oxapay.com
- NOWPayments: https://nowpayments.io
- MaxelPay: https://www.maxelpay.com

### Обменники (без KYC)
- ChangeNOW: https://changenow.io/api
- SimpleSwap: https://simpleswap.io/api
- StealthEX: https://stealthex.io/api

### Telegram
- Mini Apps: https://core.telegram.org/bots/webapps
- Telegram Stars: https://core.telegram.org/bots/payments-stars
- Payment API: https://core.telegram.org/bots/payments

---

**Последнее обновление:** 12 ноября 2025
