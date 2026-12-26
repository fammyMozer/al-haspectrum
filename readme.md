<div dir="rtl">

# על הספקטרום

משחק ניחושים לחברים, בטלפון: https://fammymozer.github.io/al-haspectrum/

- `index.html` - האפליקציה כולה.
- `cards.json` - כרטיסי הבסיס. `a` הוא הקצה של 1, ו-`b` הוא הקצה של 10.
- `database.rules.json` - חוקי האבטחה. אחרי כל שינוי בהם צריך להדביק אותם ב-Firebase, בלשונית Rules של Realtime Database, וללחוץ Publish.
- `version.json` - אחרי כל עדכון של `index.html`, לשנות כאן ובקבוע `APP_VERSION` לאותו ערך חדש. כך השחקנים מקבלים הודעה על גרסה חדשה.

</div>
