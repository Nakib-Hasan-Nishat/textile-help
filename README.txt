Textile Help - ইনস্টল যোগ্য ওয়েব অ্যাপ (PWA)

ফাইল কাঠামো (সবগুলো মূল স্তরে আপলোড করুন):
- index.html              : অ্যাপ (আপডেটেড SW রেজিস্ট্রেশন ও ইনস্টল প্রম্পট)
- manifest.json           : ইনস্টলের তথ্য (id, start_url, scope, নাম, রং, আইকন)
- sw.js                   : অফলাইন ক্যাশ (সংস্করণ: textile-app-v6)
- icons/icon-192.png      : ১৯২x১৯২ অ্যাপ আইকন
- icons/icon-512.png      : ৫১২x৫১২ অ্যাপ আইকন
- icons/apple-touch-icon.png : ১৮০x১৮০ iOS আইকন

ডেপ্লয়:
1. GitHub রিপোজিটরির মূল পাতায় ফাইল ও icons ফোল্ডারটি আপলোড করুন।
2. Vercel ডেপ্লয় শেষ হলে https://textile-orcin-ten.vercel.app/manifest.json খুলে যাচাই করুন।
3. ফোনে Chrome-এ খুলুন, শিরোনামের পাশে "⬇ Install App" বা "⬇ Download App" বোতাম চাপুন।

কোড বদলালে sw.js-এর CACHE নাম বাড়িয়ে দিন (যেমন textile-app-v7)।
