# YourPOS

**Windows** နှင့် **Android** (ဖုန်း/တက်ဘလက်) များတွင် အင်တာနက်မလိုဘဲ (Offline-First) အသုံးပြုနိုင်သော Point of Sale (POS) စနစ် ဖြစ်ပါသည်။

- **Website & License Portal:** [https://yourpos.waiphyoaung.dev/](https://yourpos.waiphyoaung.dev/)
- **Read in English:** [English Overview](#english-overview)

## Downloads

| Platform | Package | Download |
| --- | --- | --- |
| **All Platforms** | Latest Releases Page | [View Latest Release](https://github.com/Orgpg/your_pos_releases/releases/latest) |
| **Windows** | `YourPOS-Setup-Windows.exe` | [Download Windows Installer](https://github.com/Orgpg/your_pos_releases/releases/latest/download/YourPOS-Setup-Windows.exe) |
| **Android** | `YourPOS-Android.apk` | [Download Android APK](https://github.com/Orgpg/your_pos_releases/releases/latest/download/YourPOS-Android.apk) |

---

## YourPOS - မြန်မာဘာသာ အသေးစိတ်

### အဓိက ပါဝင်သော Features များ

- **အရောင်းကောင်တာ (POS & Checkout)**
  - အမျိုးအစားအလိုက် စစ်ထုတ်ခြင်း၊ ပစ္စည်းအမည် / SKU / Barcode ဖြင့် အမြန်ရှာဖွေခြင်း
  - Windows တွင် USB Barcode Scanner (`F2` + Enter) နှင့် Android တွင် Camera Barcode Scanner အသုံးပြုနိုင်ခြင်း
  - Discount၊ Tax တွက်ချက်မှု၊ ငွေသား (Cash) နှင့် Mobile Pay ဖြင့် ငွေရှင်းခြင်း
  - **Split Payment:** ငွေသား + Mobile Pay ခွဲရှင်းနိုင်ခြင်း
  - **Hold / Park Order:** အော်ဒါခဏသိမ်းထားပြီး နောက်မှ ပြန်ယူရှင်းနိုင်ခြင်း
  - **Customer Credit:** ဖောက်သည်အကြွေး / တစ်စိတ်တစ်ပိုင်းပေးစနစ်ဖြင့် ရောင်းချနိုင်ခြင်း
- **ကုန်ပစ္စည်းနှင့် စတော့စီမံခန့်ခွဲမှု (Inventory)**
  - ကုန်ပစ္စည်းအသစ်ထည့်/ပြင်/ဖျက်ခြင်း၊ ဓာတ်ပုံထည့်ခြင်း၊ Low-stock သတိပေးချက် သတ်မှတ်ခြင်း
  - **Excel (`.xlsx`) / CSV Import & Export:** ကုန်ပစ္စည်းစာရင်းများကို အလွယ်တကူ အစုလိုက် ထည့်သွင်း/ထုတ်ယူနိုင်ခြင်း
  - **Stock Audit Log:** စတော့အဝင်/အထွက်၊ ပျက်စီး/ပျောက်ဆုံးနှင့် စာရင်းညှိမှု မှတ်တမ်းအပြည့်အစုံ
- **အဆိုင်းနှင့် ငွေစာရင်းကိုက် (Shifts)**
  - ဆိုင်အဖွင့်ငွေ (Opening Cash)၊ ရှိသင့်ငွေ (Expected Cash)၊ တကယ်ရှိငွေ (Actual Cash) နှင့် ငွေပို/ငွေလို (Over/Short) စာရင်းကိုက်ခြင်း
- **ဖောက်သည်နှင့် အကြွေးစာရင်း (Customers & Credit)**
  - ဖောက်သည်စာရင်း၊ ကျန်ရှိအကြွေးပမာဏ ကြည့်ရှုခြင်းနှင့် အကြွေးပြန်ဆပ်မှု မှတ်တမ်းတင်ခြင်း
- **အရောင်းမှတ်တမ်းနှင့် ပြေစာ (Sales & Printing)**
  - ပြေစာရှာဖွေခြင်း၊ Void / Full Refund ပြုလုပ်ခြင်း (စတော့နှင့် အကြွေး Auto ပြန်လည်ပြင်ဆင်ပေးသည်)
  - PDF Export၊ System Print နှင့် LAN Thermal Printer (80mm ESC/POS Port 9100) ဖြင့် မြန်မာစာမပျက် Print ထုတ်နိုင်ခြင်း
- **အစီရင်ခံစာနှင့် ကုန်ကျစရိတ် (Reports & Expenses)**
  - ဒီနေ့အရောင်းချုပ် (Daily Summary)၊ Low-stock စာရင်းနှင့် ရက်စွဲအလိုက် စစ်ထုတ်ခြင်း
  - **ကုန်ကျစရိတ် (Expenses)** ထည့်သွင်းခြင်း၊ **အသားတင်အမြတ် (Net Profit)** နှင့် ရောင်းအားအကောင်းဆုံး ပစ္စည်းစာရင်းများ
- **လုံခြုံရေးနှင့် Backup**
  - Admin / Staff PIN Login စနစ် (PBKDF2-HMAC-SHA256 + Lockout ကာကွယ်မှု)
  - SQLite WAL Mode နှင့် Database Backup / Restore
  - In-App Update စစ်ဆေးဒေါင်းလုဒ်လုပ်နိုင်ခြင်း
  - မြန်မာ / English နှစ်ဘာသာနှင့် Light / Dark Theme စိတ်ကြိုက်ပြောင်းလဲနိုင်ခြင်း

### ဆိုင်အမျိုးအစားအလိုက် ပြောင်းလဲနိုင်သော POS စနစ် (Shop-Type Adaptive POS)

ဆိုင်စစဖွင့်ချင်း Setup (နှင့် Settings) တွင် ဆိုင်အမျိုးအစားကို ရွေးချယ်လိုက်ရုံဖြင့် Product Fields များ၊ Sample Categories/Products များ၊ POS မျက်နှာပြင်၊ ပြေစာနှင့် Excel/CSV Template များ Auto ပြောင်းလဲသွားပါသည်-

| ဆိုင်အမျိုးအစား | အထူးပါဝင်သော Data Fields & Features | Default Categories |
|---|---|---|
| **ကုန်စုံဆိုင်** *(Mini-Mart / Grocery)* | `Unit` (`pcs/pack/box/kg/l...`), Barcode, Low-Stock Alert | Drinks, Snacks, Household |
| **ဆေးဆိုင်** *(Pharmacy / Clinic)* | `Unit` (`strip/box/bottle/tablet/sachet/tube/roll...`), `ExpiryDate` (သက်တမ်းကုန်ခါနီး Alert), `BatchNo`, `GenericName` | Medicine, Vitamins, Medical supplies |
| **လက်ဖက်ရည် / စားသောက်ဆိုင်** *(Cafe / Tea Shop)* | `TrackStock` (Stock မလိုဘဲ ရောင်းနိုင်ခြင်း), `Modifiers` (`Hot/Iced`, `Size`, `Sweetness`), Hold Order (Table/Takeaway) | Coffee, Tea, Food |
| **ဖက်ရှင် / အလှကုန်** *(Fashion / Cosmetics)* | `Brand`, `Size`, `Color`, `ExpiryDate` (အလှကုန်အတွက်) — Brand/Size/Color ဖြင့် ရှာဖွေနိုင်ခြင်း | Clothing, Shoes, Cosmetics |
| **ဖုန်း / အီလက်ထရောနစ်** *(Mobile / Electronics)* | `Brand`, `WarrantyMonths`, `Serial / IMEI` (ပြေစာတွင် အာမခံကာလနှင့် Serial ပါ Print ထုတ်ပေးခြင်း) | Phones, Accessories, Spare parts |

### စတင်အသုံးပြုပုံ (Offline-First Activation)

- Feature များအားလုံးကို ကန့်သတ်ချက်မရှိ အပြည့်အဝ အသုံးပြုနိုင်ပါသည်။
- **အဆင့် (၁):** [https://yourpos.waiphyoaung.dev/](https://yourpos.waiphyoaung.dev/) တွင် အကောင့်ဖွင့်ပြီး **License Code** ရယူပါ။
- **အဆင့် (၂):** အထက်ပါ **Downloads** မှ Windows (`.exe`) သို့မဟုတ် Android (`.apk`) App ကို ဒေါင်းလုဒ်ဆွဲ၍ ထည့်သွင်းပါ။
- **အဆင့် (၃):** ပထမဆုံးအကြိမ် App ဖွင့်ချိန်တွင် License Code ဖြင့် Activate ပြုလုပ်ပါ (ဤအဆင့်တွင်သာ အင်တာနက်လိုအပ်ပါသည်)။ တစ်ကြိမ် Activate ဖြစ်ပြီးပါက Local Database တွင် သိမ်းဆည်းထားသည့်အတွက် **အင်တာနက်မလိုဘဲ (Offline)** ဆက်လက်အသုံးပြုနိုင်ပါသည်။
- စက်အသစ်ပြောင်းလဲအသုံးပြုလိုပါက Website Dashboard မှတစ်ဆင့် Device Unlink ပြုလုပ်နိုင်ပါသည်။

---

## English Overview

Offline-first, white-label Point of Sale (POS) application for **Windows** and **Android** (phones & tablets), built with Flutter, Riverpod, and Drift SQLite.

### Shop-Type Adaptive POS (5 Business Presets)

Select your business type during initial setup (or change anytime in Settings) to automatically adapt product fields, sample categories/demo items, POS badges, receipt details, and CSV/XLSX import/export columns:

| Shop Type | Dynamic Fields & Capabilities | Default Categories |
|---|---|---|
| **Mini-Mart / Grocery** | `Unit` (`pcs/pack/box/kg/l...`), Barcode, Low-Stock Alert | Drinks, Snacks, Household |
| **Pharmacy / Clinic** | `Unit` (`strip/box/bottle/tablet/sachet/tube/roll...`), `ExpiryDate` (near-expiry & expired alerts), `BatchNo`, `GenericName` | Medicine, Vitamins, Medical supplies |
| **Cafe / Tea Shop** | `TrackStock` toggle (sell non-stock menu items), `Modifiers`, Table/Takeaway Hold Orders | Coffee, Tea, Food |
| **Fashion / Cosmetics** | `Brand`, `Size`, `Color`, `ExpiryDate` (for cosmetics), searchable by brand/size/color | Clothing, Shoes, Cosmetics |
| **Mobile / Electronics** | `Brand`, `WarrantyMonths`, `Serial / IMEI` printed on receipts | Phones, Accessories, Spare parts |

### Key Features

- **POS & Checkout**
  - Category filters, instant search by Name / SKU / Barcode
  - USB keyboard-wedge barcode scanner (`F2` focus + Enter) on Windows & camera barcode scanner on Android
  - Stock-aware cart, order discounts, configurable tax basis points, integer minor-unit money math
  - Payment methods: **Cash**, **Mobile Pay**, **Split Payment**, and **Customer Credit / Partial Payment**
  - **Hold / Park Orders** & resume anytime
  - Transactional checkout with atomic stock deduction and overselling protection
- **Inventory & Bulk Tools**
  - Create/edit/soft-delete products, unique SKU/barcode checks, categories, product images, and low-stock thresholds
  - **Bulk CSV / Excel (`.xlsx`) Import & Export** with preview validation and formula-injection escaping
  - **Stock Audit Log & Adjustments** (`restock`, `adjustment`, `damage`, `sale`, `void`, `refund`, `import`)
- **Shifts & Cash Drawer**
  - Open/close cashier shifts with Opening Cash, live Expected Cash calculation, Actual Cash count, and Over/Short reconciliation
- **Customers & Credit / Debt Ledger**
  - Customer directory with outstanding credit balances, credit sales, and partial/full debt repayments
- **Sales History & Receipts**
  - Searchable invoice history, receipt details, full void/refund with atomic stock & credit reversal
  - PDF export, system print dialog, and direct LAN ESC/POS 80mm thermal printing (port 9100) with Myanmar rasterized text support
- **Reports & Expenses**
  - Daily revenue, order count, and low-stock summary
  - Custom date ranges (`Today`, `Week`, `Month`, `All Time`, `Custom`), gross profit, **Operating Expenses** tracking, **Net Profit after Expenses**, payment breakdowns, and top-selling items
- **Security, Staff & Backup**
  - Admin & Staff PIN authentication (PBKDF2-HMAC-SHA256 with random 128-bit salt and persistent brute-force lockout)
  - Safe SQLite WAL mode + `VACUUM INTO` backup & integrity-checked restore
  - Verified in-app updates via GitHub Releases (`version.json` + SHA-256 verification)
  - Full **Myanmar (မြန်မာ)** and **English** localization + Light & Dark themes

---

## Activation for the initial release

All features are available without subscription tiers or capacity paywalls.

1. **Create an account & get a License Code:** Sign up at [https://yourpos.waiphyoaung.dev/](https://yourpos.waiphyoaung.dev/).
2. **Download & install:** Grab the Windows installer or Android APK from [Downloads](#downloads).
3. **Activate once, run offline:** Enter your License Code on first launch (internet required once for verification). One-time activation is separate from the local staff PIN login; activated installations start offline without an API request. You can manage or unlink devices anytime from your dashboard at [https://yourpos.waiphyoaung.dev/](https://yourpos.waiphyoaung.dev/).

## Run & Build

```powershell
flutter pub get
flutter gen-l10n
dart run build_runner build --delete-conflicting-outputs
flutter run -d windows
```

For Android, connect a device or start an emulator and run `flutter run -d DEVICE_ID`. Chrome/Web is not a supported target because the app uses native SQLite and local file storage.

### Verification

```powershell
flutter analyze
flutter test
flutter build windows --release
flutter build apk --debug
```

See [Commercial systems and setup](docs/COMMERCIAL.md) for signing, installer (`installer/setup.iss`), and release pipeline details.

---

## Architecture

```text
lib/
  main.dart                          # Platform bootstrap
  app/your_pos_app.dart              # Theme, localization & navigation shell
  l10n/                              # EN/MY ARB files & generated localizations
  core/
    database/                        # Drift SQLite schema v4 (WAL mode) & migrations
    licensing/                       # License service & state
    providers/                       # Riverpod providers & streams
    printing/                        # Myanmar raster, PDF & LAN ESC/POS printing
    responsive/                      # Mobile / Tablet / Desktop breakpoints
    security/                        # RBAC permissions & access control
    storage/                         # Media files & safe SQLite backup/restore
    updates/                         # Verified GitHub Releases in-app updater
    utils/                           # Integer-money helpers & shared widgets
  features/
    auth/                            # Admin/Staff PIN auth & brute-force lockout
    customers/                       # Customer directory & credit/debt ledger
    expenses/                        # Operating expense tracking
    inventory/                       # Products, categories, CSV/XLSX bulk, stock audit
    pos/                             # Catalog, barcode, cart, hold orders & checkout
    reports/                         # KPIs, trends, net profit & low-stock alerts
    sales/                           # Sales history, receipt preview & void/refund
    settings/                        # Store profile, license, staff, backup & updates
    shifts/                          # Shift open/close & cash drawer reconciliation
```
