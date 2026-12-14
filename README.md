# Kamaryar / کمریار (BackMate)

A daily routine of about ten minutes for an arched lower back, made for people who sit at a desk. 3D anatomy animations, a guided timer, progress and pain tracking, and calendar reminders, in Persian and English.

**Open it: https://realhood.github.io/kamaryar/**

> Educational only. **No physiotherapist has reviewed or approved this routine.** If you have pain shooting into a leg, numbness, weakness or any other warning sign listed on the page, see a professional first.

Your progress is stored in your own browser. There is no server. The page loads fonts and libraries from public CDNs, and YouTube when you open a video.

Run it locally with `python3 -m http.server` and open http://localhost:8000.

<div dir="rtl">

## فارسی

تمرین روزانه‌ی حدود ده دقیقه‌ای برای گودی کمر، مخصوص کسانی که زیاد پشت میز می‌نشینند: انیمیشن سه‌بعدی آناتومی، تایمر هدایت‌شده، ثبت پیشرفت و درد، و یادآور تقویم.

این برنامه فقط آموزشی است و **هیچ فیزیوتراپیستی آن را تأیید نکرده است.** اطلاعات تو فقط در مرورگر خودت ذخیره می‌شود.

</div>

## Credits and licence of the anatomy model

`body-lite.b64.txt`, `body-full.b64.txt` and `parts.json` come from:

- [Z-Anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy) (Gauthier Kervyn, Marcin Zielinski, Lluis Vinent, Kousaku Okubo)
- based on [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html), The Database Center for Life Science
- simplified version by [lebenegames/anatomy-yoga-model](https://github.com/lebenegames/anatomy-yoga-model) (commit a72a54b)

They are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes made here: the GLB files are base64-encoded as text, and the page attaches the model to joints, colours and animates it. These changes to the model are under the same licence.

The demonstration videos belong to their YouTube channels.
