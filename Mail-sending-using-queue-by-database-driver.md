# Introduction

Web Application ဖန်တီးတဲ့အခါမှာ တချို့လုပ်ဆောင်ချက်တွေက အချိန်အတော်ကြာတာတွေရှိပါတယ်။ ဥပမာ CSV Import လုပ်တဲ့အခါမျိုးမှာပေ့ါ။ ဒီလို ကြာတဲ့လုပ်ဆောင်ချက်ကို Background မှာလုပ်မယ်ဆိုရင် အသုံးပြုသူ‌တွေအတွက် စောင့်ရတဲ့ အချိန်သက်သာပါလိမ့်မယ်။ Laravel မှာ [Queue](https://laravel.com/docs/8.x/queues) ကိုအသုံးပြုပြီး Background Job တွေ Run လို့ရနိုင်ပါတယ်။

# Configuring Laravel queues

Job (Queue တွင် အစဉ်အတိုင်းလုပ်မ့ယ် အလုပ်) တွေကို Run ဖို့အတွက် သင့်တော်မယ့် [Queue Connection](https://laravel.com/docs/8.x/queues#driver-prerequisites) ကိုချိတ်ဆက်ပေးဖို့ပါမယ်။ Laravel က Queue Driver (Database, Redis) စသဖြင့် အသုံးပြုနိင်ပါတယ်။ အခု နမူနာ သင်ခန်းစာမှာ Database ကိုအသုံးပြုသွားပါမယ်။

Database ကိုအသုံးပြုမယ်ဆိုတော့ Job တွေသိမ်းဆည်းနိုင်ဖို့အတွက် ပထမဦးဆုံး Job Table တည်ဆောက်ဖို့အတွက် အခု command ကို run ပေးပါ။

```
php artisan queue:table

php artisan migrate
```

`.env` ဖိုင်မှာ `QUEUE_CONNECTION`ကို `database` ပြောင်းပေးပါ။

```
QUEUE_CONNECTION=database
```

## Creating Job

အခု သင်ခန်းစာ Queue လုပ်ဆောင်ချက်ကိုပဲ အဓိက ပြောပြမှာဖြစ်တဲ့အတွက် CSV Import မလုပ်တော့ပါဘူး။ အဲ့အစား ရိုးရှင်းတဲ့ Mail ပို့တဲ့လုပ်ဆောင်ချက်နဲ့ပဲ နမူနာပြလုပ်ပါမယ်။ ဒါဆို Mail ပိုတဲ့လုပ်ငန်းစဉ်လုပ်ဖို့အတွက် `UserMailableJob` class ကို artisan command အသုံးပြုပြီးဖန်တီးပါ့မယ်။

```
php artisan make:job UserMailableJob
```

## Creating Mail

Mail ၁ ခုဖန်တီးပါမယ်။

```
php artisan make:mail UserMailable
```

`UserMailable` class ရဲ့ `build` method မှာ အောက်ကုဒ်ကို ကူးထည့်ပေးပါ။

```php
public function build()
{
    return $this->view('mail.user');
}
```

## Creating Mail Template

Mail ဖန်တီးပြီးနောက် Mail Template ဖန်တီးဖို့အတွက် views folder ‌အောက်မှာ mail folder ဆောက်ပြီး `user.blade.php` ဖိုင်ကိုဖန်တီးပါ။

```
resources/views/mail/user.blade.php
```

အဲ့ဖိုင်ထဲမှာ `A user was created successfully.` (သို့) ကြိုက်ရာစာသားထည့်ပါ။

## Updating Job

`UserMailableJob` ကို Run တဲ့အခါ Mail ပို့ရန်အတွက် handle method မှာ အောက်က code ကို ကူးထည့်ပါ။

```php
use App\Mail\UserMailable;
use Illuminate\Support\Facades\Mail;

public function handle()
{
    Mail::to('johndoe@test.com')->send(new UserMailable());
}
```

## Creating Route

Mail ပို့သည့် Route ကို ဖန်တီးပါမယ်။ နမူနာဖြစ်တဲ့အတွက် Controller မဖန်တီးတော့ပဲ `Closure` နဲ့ပဲရေးပါမယ်။

```php
use App\Jobs\UserMailableJob;
use Illuminate\Support\Facades\Route;

Route::get('mail/send', function () {
    UserMailableJob::dispatch();

    return 'Mail sent successfully';
});
```

## Sending Mail

Development Server မ run ရသေးရင် run ပေးပါ။

```
php artisan serve
```

Mail ပို့ဖို့အတွက် `https://localhost:8000/mail/send` သို့သွားပါ။ ဒီအချိန်မှာ Mail Inbox စစ်ကြည့်ရင် Mail ရောက်မှာမဟုတ်သေးပါဘူး။ ဘာလိုလဲဆိုတော့ Background Process ဖြစ်သွားတဲ့ Web Server ကအတိုင်းလုပ်မှာ မဟုတ်တော့ပါဘူး။ Background Job အလုပ်လုပ်ဖို့အတွက် Queue ကို run ပေးဖို့လို့ပါတယ်။ အောက်က command သုံးပြီး run ပါ။

```
php artisan queue:work
```
အခု အချိန်မှာတော့ Mail Inbox ကိုစစ်ကြည့်ရင် Mail ရောက်နေတာကိုတွေ့ပါလိမ့်။ တကယ်လို့မရောက်ရင် `.env` မှာ Mail setup လုပ်တာ မှန်မမှတ်ပြန်စစ်ပါ။

ရပ်တန့်ရင် `Ctrl + c` ကိုနှိပ်ပါ။ ဒီလောက်ဆို Queue အလုပ်လုပ်ပုံကို နားလည်မယ်လို့ထင်ပါတယ်။ ထပ်လေ့လာချင်တယ်ဆိုရင် [Queue](https://laravel.com/docs/8.x/queues#driver-prerequisites) မှာလေ့လာနိုင်ပါတယ်။ အခု ‌သင်ခန်းစာအတွက် code နမူနာကို [ဒီလင့်](https://github.com/thetminnhtun-scm/laravel-queue-sample) မှာကြည့်နိုင်ပါတယ်။ ‌ကျေးဇူးတင်ပါတယ်။

