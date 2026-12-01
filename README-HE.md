# nextIL Admin Panel

פאנל ניהול Discord עם התחברות OAuth2, בדיקת רול OWNER בצד השרת, Kick/Ban, אזהרות, רמות פנימיות, ניהול רולים, מצב תחזוקה ויומן פעולות.

## מה כבר הוגדר
- Server ID: `1574697806696943708`
- Owner Role ID: `1574778557740224684`
- הטוקן אינו כלול בפרויקט. יש להזין אותו רק בסודות של סביבת ההרצה.

## חשוב לפני הפעלה
1. אין להעלות או לשלוח Bot Token בצ'אט, בקוד frontend או ב-GitHub.
2. ב-Discord Developer Portal יש להפעיל את **Server Members Intent** תחת Bot > Privileged Gateway Intents.
3. להזמין את הבוט לשרת עם ההרשאות הנדרשות: View Channels, Kick Members, Ban Members, Manage Roles, Manage Channels, Read Message History. תפקיד הבוט צריך להיות מעל הרולים שאותם הוא מנהל.
4. ב-OAuth2 להוסיף Redirect URL מדויק: `https://YOUR-DOMAIN/auth/callback`.
5. להגדיר את משתני הסביבה לפי `.env.example`. `BASE_URL` חייב להיות הדומיין הציבורי עם https בפריסה.
6. להשתמש באחסון דיסק מתמשך עבור `data/nextil.sqlite` ולגבות אותו. לא כל שירות אירוח מספק דיסק מתמשך.

## הרצה מקומית
דרוש Node.js 20 ומעלה.

```bash
npm install
cp .env.example .env
# לערוך .env עם הערכים הסודיים
mkdir -p data
npm start
```

לפתוח `http://localhost:3000`.

## משתני סביבה
- `DISCORD_BOT_TOKEN` — טוקן הבוט, סודי.
- `DISCORD_CLIENT_ID` — Application ID.
- `DISCORD_CLIENT_SECRET` — OAuth2 Client Secret, סודי.
- `DISCORD_GUILD_ID` — מוגדר מראש לשרת nextIL.
- `OWNER_ROLE_ID` — מוגדר מראש לרול OWNER.
- `SESSION_SECRET` — מחרוזת אקראית ארוכה.
- `BASE_URL` — כתובת האתר, כולל פרוטוקול.
- `PORT` — אופציונלי.

## מגבלות/הערות
- מערכת הרמות והאזהרות נשמרת במסד הנתונים של הפאנל. היא לא מסנכרנת אוטומטית XP או אזהרות של בוטים אחרים.
- מצב תחזוקה שומר את הרשאות @everyone הקיימות ומשחזר אותן בעת פתיחה. בדוק קודם את הרשאות הבוט ונסה בשרת בדיקה.
- ניהול רול OWNER חסום בכוונה דרך הפאנל.
- לפריסה ציבורית אמיתית מומלץ להחליף את session MemoryStore באחסון sessions מתמשך, להוסיף CSRF protection, HTTPS, גיבויים וניטור.
