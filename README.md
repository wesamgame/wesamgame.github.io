# الموسوعة الإلكترونية — MOSGAME

صفحة جلبريك وجولدهن لأجهزة بلايستيشن ٤ بواجهة عربية وخلفية ألعاب سوداء وصفراء. لا تتضمن الصفحة أقسام بيع أو تسويق.

## ملفات التشغيل

حُفظت ملفات المحركات وجولدهن الأصلية دون تعديل: **89 ملفًا من نوع JS وBIN وELF** من [Hazzaz Store](https://github.com/HazzazStore/hazzazstore.github.io)، الإصدار المرجعي `0ab33a34c6f28a769c433029c131dc55b4baee58`.

جولدهن: `v2.4b18.12`. تفاصيل المصدر وإشعاراته في [توثيق المصدر](docs/UPSTREAM.md).

## النشر

موقع ساكن جاهز للنشر من فرع `main` ومجلد الجذر `/`. جميع الملفات والصور محلية، والروابط نسبية لتناسب GitHub Pages. صفحات التخزين تستخدم Application Cache الأصلي لجهاز بلايستيشن ٤.

تشغيل الجلبريك والتخزين دون اتصال يتطلبان جهاز بلايستيشن ٤ فعليًا بإصدار مدعوم، ولم يُختبرا على جهاز فعلي في هذه الجلسة.

## التصميم

أُنشئت خلفية الألعاب خصيصًا لهذه الواجهة بالاستعانة بتوليد الصور، بألوان سوداء وصفراء وصور ألعاب مختلفة عن المرجع. الاسم العربي وزر التشغيل ورسائل الحالة نصوص فعلية في HTML.

## المحل

الموسوعة الإلكترونية — 0926590450  
طرابلس، شارع الكندي أمام فندق السفير.


## Afterglow Web — 2026-11-04

Added isolated Afterglow support for PS4 14.00 while preserving the existing yellow Arabic design and all previous runtime files. See [integration details](docs/AFTERGLOW.md).

## PS4 14.02 and automatic GoldHEN — 2026-11-14

The host automatically detects the firmware, saves its offline files on the first visit, then starts GoldHEN without install or launch clicks. Earlier firmware keeps its existing engine and payload bytes. Each firmware cache group has an independent revision marker. Downloads and updates finish before an engine is loaded; a cache error stops the attempt and displays a retry control.

PS4 14.02 uses the isolated `webkitty/` route, pinned to ArabPixel/WebKitty commit `8c8ee71bc7622dcb80713889029d6a16c8a269ab`, with its unmodified six engine modules and GoldHEN v2.4b18.14. See `webkitty/UPSTREAM.json`, source headers and licenses. No runtime assets are fetched from another shop's site. The existing shop artwork, colors, contact information and older firmware routes are preserved.

Open the main site URL online for the first save. If Application Cache is unavailable, the host can run online without claiming offline support. Completed/restored 14.xx attempts wait for a fresh visit to the main URL before another attempt. Physical PS4 execution has not been tested in this development environment.

Verification: `node tools/verify-host.mjs`.

## Offline resume correction — 2026-11-14

A failed online manifest check now resumes the existing complete cache when Application Cache returns to IDLE or has an update ready. UNCACHED, incomplete and OBSOLETE states still stop instead of reporting a successful save. Existing firmware cache markers are retained; a failed update does not advance their revision. The exact 14.00 execution URL, including its query string, is explicitly cached so offline navigation does not depend on a previous online execution having saved it as an implicit master entry. Regression checks cover these offline states; physical PS4 offline execution remains unverified here.
