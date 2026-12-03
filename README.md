# Myanmar Social Media Trend Analyzer

မြန်မာနိုင်ငံနှင့်သက်ဆိုင်သော Facebook၊ TikTok၊ YouTube စသည့် လူမှုကွန်ရက် content များကို CSV/JSON မှ တင်သွင်းပြီး စစ်ထုတ်၊ engagement အလိုက်စီ၊ keyword နှင့် content idea များကိုကြည့်ရှုနိုင်သည့် browser-only dashboard ဖြစ်သည်။ Build step သို့မဟုတ် server မလိုပါ။

## အရေးကြီးသော ဒေတာမှတ်ချက်

ဤ app သည် Facebook/TikTok/YouTube မှ အလိုအလျောက် live ဒေတာမယူပါ။ စာမျက်နှာတွင် ပါဝင်သည့် sample များသည် သရုပ်ပြအတွက်သာဖြစ်ပြီး လက်ရှိ trending ဟု မဆိုလိုပါ။ အမှန်တကယ် trend သတ်မှတ်ရန် ကိုယ်တိုင်ပိုင်ဆိုင်သော သို့မဟုတ် တရားဝင်ရရှိထားသော export/analytics ဒေတာကို တင်သွင်းပါ။ Platform API အသုံးပြုပါက သက်ဆိုင်ရာ developer policy၊ ခွင့်ပြုချက်နှင့် privacy စည်းကမ်းများကို လိုက်နာပါ။

## စတင်အသုံးပြုခြင်း

1. Repository ကို clone/download လုပ်ပါ၊ သို့မဟုတ် `index.html` ကို browser ဖြင့်တိုက်ရိုက်ဖွင့်ပါ။
2. `index.html` တွင် **ဒေတာတင်သွင်းရန်** ကိုနှိပ်ပြီး CSV သို့မဟုတ် JSON ဖိုင်ရွေးပါ။
3. Platform၊ ကာလနှင့် ရှာဖွေရေး filter များဖြင့်ရလဒ်ကို စစ်ထုတ်ပါ။
4. လိုအပ်ပါက လက်ရှိဒေတာကို JSON အဖြစ် export လုပ်ပါ။ Browser ထဲတွင်သာ လုပ်ဆောင်ပြီး တင်သွင်းထားသောဖိုင်ကို server သို့ မပို့ပါ။

## CSV ဒေတာဖွဲ့စည်းပုံ

Header row လိုအပ်သည်။ အောက်ပါ column အမည်များကို အကြံပြုသည် (အမည်တူ alias များကိုလည်း လက်ခံနိုင်သည်)။

| Column | အဓိပ္ပာယ် |
|---|---|
| `platform` | Facebook, TikTok, YouTube စသည် |
| `title` | post/video ခေါင်းစဉ် သို့မဟုတ် အတိုချုပ် |
| `url` | မူရင်း public content URL |
| `author` | စာမျက်နှာ/ဖန်တီးသူ |
| `publishedAt` | ရက်စွဲ၊ ဥပမာ `2026-10-18` |
| `likes` | Like အရေအတွက် |
| `comments` | Comment အရေအတွက် |
| `shares` | Share အရေအတွက် |
| `views` | View အရေအတွက် (ရှိလျှင်) |
| `tags` | keyword များ၊ comma ခွဲထားနိုင်သည် |

ကိန်းဂဏန်းမရှိပါက `0` ထည့်ပါ။ CSV ကို UTF-8 ဖြင့်သိမ်းပါ။ Export JSON ကိုလည်း ပြန်တင်သွင်းနိုင်သည်။

## Engagement အမှတ်

Dashboard တွင် စီရန်အသုံးပြုသည့် အမှတ်သည် `likes + comments × 2 + shares × 3` ဖြစ်သည်။ ဤသည် app အတွင်းသတ်မှတ်ထားသော ရိုးရှင်းသည့် အလေးချိန်ဖြစ်ပြီး platform တစ်ခုချင်းစီ၏ reach၊ impressions၊ follower အရေအတွက် သို့မဟုတ် viral ဖြစ်မှုကို အတည်ပြုသည့် ကိန်းမဟုတ်ပါ။ Platform မတူသည့်အချက်အလက်ကို နှိုင်းယှဉ်ရာတွင် သတိပြုပါ။

## GitHub တွင်သိမ်းပြီး GitHub Pages ဖြင့်ထုတ်ဝေခြင်း

1. GitHub တွင် repository အသစ်ဖန်တီးပါ။
2. `index.html`, `README.md`, `.gitignore` နှင့် လိုအပ်သည့် data ဖိုင်များကို repository root သို့တင်ပြီး commit လုပ်ပါ။
3. Repository ၏ **Settings → Pages** ကိုဖွင့်ပါ။
4. **Build and deployment** အောက်တွင် **Deploy from a branch** ကိုရွေးပါ။ Branch အဖြစ် `main`, folder အဖြစ် `/(root)` ကိုရွေးပြီး **Save** လုပ်ပါ။
5. Pages URL ကိုဖွင့်ပါ။ ပြောင်းလဲမှုအသစ်များသည် GitHub Pages deploy ပြီးနောက် ပေါ်လာမည်။

> Public repository တွင်တင်သည့် ဒေတာအားလုံးကို အများမြင်နိုင်သည်။ ကိုယ်ရေးကိုယ်တာ သို့မဟုတ် ခွင့်ပြုချက်မရှိသော ဒေတာကို commit မလုပ်ပါနှင့်။

## ကန့်သတ်ချက်များ

- Live platform feed/API ချိတ်ဆက်မှု၊ scheduled crawler နှင့် server-side storage မပါဝင်ပါ။
- Public post link တစ်ခုရှိခြင်းသည် engagement အရေအတွက် အတည်ပြုပြီးဖြစ်သည်ဟု မဆိုလိုပါ။
- Trend အရည်အသွေးသည် တင်သွင်းသောဒေတာ၏ ပြည့်စုံမှု၊ အချိန်ကာလနှင့် မှန်ကန်မှုအပေါ် မူတည်သည်။
- Browser tab ကိုပိတ်ပါက မတင်ပို့ထားသော session ဒေတာများ ပျောက်နိုင်သည်။

## ဖိုင်များ

- `index.html` — တစ်ဖိုင်တည်းပါ dashboard၊ CSS/JavaScript အားလုံး inline ပါဝင်သည်။
- `README.md` — setup၊ data schema နှင့် GitHub Pages လမ်းညွှန်။
- `.gitignore` — မလိုအပ်သော local ဖိုင်များကို Git မှဖယ်ထားရန်။
