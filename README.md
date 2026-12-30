<p align="center"><a href="https://github.com/FelixTchvertkin/Machtazit-2000/releases/latest"><img src="shots/banner.jpg" alt="מכת״זית 2000. כולם נרטבים, ובמקרה הכי גרוע רואים כוכבים." width="100%"></a></p>

<div dir="rtl" align="center">

**חמישה-עשר מחנות. משאית מים אחת. אפס נייטרליות: כולם נרטבים.**

### [⬇️ להורדת המשחק ל-Windows, בחינם](https://github.com/FelixTchvertkin/Machtazit-2000/releases/latest)

[🎮 או מ-itch.io](https://ftxdes.itch.io/machtazit-2000)

[מה זה](#מה-זה) · [רמות](#רמות-קושי) · [מקשים](#מקשים) · [התקנה](#התקנה) · [English](#english)

![סילון המים בלילה באיילון](shots/play.gif)

</div>

<div dir="rtl">

## מה זה

סימולטור מכתזית סאטירי באיילון. הקהל חוסם, הפיקוד לוחץ, ומישהו שכח להביא קפה. אתה צריך לפתוח את הציר, ובסוף עוד תצטרך להסביר את זה לוועדת חקירה.

- 🚿 **שבעה נוזלים.** מים, בואש, קצף, צבע, קפה קר, לימונענע ומרק עוף. כל אחד עושה למפגין משהו אחר.
- 🧠 **קהל שחושב בקבוצות.** לכל קהילה יש מנהיג. מזהים אותו לפי מה שהוא עושה, ואז עוצרים או מדברים.
- 🐎 **פיקוד על כוחות.** יס״מ, מג״ב, שוטרים ופרשים, עם תקציב משמרת שתמיד נגמר.
- 🏙️ **איילון של ממש.** מחלף השלום נבנה לפי נתוני מפה אמיתיים, ביום ובלילה, לשני הכיוונים.
- 🎭 **סאטירה שוויונית.** אף מחנה לא יוצא נקי. גם לא המשטרה.

| | |
|---|---|
| ![צהריים באיילון צפון](shots/day.jpg) | ![לילה ומדורות באיילון דרום](shots/night.jpg) |
| **צהריים, איילון צפון.** הקומבו עולה, החקירה גם | **לילה, איילון דרום.** יש מדורה, אין מנגל |
| ![זיהוי מנהיג בתוך הקהל](shots/leaders.jpg) | ![לוח הפיקוד](shots/command.jpg) |
| **מי פה המנכ״ל?** מחפשים מי מסמן לאחרים | **לוח הפיקוד.** פקודה לכל כוח |

## רמות קושי

| רמה | מול מי | מה משתנה |
|---|---|---|
| 🟢 קל | שמאלנים | הרבה זמן, בלי לחץ מהפיקוד |
| 🟡 בינוני | חרדים | פחות זמן, קצת לחץ |
| 🔴 קשה | ימנים | לחץ מלא, וגרעין קשה שתוקף שוטרים ואת המכת״זית |

ב**משחק חופשי** בוחרים הפגנה מתוך חמישה-עשר מחנות: קפלן, חרדים, בית״ר, טבעונים, מצעד הגאווה ועוד.

![בחירת רמה וכיוון](shots/levels.jpg)

## התקנה

1. מורידים את `Machtazit-2000-0.1.9R1-win64.zip` מ[דף הגרסה האחרונה](https://github.com/FelixTchvertkin/Machtazit-2000/releases/latest) (כ-465MB).
2. מחלצים את כל התיקייה ומפעילים את `Machtazit2000.exe`. אין התקנה.
3. Windows עשוי להציג "Windows protected your PC", כי הקובץ לא חתום דיגיטלית. אפשר להשוות קודם את הקובץ ל-SHA-256 שבדף הגרסה, ואז ללחוץ **More info** ו-**Run anyway**.

צריך Windows 10 או 11 של 64 ביט וכרטיס מסך שתומך ב-Vulkan. זו גרסה מוקדמת. את התפריטים אפשר להחליף לאנגלית בכפתור **English** בתפריט הראשי. אם המשחק איטי, מורידים איכות ב**הגדרות**.

## מקשים

| מקש | פעולה |
|---|---|
| WASD / רווח | נהיגה / דריפט |
| עכבר, לחצן שמאלי / ימני | כיוון וירי / זום |
| C או 1-4 | מצלמה: מרדף, מלמעלה, קבינה, תותח |
| Q / E או גלגלת | החלפת נוזל |
| F | כריזה |
| לחצן אמצעי או Tab | לוח פיקוד לכוחות |
| M | מפת השטח: צפיפות, קו החזית וקטעים. לחיצה על הכביש קובעת איפה הקו |
| B | מילוי מים: הכוחות מפנים דרך אחורה ומחזיקים את הקו עד שחוזרים |
| T / G / Y | קיצורים: יס"מ לפניי / מג"ב תוקף / פרשים |
| J | סירנה ומהבהבים |
| K / N / V | לעצור מנהיג / לדבר איתו / רחפן תצפית |
| H / R / Esc | צופר / חילוץ לכביש / הפסקה |


<details>
<summary><b>הכללים המלאים</b></summary>

- נגמרו המים? יוצאים מההפגנה, חוזרים לחפ"ק האחורי ועוצרים ליד המיכלית.
- לא יורים על צוותי מד"א, על פצועים או על עיתונאים שעומדים בצד. זו פסילה.
- **השטח**: הכביש מחולק לחמישה קטעים. קו התקיפה מחושב לפי צפיפות הקהל, רוחב הכביש ומאזן הכוחות. ברמה הקשה המפגינים תוקפים, והקו יכול לזוז גם אחורה.
- **פסילות**: שלוש, והמשמרת נגמרת. הישג או שלוש פעולות טובות מוחקים אחת. דהירה לתוך קהל פוסלת מיד.
- **פריצת קו ומעצרים**: שוטרים עוצרים את מי שתוקף ומפזרים את מי שלא זז. רק מסה גדולה וכועסת מול מעט שוטרים פורצת את הקו.
- **מנהיגים**: לכל קהילה יש מי שמארגן אותה. מזהים אותו לפי מה שהוא עושה: מסמן, ואנשים מסתובבים אליו. אפשר לעצור אותו, והקהילה מתפרקת ליחידים, או לדבר איתו. מעצר של האדם הלא נכון מרגיז את כולם.
- **מצב המכת״זית**: אבנים, צבע וריסוס פוגעים בשמשה, במצלמות ובצמיגים. מתקנים בתשלום בעמדת הטיפול שבחפ״ק.
- **תקציב משמרת**: 300 ₪ שאפשר לשים על תיקון, עתודה או מכת״זית שנייה, ועוד מה שחסכת. מה שלא נוצל לא נשמר.
- **חסימות**: מפגינים גוררים לכביש פחים, גדרות מפורקות ועמודי תמרורים. הם מאטים את המכתזית, והשוטרים מפנים אותם.
- **עיתונאים וסקרנים**: מי שעומד בצד מוגן. צלם שנכנס לתוך הקהל לקח סיכון, ומותר להרטיב אותו.
- **דירוג**: הציון בנוי מפתיחת הציר, מהירות, ניקיון כפיים, הכוחות שנשארו ואמון הקהל. הוא קובע את הכוכבים ואת התקציב לשדרוגים.

</details>

<details>
<summary><b>מה כל נוזל עושה</b></summary>

| נוזל | עוצמה | מה קורה למפגין |
|---|---|---|
| מים | בינונית | מתקפל ונופל. שוטף כל נוזל אחר |
| בואש | משביתה | מקיא והולך. הכתמים על הכביש מרחיקים את כל השאר, ומים שוטפים חלק מהם |
| קצף | הכי עדינה | מחליק, ואז נתקע כאיש שלג לכמה שניות |
| צבע כחול | בינונית | מתכווץ לדרדס שמח והולך לכפר |
| קפה קר | חזקה | רועד, ואז רץ הביתה כפול מהר |
| לימונענע | הכי חלשה | צומחת לו נענע, נרגע והולך בלי לחזור |
| מרק עוף | הכי חזקה | קניידל בתרדמת. מקרוב עלול להישלח למד"א |

סילון חזק מקרוב יכול לפצוע: המפגין יושב עם כוכבים מעל הראש, בלי דם, ומחכה לצוות מד"א. זה מוריד ניקוד ומעלה את החקירה.

</details>

<details>
<summary><b>רעיונות ומקורות למפת השטח</b></summary>

- מפות השפעה: [GameDev.net](https://www.gamedev.net/articles/programming/artificial-intelligence/the-core-mechanics-of-influence-mapping-r2799), [Game AI Pro 2, פרק 30](https://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter30_Modular_Tactical_Influence_Maps.pdf), וקו חזית מתוך מפה כזאת: [arXiv 2507.19193](https://arxiv.org/html/2507.19193v1).
- שטח בין שוטרים למפגינים: [RIOT: Civil Unrest](https://tvtropes.org/pmwiki/pmwiki.php/VideoGame/RiotCivilUnrest). קטעים שמחוברים לבסיס: [Company of Heroes 2](https://www.gamepressure.com/companyofheroes2/territory/ze516b).
- צפיפות קהל: [arXiv physics/0701203](https://arxiv.org/pdf/physics/0701203), [arXiv 1402.7011](https://arxiv.org/pdf/1402.7011).

</details>

## נתקלת בבאג? יש לך רעיון?

[פותחים כאן פנייה](https://github.com/FelixTchvertkin/Machtazit-2000/issues). אהבת? כוכב ⭐ למעלה עוזר לאנשים נוספים למצוא את המשחק.

</div>

## English

**Fifteen protest camps. One water-cannon truck. Zero neutrality: everybody gets wet.**

Machtazit 2000 is a satirical water-cannon simulator set on Tel Aviv's Ayalon highway. Nobody is spared the joke, police included, and the worst that happens is seeing stars.

- Seven liquids, from plain water to chicken soup, each with its own effect
- Crowds that think in groups, with leaders you have to identify by what they do, then arrest or talk to
- Command riot police, border police, officers and horses on a tight shift budget
- HaShalom interchange built from real map data, day and night, in both directions

**[Download for Windows](https://github.com/FelixTchvertkin/Machtazit-2000/releases/latest)** (also on [itch.io](https://ftxdes.itch.io/machtazit-2000)), extract the whole folder and run `Machtazit2000.exe`. Windows 10/11 64-bit and a Vulkan graphics card are required. The file is not code-signed, so Windows may show a warning: compare the SHA-256 on the release page first, then choose **More info** and **Run anyway**. This is an early version. Press **English** in the main menu for English menus; radio, signs and chants stay in Hebrew.

WASD drives, the mouse aims and fires, C changes the camera, Q/E or the wheel changes the liquid, the middle button opens the command board, K arrests and N talks to a leader, M opens the territory map, B sends you to refill, Esc pauses.

<div dir="rtl">

## קרדיטים ורישיונות

- זו יצירה סאטירית עצמאית. היא לא קשורה למשטרת ישראל, לשב״ס, למד״א, לרכבת ישראל, ליצרני הרכב או לגוף אחר, ולא אושרה על ידם. *An independent satire, not affiliated with or endorsed by the Israel Police, the Prison Service, Magen David Adom, Israel Railways, any car maker or anyone else.*
- נתוני מפה © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ברישיון ODbL. הנתונים מצורפים בתיקייה `map-data`.
- נבנה עם [Godot](https://godotengine.org/license/). הקרדיטים המלאים ב-[CREDITS.md](CREDITS.md), והרישיונות בתיקייה `licenses` שבתוך ה-zip.
- המשחק עצמו: כל הזכויות שמורות.

</div>
