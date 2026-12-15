HA-MEEM FACTORY SALARY MASTER – Android-উপযোগী অফলাইন Worker Payroll App

সেটআপ:
- Worker-only payroll management
- Unlimited worker list (device storage অনুযায়ী)
- Government Grade এবং Company Structure
- Grade-wise Basic ও OT settings
- Monthly attendance, OT, bonus, allowance, night bill ও deduction
- Salary calculation ও monthly sheet
- CSV (Excel-compatible) export, print, JSON backup/restore
- Green + White theme
- Local browser storage; PWA offline cache

চালু করার নিয়ম:
1. এই ফোল্ডারটি HTTPS hosting-এ deploy করুন।
2. Android Chrome-এ https://<your-host>/factory-salary-master/ খুলুন।
3. Chrome menu থেকে Install app / Add to Home screen চাপুন।

গুরুত্বপূর্ণ:
- এটি PWA source; signed APK নয়। APK বানাতে Android Studio-তে Trusted Web Activity বা WebView wrapper প্রয়োজন।
- সরকারি গ্রেডের Basic এবং OT rate Settings-এ যাচাইকৃতভাবে বসাতে হবে। অ্যাপ নিজে সরকারি হার অনুমান করে না।
- OT default formula Basic / 208 × 2; প্রতিষ্ঠানের অনুমোদিত নিয়ম ভিন্ন হলে সেটিংস/কোড সংশোধন করুন।
- ডেটা এই ফোন/ব্রাউজারের local storage-এ থাকে। নিয়মিত Backup নিন।
