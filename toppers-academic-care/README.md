# টপার্স একাডেমিক কেয়ার — ওয়েবসাইট

স্বর্ণঘোষ, রাজগঞ্জ, সদর, শরীয়তপুর। একটি হালকা, বাংলা ভাষার স্ট্যাটিক ওয়েবসাইট (HTML + CSS + JavaScript, কোনো বিল্ড টুল লাগে না)।

## ফোল্ডার কাঠামো

```
toppers-academic-care/
├── public/               ← ওয়েবসাইটের সব ফাইল (এটিই হোস্ট হয়)
│   ├── index.html        ← পুরো সাইট (লোগো ও ছবিসহ)
│   ├── robots.txt
│   └── _headers          ← নিরাপত্তা ও ক্যাশ হেডার (Cloudflare পড়ে)
├── wrangler.jsonc        ← Cloudflare Workers পদ্ধতির জন্য (ঐচ্ছিক)
├── .gitignore
└── README.md
```

## ধাপ ১: কম্পিউটারে Git প্রস্তুত করুন

1. Git ইনস্টল করুন: https://git-scm.com/downloads
2. একটি GitHub অ্যাকাউন্ট খুলুন (ফ্রি): https://github.com
3. GitHub-এ নতুন রিপোজিটরি বানান: https://github.com/new
   - নাম: `toppers-academic-care`
   - Public বা Private, দুটোই চলবে
   - "Add a README" টিক দেবেন না
4. এই ফোল্ডারে টার্মিনাল খুলে চালান (`<আপনার-ইউজারনেম>` বদলে নিন):

```bash
git init
git add .
git commit -m "প্রথম সংস্করণ"
git branch -M main
git remote add origin https://github.com/<আপনার-ইউজারনেম>/toppers-academic-care.git
git push -u origin main
```

টার্মিনাল ব্যবহার না করতে চাইলে GitHub-এর "uploading an existing file" অপশনে ফোল্ডারের ফাইলগুলো টেনে এনে আপলোড করা যায়।

## ধাপ ২: Cloudflare Pages-এ হোস্ট করুন (ফ্রি)

1. https://dash.cloudflare.com এ ফ্রি অ্যাকাউন্ট খুলুন।
2. **Workers & Pages** → **Create application** → **Pages** ট্যাব → **Import an existing Git repository**।
3. GitHub অ্যাকাউন্ট সংযুক্ত করুন এবং `toppers-academic-care` রিপোজিটরি বেছে **Begin setup** চাপুন।
4. সেটিংস দিন:

| ঘর | মান |
|---|---|
| Production branch | `main` |
| Framework preset | None |
| Build command | খালি রাখুন (অথবা `exit 0`) |
| Build output directory | `public` |

5. **Save and Deploy** চাপুন। কিছুক্ষণ পর `https://<প্রজেক্ট-নাম>.pages.dev` ঠিকানায় সাইট চালু হবে।

> Cloudflare নতুন প্রজেক্টের জন্য Workers Builds-ও সুপারিশ করে। সেটি বেছে নিলে ডিপ্লয় কমান্ড হবে `npx wrangler deploy` — এই কাজের জন্য `wrangler.jsonc` ফাইলটি আগে থেকেই তৈরি আছে। সাধারণ ব্যবহারে উপরের Pages পদ্ধতিই সহজ।

## ধাপ ৩: নিজস্ব ডোমেইন (ঐচ্ছিক)

Pages প্রজেক্টে **Custom domains** → **Set up a custom domain**। ডোমেইন Cloudflare-এ থাকলে সংযোগ স্বয়ংক্রিয়, অন্য জায়গায় থাকলে Cloudflare যে DNS রেকর্ড দেখাবে তা বসাতে হবে। ডোমেইন কিনতে খরচ লাগে; `.pages.dev` ঠিকানা সম্পূর্ণ ফ্রি।

ডোমেইন পেলে `public/robots.txt`-এর নিচে এই লাইন যোগ করুন এবং `sitemap.xml` বানিয়ে নিন:

```
Sitemap: https://আপনার-ডোমেইন/sitemap.xml
```

## ওয়েবসাইট আপডেট করার নিয়ম

1. `public/index.html` খুলে নিচের "কোথায় কী বদলাবেন" অংশ দেখে এডিট করুন।
2. টার্মিনালে:

```bash
git add .
git commit -m "নোটিশ যোগ করা হলো"
git push
```

3. পুশ করার ১–২ মিনিটের মধ্যে Cloudflare নিজে থেকে নতুন সংস্করণ চালু করে দেবে।

## কোথায় কী বদলাবেন (`index.html`-এর উপরের `<script>` অংশ)

| কী বদলাবেন | কোন অংশ |
|---|---|
| ঠিকানা, ইউটিউব/ফেসবুক/হোয়াটসঅ্যাপ লিংক, মানচিত্র | `SITE` |
| কোর্সের নাম, ফি, বিষয়, মেয়াদ, ওরিয়েন্টেশন | `COURSES` (অফলাইন ফি বদলালে অনলাইন ফি নিজে হিসাব হয়) |
| নোটিশ বোর্ড | `NOTICES` |
| ব্লগ লেখা | `POSTS` |
| ইউটিউব ভিডিও (শুধু ভিডিও আইডি) | `VIDEOS` |
| শিক্ষার্থীদের মতামত (অনুমতি নিয়ে) | `REVIEWS` |
| মিশন, ভিশন, পাঠদান পদ্ধতি | `ABOUT` |
| মেন্টরের নাম ও যোগ্যতা | `PROFILE` |
| ছোট ব্যাচ বার্তা | `BATCH` |
| ব্র্যান্ড রং | `<style>`-এর শুরুতে `:root` |

## এই সংস্করণের সীমা

- ফ্রি স্ট্যাটিক হোস্টিংয়ে সার্ভার বা ডাটাবেস নেই। তাই **ভর্তি ফরম ও যোগাযোগ ফরম হোয়াটসঅ্যাপে মেসেজ হিসেবে যায়**; লগইন, ড্যাশবোর্ড, অনলাইন পরীক্ষা, উপস্থিতি ও পেমেন্ট নেই।
- ভর্তির আবেদন শিক্ষার্থীর নিজের ব্রাউজারেও সংরক্ষিত হয়, কিন্তু আপনার কাছে পৌঁছায় শুধু হোয়াটসঅ্যাপের মাধ্যমে।
- লগইন ও অ্যাডমিন ড্যাশবোর্ড লাগলে পরের ধাপে Cloudflare-এর ফ্রি D1 ডাটাবেস ও Workers, অথবা Supabase/Firebase-এর ফ্রি প্ল্যান ব্যবহার করা যায়।

## সমস্যা হলে

- `pages.dev` ঠিকানায় ৪০৪ এলে নিশ্চিত করুন Build output directory `public` দেওয়া আছে এবং `public/index.html` ফাইলটি আছে।
- পরিবর্তন না দেখা গেলে ব্রাউজারে Ctrl+Shift+R চাপুন এবং Cloudflare-এ **Deployments** ট্যাবে ডিপ্লয় সফল হয়েছে কিনা দেখুন।
