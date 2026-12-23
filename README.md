# TomarShop (tomarshop.xyz)

Static shop site, hosted free on GitHub Pages with custom domain `tomarshop.xyz`.

## পণ্য যোগ/বদল (owner)
1. সাইটের `/admin.html` খুলুন, পণ্য যোগ/মুছুন।
2. "products.json ডাউনলোড" চাপুন।
3. এই repo-তে `products.json` replace করে commit করুন — ১-২ মিনিটে লাইভ।

অথবা সরাসরি `products.json` edit করুন:
```json
{"products":[{"title":"পণ্যের নাম","category":"গ্যাজেট","price":499,"oldPrice":999,"image":"https://...","link":"https://..."}]}
```
Categories: ছেলেদের ফ্যাশন, মেয়েদের ফ্যাশন, বাচ্চাদের পণ্য, হোম ও লিভিং, রান্নাঘর, বিউটি, ইলেকট্রনিক্স, গ্যাজেট, মুদি ও নিত্যপ্রয়োজনীয়

## DNS (NamesLink)
Apex `tomarshop.xyz` → GitHub Pages A records; `www` → CNAME `mehedi7875.github.io`.
