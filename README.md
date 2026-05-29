# Telegram-Style Shop Mini App

ဤသည်မှာ Telegram Mini App အဖြစ် တိုက်ရိုက်အသုံးပြုနိုင်သော Full-stack shop project ဖြစ်ပါသည်။ အသုံးပြုသူများအနေဖြင့် ၎င်းတို့၏ Telegram Account ကို အသုံးပြု၍ ချောမွေ့စွာ Login ဝင်ရောက်နိုင်ပြီး ကိုယ်ပိုင် Wallet System ဖြင့် ပစ္စည်းများ ဝယ်ယူနိုင်ပါသည်။

## 🚀 Core Features (အဓိက လုပ်ဆောင်ချက်များ)
* **Telegram Mini App Integration**: Telegram App အတွင်းမှတစ်ဆင့် အက်ပ်အား တိုက်ရိုက်ဖွင့်လှစ် အသုံးပြုနိုင်ခြင်း။
* **Seamless Login**: Telegram User ID ကို အသုံးပြု၍ သီးသန့် Shop Profile အလိုအလျောက် ဖန်တီးပေးခြင်း။
* **Internal Wallet System**: ကိုယ်ပိုင် Wallet Unit များဖြင့် ငွေပေးချေမှုစနစ်။
* **Telegram Sync**: မှာယူမှုအသစ်တိုင်းကို Telegram Bot မှတစ်ဆင့် Admin ထံ အချိန်နှင့်တပြေးညီ အသိပေးခြင်း။

## 💰 Wallet & Payment System
ဤ Shop ၏ ဝယ်ယူမှုအားလုံးအတွက် Wallet Unit စနစ်ကို အသုံးပြုပါသည်။

* **Exchange Rate**: 4,200 MMK = 1 Wallet Unit
* **Minimum Top Up**: 5 Units (21,000 MMK)
* **Supported Payment Methods**: KBZ Pay, Wave Pay, CB Pay, AYA Pay, Telegram Stars

## 🛠 Technical Stack
* **Backend**: Node.js, Express, MongoDB (Mongoose)
* **Frontend**: React, Tailwind CSS

## 📋 Getting Started

### Backend Setup
```bash
cd backend
npm install
# .env ဖိုင်အား စနစ်တကျ ပြင်ဆင်ပါ
npm run seed
npm run dev

```
### Frontend Setup
```bash
cd frontend
npm install
npm run dev

```
## ⚠️ Important Notes
 * **Wallet Security**: ငွေဖြည့်သွင်းမှုများအတွက် ငွေပေးခ��ေမှု အထောက်အထား (Screenshot/Transaction ID) တင်ပြရန် လိုအပ်ပါသည်။
 * **Policy**: ငွေဖြည့်သွင်းပြီးနောက် ပြန်အမ်းငွေ (Refund) ပြုလုပ်၍မရပါ။
 * **Security**: မသင်္ကာဖွယ်ရာ ငွေပေးချေမှုများ သို့မဟုတ် လိမ်လည်မှုများတွေ့ရှိပါက အကောင့်ကို အချိန်မရွေး ပိတ်သိမ်းနိုင်ပါသည်။
**Developer Note:** ဤပရောဂျက်သည် Telegram Mini App များအတွက် Industry Standard ဖြစ်သော နည်းပညာများကို အသုံးပြုထားပြီး Scalability နှင့် Security ကို အထူးအလေးပေး တည်ဆောက်ထားပါသည်။
