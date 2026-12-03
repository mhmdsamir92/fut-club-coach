# ⚽ FUT Club Coach

An AI coach for your **EA SPORTS FC Ultimate Team** club, packaged as a [Claude](https://claude.ai) skill.

It reads your club, analyses every option, and tells you exactly what to do next: who to play, which SBC to complete, who to evolve, and who to sell.

> **[⬇️ Download the skill](https://github.com/mhmdsamir92/fut-club-coach/raw/main/fut-club-coach-starter.zip)**

[العربية ⬇️](#-بالعربي)

---

## What is FUT?

Ultimate Team (FUT) is a mode in EA SPORTS FC where you build your own team from real players and play with it online.

## What the coach does

| | |
|---|---|
| 🗂️ **Club workbook** | Builds one spreadsheet that holds your whole club, your plans and your to-do list |
| 🔄 **Club sync** | Reads your club from FUTBIN or FUT.GG after you import it there |
| 🧠 **Target squad** | Finds your best possible XI, using the rating of each player in his exact role and slot, with the right chemistry style |
| 🗺️ **Formation search** | Compares the best squad for every formation at different budgets, so you see what extra coins really buy |
| 🧩 **SBCs** | Plans which cards go into each SBC (untradeable first, never your valuable cards), and which ones to keep |
| 🛒 **Smart buying** | Checks a card's price history and live upgrade chances before you buy, and suggests a bid price |
| 📈 **Evolutions** | Tells you which evos are really worth it for your squad |
| 🎯 **Objectives & rewards** | Tracks objectives, Season Pass rewards, token stores and the Gallery |
| 💰 **Trading** | Lists cards you can sell and the price to sell them at |
| ✅ **Daily to-do list** | Gives you a clear, prioritised list of actions with deadlines |
| ⚡ **Live plan** | Pick another squad and the SBC plan, to-do list and notes follow it by themselves |

Every recommendation comes with a link that proves the rating, so you can check it yourself.

## Install

1. [Download `fut-club-coach-starter.zip`](https://github.com/mhmdsamir92/fut-club-coach/raw/main/fut-club-coach-starter.zip).
2. In Claude, open **Settings → Skills** and choose **Upload skill**.
3. Select the ZIP file and turn the skill on.

## Before you start

- **Claude in Chrome**, signed in to [FUTBIN](https://www.futbin.com) and/or [FUT.GG](https://www.fut.gg).
- **Google Sheets** connected in Claude (or let Claude build the workbook as a Claude Sheet).
- Your club imported on FUTBIN (**Import my club**) or FUT.GG (**Sync Club**).

## First use

Just say:

```
Set up my FUT club coach
```

The coach asks a few quick questions (platform, goals, formation and preferences, coins and tokens), builds your workbook, syncs your club and gives you your first to-do list.

After opening packs, import your club again on FUTBIN or FUT.GG and tell the coach `sync`.

## Fair play

- The coach **never** touches the EA Web App or Companion App. You make every move in the game yourself.
- It only reads public pages from FUTBIN and FUT.GG, slowly, one page at a time.
- It never asks for or types your passwords.

## Season updates

Written for **FC 27**. For a new game, update the year in the site links and re-check the rules marked *"check each season"* inside `SKILL.md`.

---

## 🇪🇬 بالعربي

**FUT Club Coach** مدرب بالذكاء الاصطناعي لناديك في Ultimate Team، شغال كـ skill على Claude.

بيقرا ناديك، ويحلل كل الاختيارات، ويقولك تعمل إيه بالظبط: تلعب بمين، تعمل أنهي تحدي، تطوّر مين، وتبيع مين.

### يعني إيه FUT؟

ده مود Ultimate Team في لعبة EA SPORTS FC، بتبني فيه فريقك من لاعيبة حقيقيين وتلعب بيه أونلاين.

### المدرب بيعمل إيه؟

- 🗂️ **ملف واحد لناديك:** شيت فيه ناديك كله وخططك وقايمة المهام.
- 🔄 **مزامنة النادي:** بيقرا ناديك من FUTBIN أو FUT.GG.
- 🧠 **التشكيلة المثالية:** بيختار أحسن تشكيلة حسب تقييم كل لاعب في مركزه ودوره بالظبط، ومعاه الـ chemistry style المناسب.
- 🗺️ **مقارنة الخطط:** بيقارن أحسن تشكيلة لكل خطة بميزانيات مختلفة، عشان تعرف الكوينز الزيادة هتجيبلك إيه فعلًا.
- 🧩 **التحديات (SBCs):** بيحدد أنهي كروت تدخل في كل تحدي (الكروت اللي مبتتباعش الأول، وعمره ما يحط كروتك الغالية)، وأنهي تحتفظ بيها.
- 🛒 **الشرا الذكي:** قبل ما تشتري، بيبص على تاريخ سعر الكارت وفرصة إنه يتطور، ويقولك تعمل bid بكام.
- 📈 **التطويرات (Evos):** بيقولك أنهي تطوير يستاهل فعلًا.
- 🎯 **المهام والمكافآت:** بيتابع الـ Objectives والـ Season Pass ومتاجر التوكنز.
- 💰 **البيع والشرا:** بيطلعلك الكروت اللي ممكن تبيعها وبكام.
- ✅ **قايمة مهام يومية:** خطوات واضحة ومرتبة بمواعيدها.
- ⚡ **خطة بتتحدث لوحدها:** لما تختار تشكيلة تانية، خطة التحديات وقايمة المهام والملاحظات بتتغير معاها لوحدها.

وكل ترشيح معاه لينك يثبت التقييم، عشان تتأكد بنفسك.

### التسطيب

1. [نزّل ملف `fut-club-coach-starter.zip`](https://github.com/mhmdsamir92/fut-club-coach/raw/main/fut-club-coach-starter.zip).
2. في Claude افتح **Settings → Skills** واختار **Upload skill**.
3. ارفع الملف وفعّل الـ skill.

### محتاج إيه قبل ما تبدأ؟

- **Claude in Chrome** وتكون عامل تسجيل دخول على FUTBIN أو FUT.GG.
- **Google Sheets** متوصل بـ Claude (أو سيب Claude يعمل الشيت بنفسه).
- ناديك متعمله Import على FUTBIN أو Sync على FUT.GG.

### أول استخدام

قول بس:

```
Set up my FUT club coach
```

المدرب هيسألك كام سؤال سريع، ويجهز الشيت، ويزامن ناديك، ويديك أول قايمة مهام.
وبعد ما تفتح باكات، اعمل Import تاني وقوله `sync`.

### اللعب النضيف

- المدرب **عمره ما** بيلمس الـ Web App أو الـ Companion App. إنت اللي بتعمل كل حاجة في اللعبة بنفسك.
- بيقرا بس من FUTBIN و FUT.GG، بالراحة، صفحة صفحة.
- عمره ما بيطلب أو يكتب الباسورد بتاعك.

---

## Disclaimer

This is a personal fan project. It is not affiliated with or endorsed by EA SPORTS, FUTBIN, FUT.GG or Anthropic. All trademarks belong to their owners.

## License

[MIT](LICENSE) © Mohamed Samir
