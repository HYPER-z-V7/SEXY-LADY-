# RIHAN GLORY V3 — Render deployment (বাংলা)

## এই সংস্করণে কী ঠিক করা হয়েছে
- Render build failure-এর dependency conflict ঠিক করতে `blackboxprotobuf` বাদ দেওয়া হয়েছে (প্রজেক্টের Python source-এ এটি import করা হয় না)।
- `protobuf==7.35.1` pin করা হয়েছে, কারণ bundled generated `*_pb2.py` files runtime version 7.35.1 validate করে।
- `protobuf-decoder==0.4.0` pin করা হয়েছে; `app.py`-তে ব্যবহৃত `Parser` API বজায় আছে।
- Original application source, templates, assets এবং feature files অপরিবর্তিত রাখা হয়েছে।

## GitHub-এ আপলোড
1. এই ZIP Extract করুন।
2. Extract করা সব ফাইল GitHub repository-র root-এ upload করুন।
3. `render.yaml` root directory-তে আছে কি না নিশ্চিত করুন।
4. GitHub-এ commit করুন।
5. Render Dashboard → Blueprint → আপনার Blueprint → Manual Sync করুন।
6. Service deploy হলে Logs-এ `Build successful` এবং `RIHAN ... Web Server Online` দেখুন।

## Render environment
- Runtime: Python
- Build command: `pip install --upgrade pip && pip install -r requirements.txt`
- Start command: `python app.py`
- Health check: `/api/ping`
- `PORT` Render থেকে স্বয়ংক্রিয়ভাবে পাওয়া যায়; app সেটি ব্যবহার করে।
- `ADMIN_PASSWORD` Render Blueprint-এ generate করা হয়। Deploy-এর পরে Render → Service → Environment-এ গিয়ে generated value দেখুন এবং নিরাপদে সংরক্ষণ করুন।

## গুরুত্বপূর্ণ
- Free Web Service নিষ্ক্রিয় থাকলে sleep করতে পারে এবং local filesystem স্থায়ী নয়। JSON-ভিত্তিক user/account data restart বা redeploy-এ হারাতে পারে। স্থায়ী data দরকার হলে persistent database/storage যোগ করতে হবে।
- কোনো game account password, token বা secret GitHub-এ commit করবেন না। Repository private রাখুন।
- এই প্যাকেজ dependency resolver-এর দৃশ্যমান conflict ঠিক করে; Render deploy-এর পর runtime/API errors থাকলে নতুন Logs দেখে আলাদা করে ঠিক করতে হবে।
