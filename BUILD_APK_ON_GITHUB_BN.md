# APK তৈরি করার সহজ পদ্ধতি (বাংলা)

**এই ZIP-এ এখনো APK নেই।** এখানে Flutter/Android SDK নেই, তাই নিজে build চালানো সম্ভব হয়নি। APK build করার জন্য GitHub Actions workflow যোগ করা হয়েছে।

1. ZIP extract করুন।
2. GitHub-এ নতুন repository বানিয়ে এই ফোল্ডারের সব ফাইল upload করুন (main branch)।
3. Repository-এর **Actions** ট্যাবে যান।
4. **Build Android APK** workflow নির্বাচন করে **Run workflow** চাপুন (অথবা main-এ push করলে নিজে চালু হবে)।
5. Build সফল হলে workflow run খুলুন এবং **Artifacts** থেকে `hanjala-enterprise-release-apk` ডাউনলোড করুন।
6. Artifact ZIP extract করে `.apk` ফাইল Android ফোনে ইনস্টল করুন।

Build ব্যর্থ হলে Actions-এর error log দেখে source/dependency সংশোধন করতে হবে। সফল build ও বাস্তব ফোনে পরীক্ষা না হওয়া পর্যন্ত দোকানের আসল হিসাবের একমাত্র কপি হিসেবে ব্যবহার করবেন না।
