# INDIAN UPVC & GLASS — Billing App (Sale • Quotation • Purchase • Sizer)

Ye poora app ek hi `index.html` mein hai. **Internet ki zaroorat nahi** — CSS, icons, PDF/Image banane ka code sab andar hai.

## Is folder mein kya hai
| File / Folder | Kaam |
|---|---|
| `index.html` | Poora app (Sale, Quotation, Purchase, UPVC Calculator, Aluminium Sizer, Item Catalog, A4 PDF/Image share) |
| `manifest.json` | App ka naam, rang, icons (phone par "Install app" ke liye) |
| `sw.js` | Offline cache (service worker) |
| `icons/` | App icons (PNG), maskable icons, favicon, apple icon, logo |
| `assets/` | APK ke icon + splash banane ke liye 1024px images |
| `data/empty-backup.json` | Khaali backup ka namuna (Restore ka format dekhne ke liye) |
| `package.json`, `capacitor.config.json`, `scripts/` | Android APK banane ke liye (Capacitor) |
| `.github/workflows/build-apk.yml` | GitHub par bina PC ke APK banane ka workflow |

## 1) Sabse aasan: seedha chalayein
`index.html` ko phone/PC ke browser (Chrome) mein kholein. Bas.

## 2) Phone par app ki tarah install (PWA) — recommended
1. Folder ko kisi free HTTPS hosting par daalein: **Netlify Drop** (app.netlify.com/drop — folder drag karein) ya **GitHub Pages**.
2. Phone ke Chrome mein link kholein → menu → **"Install app" / "Add to Home screen"**.
3. Ab ye icon ke saath app ki tarah khulega, offline bhi chalega.

> HTTPS par chalne se PDF/Image **Share** (WhatsApp, Gmail...) phone ki share sheet se seedha hota hai.
> `file://` ya http par share sheet nahi aati — tab file download hoti hai aur modal mein link bhi dikhta hai.

## 3) APK banana
### Raasta A — PWABuilder (sabse aasan, PC ki zaroorat nahi)
1. Upar (2) ke hisaab se app HTTPS par host karein.
2. https://www.pwabuilder.com par link daalein → **Package for stores → Android** → APK/AAB download.
(Ye Chrome engine par chalta hai, isliye PDF/Image share aur download bilkul browser jaise kaam karte hain.)

### Raasta B — GitHub se APK (bina Android Studio)
1. Is poore folder ko ek naye GitHub repository mein upload karein.
2. Repository → **Actions → Build Android APK → Run workflow**.
3. 5-10 minute baad **Artifacts → IUG-Billing-debug-apk** download karein, phone mein install karein.
*(Ye workflow yahan test nahi ho saka — pehli baar error aaye to log bhej dein.)*

### Raasta C — Apne PC par (Node 18+ aur Android Studio chahiye)
```
npm install
npm run android:add      # android project + icons + plugins
npm run android:open     # Android Studio khulega → Build → Build APK
```
Baad mein `index.html` badalne par: `npm run android:sync`.

APK ke andar PDF/Image **Share** → Android share sheet; **Download** → Documents folder
(agar Android permission na de to apne aap share sheet khul jati hai — wahan se "Save to Drive/Files" chunein).

> Koi bhi "website to APK" converter jo sirf WebView banata hai, usme blob download kaam nahi karta — upar ke 3 raaste use karein.


## Bill banate waqt shortcuts
* **Party / Customer book:** "Parties" button se party jodein/edit karein. Bill save karte hi party apne aap judti hai. Naam ya phone likhte hi purani party ka phone/address bhar jata hai. Har party ke saamne bills aur baaki raqam dikhti hai.
* **Code se item:** Item ke "Code" box mein code likhte hi (jaise 21419, FUx062, GL-001) naam, category, unit, kg/m aur yaad rakha hua rate apne aap aa jata hai.
* **2 akshar se item:** Category chun kar (jaise Glass) naam ke koi bhi 2 akshar likhein — matching items ki list aati hai; tap ya Enter se line mein lag jata hai. Category na chuni ho to saare catalog mein dhundhta hai.
* **Category & Rates (bina GST):** Form ke "Rates" button se har category ka **Kharid** aur **Bikri** rate ek baar daalein. Item chunte hi rate apne aap lag jata hai:
  * **UPVC:** rate ₹/kg mein daalein → poore **bag** ka rate = kg/bag × ₹/kg apne aap (preview table bhi hai).
  * **Aluminium:** ₹/kg, bina GST (GST bill ke GST box se judta hai).
  * **Glass:** ₹/sq.m — aapke invoices (Shree Padmavati 2649 / 2650) ke jaise likhe kharid rate pehle se bhare hain (jaise 5MM CLEAR MODI ₹487.29, 12MM CLEAR ₹1144.07). Sale bill mein ye "Kharid ₹" ban kar bachat nikalte hain.
  * **Units:** Sq.ft, Sq.m, Running ft (Rft), Kg, Bag — unit badalte hi rate badal jata hai (sq.m ↔ sq.ft, kg ↔ rft). Size + pcs likhne par qty apne aap banti hai ("Auto qty" tick).
  * **Category edit:** Naam badalna (purane bills mein bhi badalta hai), unit / rate badalna, nayi category jodna ya hatana. Catalog se jude 4 (Glass, UPVC Profile, Aluminium Profile, Tube) ka sirf naam badal sakte hain.
* **UPVC Calculator mein naye types:** Casement 1-Leaf, Casement 2-Leaf (T-mullion ke saath), Fixed (Fixing) window, Ventilation (Glass) aur Ventilation (Louvre) — Fenstech catalogue ke profile (FUx001G, FUx002, FUx004, FUx008, FUx001S, FUx009, FUx018, FUx019) aur kg/m ke saath. Cutting size aur rate dono milte hain, aur "Bill mein daalein" se part-wise lines (code ke saath) ya poori window ki line ban jati hai. Inki cutting deductions (sash = frame − 60 mm, glass = sash − 76 mm, wagairah) thumb-rule hain — "Rates & Settings" mein apni fabrication ke hisaab se badlein aur pehle ek sample se check karein.
* **Party book mein Lena / Dena:** "Parties" kholne par upar **Customers se LENA baaki** aur **Suppliers ko DENA baaki** (kul bikri/kharid, mila/diya ke saath). Har party ke saamne uska lena ya dena. **Hisaab** dabane par us party ke saare bills, baaki raqam aur payment history. **Payment LO** (customer se) / **Payment DO** (supplier ko) se raqam daalein — wo purane bill se shuru hokar apne aap bills mein lag jati hai (ya ek khaas bill chunein). Har bill ke saamne **Bill Kit** button se uski kist/payment wali screen khulti hai.
* **Seedha PDF download / share:** Bill form mein **"Save + PDF download"** aur **"Save + Share"** — bill save hote hi bina preview khole A4 PDF download ya share (WhatsApp / Gmail...) ho jati hai. Sale / Quotation / Purchase Log ke har bill ke saamne bhi **⬇ (PDF download)** aur **↗ (PDF share)** button hain. Browser mein share sheet na ho to PDF download ho jati hai. Agar share ke waqt phone "tap karein" maange to niche ek chhoti bar aati hai — us par "Share" dabayein. (Image / WhatsApp number wale option A4 Preview mein hain.)
* **Bachat (Profit):** Sale/Quotation mein har item ke neeche "Kharid ₹" (cost) bharein — us line ki bachat, poore bill ki bachat (discount ke baad) aur % dikhta hai. Ye sirf aapko dikhta hai, customer ke A4 bill/PDF par **nahi** aata. Log mein bill ke saamne aur upar "Kul Bachat" dikhta hai, CSV mein bhi jata hai. Purchase bill ka rate catalog code ke saath yaad rehta hai, to sale mein wahi code daalte hi kharid rate apne aap aa jata hai.

## manifest.json (app install ki file)
* `id`, `name`, `short_name`, `start_url`, `scope`, `display: standalone`, theme/background rang, 4 icons (192/512 normal + maskable), `categories`, 4 screenshots (install screen par dikhte hain) aur **5 shortcuts** (icon long-press par: Sale, Quotation, Purchase, UPVC Calculator, Aluminium Sizer).
* Chrome ke installability checker se jaanchi gayi — koi error nahi.
* App ka naam/rang badalna ho to yahin badlein; `sw.js` mein `CACHE = 'iug-billing-v2'` ko tab badlein jab `index.html` update karein (taaki phone naya version le).

## Data kahan save hota hai? (Backup zaroor lein)
* Saara data phone/browser ki **local storage** mein save hota hai (bills, party, rates, catalog, calculator settings).
* **Company Details → Data Backup** se `IUG_backup_YYYY-MM-DD.json` download karein. Naye phone/browser mein **Restore file** se wapas aa jata hai.
* Browser ka "Clear data / Clear cache" ya app uninstall karne par data mit jata hai — isliye hafte mein ek baar backup lein (app 7 din baad yaad bhi dilata hai).

## Aluminium Sizer — dhyan dein
Cutting deductions (frame/shutter/glass) common thumb-rule values hain. Aapki section ke hisaab se **"Cutting deductions"** mein badlein, aur pehle ek sample window kaat kar check karein. Weight/kg-m Jindal catalogue ke section codes se aata hai.
