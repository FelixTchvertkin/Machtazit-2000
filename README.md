# מכת״זית 2000

סאטירה על החברה הישראלית, מתוך משאית מים שלא אכפת לה מי עומד מולה. כולם נרטבים, אף אחד לא נפגע.

***Machtazit 2000**: a satirical water-cannon simulator on Tel Aviv's Ayalon highway. Everybody gets wet, nobody gets hurt. The game is in Hebrew. [English below](#english).*

![לילה באיילון](shots/night.jpg)

## הורדה

1. נכנסים ל-**Releases** בצד העמוד ומורידים את `Machtazit-2000-0.1.3-win64.zip` (כ-425MB).
2. מחלצים את כל התיקייה ומפעילים את `Machtazit2000.exe`. אין התקנה.
3. Windows עשוי להציג "Windows protected your PC", כי הקובץ לא חתום דיגיטלית. אפשר להשוות קודם את הקובץ ל-SHA-256 שבדף הגרסה, ואז ללחוץ **More info** ו-**Run anyway**.

צריך Windows 10 או 11 של 64 ביט וכרטיס מסך שתומך ב-Vulkan. זו גרסה מוקדמת. אם המשחק איטי, מורידים איכות ב**הגדרות**.

## רמות קושי

| רמה | מול מי | מה משתנה |
|---|---|---|
| קל | שמאלנים | הרבה זמן, בלי לחץ מהפיקוד |
| בינוני | חרדים | פחות זמן, קצת לחץ |
| קשה | ימנים | זמן רגיל, לחץ מלא, קהל עמיד יותר |

![בחירת רמה](shots/levels.jpg)

## כללים

- נגמרו המים? יוצאים מההפגנה, חוזרים לחפ"ק האחורי ועוצרים ליד המיכלית.
- לא יורים על עיתונאים, על צוותי מד"א או על פצועים. זו פסילה.

## מקשים

| מקש | פעולה |
|---|---|
| WASD / רווח | נהיגה / דריפט |
| עכבר, לחצן שמאלי / ימני | כיוון וירי / זום |
| C או 1-4 | מצלמה: מרדף, מלמעלה, קבינה, תותח |
| Q / E או גלגלת | החלפת נוזל |
| F | כריזה |
| לחצן אמצעי או Tab | לוח פיקוד לכוחות |
| T / G / Y | קיצורים: יס"מ לפניי / מג"ב תוקף / פרשים |
| H / R / Esc | צופר / חילוץ לכביש / הפסקה |

![צהריים באיילון](shots/day.jpg)

## English

Download the zip from **Releases**, extract the whole folder and run `Machtazit2000.exe`. Windows 10/11 64-bit and a Vulkan graphics card are required. The file is not code-signed, so Windows may show a warning: compare the SHA-256 on the release page first, then choose **More info** and **Run anyway**. This is an early version and the interface is in Hebrew.

WASD drives, the mouse aims and fires, C changes the camera, Q/E or the wheel changes the liquid, the middle button opens the command board, Esc pauses.

## קרדיטים ורישיונות

- זו יצירה סאטירית עצמאית. היא לא קשורה למשטרת ישראל או לגוף אחר, ולא אושרה על ידם. *An independent satire, not affiliated with or endorsed by the Israel Police or anyone else.*
- נתוני מפה © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ברישיון ODbL. הנתונים מצורפים בתיקייה `map-data`.
- נבנה עם [Godot](https://godotengine.org/license/). הקרדיטים המלאים ב-[CREDITS.md](CREDITS.md), והרישיונות בתיקייה `licenses` שבתוך ה-zip.
- המשחק עצמו: כל הזכויות שמורות.
