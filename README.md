# בוט הפניקס: RAG שעונה רק מתוך האתר

בוט שעונה על שאלות לקוחות מתוך תוכן אתר הפניקס בלבד, עם מקור לכל תשובה, ואומר "זה לא כתוב באתר" כשאין מידע.

## ארכיטקטורה
- **`ingest/` (Python, רץ פעם אחת אצלך במחשב)**
  - `crawl.py`: סורק את האתר עם Playwright (BFS באותו דומיין, עומק לפי `MAX_DEPTH`). לפני ההמרה ל-Markdown מסיר תפריטים, כותרות, פוטר וסקריפטים, ומחלץ גם תוכן שנמצא רק בנתוני ה-Nuxt של הדף. כל עמוד נשמר עם כתובת ותאריך איסוף.
  - `crawl_docs.py`: מוריד את מסמכי ה-PDF שברשימה `documents.json` ומוציא מהם טקסט. מסמך סרוק או עם עברית הפוכה לא נכנס לאינדקס.
  - `build_index.py`: חיתוך לפי כותרות H1–H3 (סעיף ארוך מ-600 מילים מפוצל עם חפיפה של 80), כותרת העמוד והסעיף בראש כל קטע, הטמעות `gemini-embedding-001` (768 ממדים), והעלאה למסד הוקטורי ב-Supabase.
  - `eval.py`: מריץ את `questions.json` (50 שאלות: 32 שצריך לענות עליהן ו-18 שצריך לסרב להן, כולל ניסיונות prompt injection) מול ה-API, ומודד דיוק והמצאות.
- **`supabase/setup.sql`**: תוסף pgvector, טבלת `chunks`, אינדקסים (HNSW + GIN), RLS, ופונקציית החיפוש ההיברידי `match_chunks`.
- **`web/` (Next.js + TypeScript, רץ ב-Vercel)**
  - `lib/rag.ts`: הטמעת השאלה, חיפוש היברידי (וקטורי + מילות מפתח, מאוחדים ב-RRF) מ-Supabase עם 5 קטעים, וסף התאמה על דמיון הקוסינוס (`MIN_SIMILARITY`, ברירת מחדל 0.55): מתחתיו אין קריאה למודל. Gemini Flash עם הנחיה "ענה רק מהקטעים", ומעבר למודל הבא אם המודל עמוס. המודל מחזיר רק את מספרי הקטעים שבהם השתמש, והקישורים מוצמדים בקוד.
  - `app/api/chat/route.ts`: נקודת הקצה של הצ'אט. המפתחות נשארים בצד השרת.
  - `app/page.tsx`: ממשק צ'אט בעברית (RTL) עם היסטוריה, שאלות המשך, תג התאמה והצגת הקטעים שנמצאו.

## עברית / English
בכותרת יש כפתור החלפת שפה. במצב אנגלית הממשק עובר ל-LTR, השאלה מתורגמת לעברית רק לצורך האחזור (כי תוכן האתר בעברית), והתשובה נכתבת באנגלית מתוך אותם קטעים. קישור ישיר לאנגלית: `?lang=en`.
> במצב אנגלית יש קריאה נוספת אחת למודל לכל שאלה (התרגום), כך שהמכסה החינמית נגמרת מהר יותר.

## הפעלה
1. ב-Supabase: פרויקט חדש, SQL Editor, מדביקים את `supabase/setup.sql` ומריצים.
2. מהגדרות הפרויקט (API) מעתיקים את ה-URL ואת המפתח הסודי (service_role / secret).
```
cd ingest
pip install -r requirements.txt
playwright install chromium       # הדפדפן שהסורק משתמש בו
# יוצרים קובץ .env עם GEMINI_API_KEY, SUPABASE_URL, SUPABASE_SERVICE_KEY
python crawl.py                   # סריקה
python crawl_docs.py              # מסמכי PDF מהרשימה documents.json (לא חובה)
python build_index.py             # העלאה ל-Supabase

cd ../web
npm install
cp .env.example .env.local        # GEMINI_API_KEY, SUPABASE_URL, SUPABASE_SERVICE_KEY (ואופציונלי: CHAT_MODEL, MIN_SIMILARITY)
npm run dev                       # http://localhost:3000
```

## פריסה ל-Vercel
1. מעלים את התיקייה ל-GitHub (בלי קבצי `.env`).
2. ב-Vercel: Add New Project, בוחרים את הריפו, **Root Directory = `web`**.
3. תחת Environment Variables: `GEMINI_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`.
4. Deploy.

## מגבלות
- מכסות חינמיות של Gemini: בניית האינדקס מעלה קטע אחד כל 12 שניות, ואם הריצה נקטעה ממשיכים עם `python build_index.py --resume`.
- פרויקט Supabase חינמי נרדם אחרי שבוע ללא פעילות.
- חיפוש מילות המפתח הוא בהגדרת `simple` (בלי הטיות בעברית), ולכן מועיל בעיקר לשמות מוצרים, מספרים וביטויים מדויקים.
- נסרקה רק חלק מהאתר; מה שלא נסרק יקבל "לא כתוב באתר".
- הבוט לא נותן ייעוץ אישי ולא ניגש למידע לקוח.

## רענון
להריץ שוב `crawl.py`, `crawl_docs.py` ו-`build_index.py` (מוחק ומעלה מחדש את הטבלה). אין צורך בפריסה מחדש.
