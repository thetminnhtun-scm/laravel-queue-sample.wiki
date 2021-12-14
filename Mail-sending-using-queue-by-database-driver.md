# Introduction

Web Application ဖန်တီးတဲ့အခါမှာ တချို့လုပ်ဆောင်ချက်တွေက အချိန်အတော်ကြာတာတွေရှိပါတယ်။ ဥပမာ CSV Import လုပ်တဲ့အခါတွေမှာပေါ။ ဒီလို ကြာတဲ့လုပ်ဆောင်ချက်ကိုသာ Background မှာလုပ်မယ်ဆိုရင် အသုံးပြုသူ‌တွေအတွက် စောင့်ရတဲ့ အချိန်သက်သာပါလိမ့်မယ်။ Laravel မှာ [Queue](https://laravel.com/docs/8.x/queues) ကိုအသုံးပြုပြီး Background Job တွေ Run လို့ရနိုင်ပါတယ်။

## Configuring Laravel queues

Job (Queue တွင် အစဉ်အတိုင်းလုပ်မယ် အလုပ်) တွေကို Run ဖို့အတွက် သင့်တော်မယ့် [Queue Connection](https://laravel.com/docs/8.x/queues#driver-prerequisites) ကိုချိတ်ဆက်ပေးဖို့ပါမယ်။ Laravel က Queue Driver (Database, Redis) စသဖြင့် အသုံးပြုနိင်ပါတယ်။ အခု နမူနာ သင်ခန်းစာမှာ Database ကိုအသုံးပြုသွားပါမယ်။

Database ကိုအသုံးပြုမယ်ဆိုတော့ Job တွေသိမ်းဆည်းနိုင်ဖို့အတွက် ပထမဦးဆုံး Job Table တည်ဆောက်ဖို့အတွက် အခု command ကို run ပေးပါ။

```
php artisan queue:table

php artisan migrate
```

