# Telegram Keyword Auto-Reply Bot

> A Telegram bot that watches group and private messages and replies automatically when a configured keyword appears. Admins manage rules from inside Telegram with /addrule, /delrule and /rules, protected by an admin ID list and a cooldown between replies.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/telegram-autoreply-bot) · [⬇️ Download / تحميل](https://github.com/lnmx7/telegram-autoreply-bot/archive/refs/heads/main.zip)

**Version:** 1.0.0  
**Language:** JavaScript  
`Telegram` `Bot` `JavaScript` `Node.js` `grammY` `Auto Reply` `Moderation`

## 🚀 Setup
1. From Telegram, talk to @BotFather, send /newbot and copy the token
2. Download the project and extract it, then install Node.js 18 or newer
3. Copy `.env.example` to `.env` and set BOT_TOKEN and ADMIN_IDS (your Telegram account ID)
4. In groups, send /setprivacy to @BotFather and choose Disable so the bot can read all messages
5. Install the packages with the {{Install packages command}}, then start the bot with the {{Run command}}
6. From an admin account, use `/addrule keyword | reply` to add a rule and `/delrule keyword` to delete one

```bash
# Install packages command
npm install
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. من تلجرام كلم @BotFather واكتب /newbot، وانسخ التوكن
2. نزّل المشروع وفك الضغط عنه، ثم ثبّت Node.js 18 أو أحدث
3. انسخ `.env.example` إلى `.env` وضع BOT_TOKEN و ADMIN_IDS (معرّف حسابك في تلجرام)
4. في المجموعات أرسل /setprivacy إلى @BotFather واختر Disable حتى يقرأ البوت كل الرسائل
5. ثبّت الحزم عن طريق {{أمر تثبيت الحزم}} ثم شغّل {{أمر التشغيل}}
6. من حساب الإدارة استخدم `/addrule كلمة | الرد` لإضافة قاعدة، و`/delrule كلمة` للحذف

## 📝 بالعربي

**بوت تلجرام للرد التلقائي بالكلمات**

بوت تلجرام يراقب الرسائل في المجموعات والخاص، ويرد تلقائياً عند ورود كلمة مفتاحية محددة. الإدارة تضيف وتحذف القواعد من داخل تلجرام بأوامر /addrule و/delrule و/rules، ومحمي بقائمة معرّفات للإدارة وبمهلة بين الردود لمنع الإزعاج.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/telegram-autoreply-bot/releases)
