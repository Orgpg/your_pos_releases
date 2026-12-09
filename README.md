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
  - **ဆိုင်ပိတ်ထားချိန် အရောင်းပိတ်စနစ် (Shop-Closed Sale Lock):** ဆိုင်ပိတ်ထားချိန်တွင် ဈေးခြင်းထဲ ပစ္စည်းထည့်ခြင်း၊ Barcode Scan ဖတ်ခြင်းနှင့် ငွေရှင်းခြင်းတို့ကို အလိုအလျောက် တားဆီးပေးခြင်း
- **ကုန်ပစ္စည်းနှင့် စတော့စီမံခန့်ခွဲမှု (Inventory)**
  - ကုန်ပစ္စည်းအသစ်ထည့်/ပြင်/ဖျက်ခြင်း၊ ဓာတ်ပုံထည့်ခြင်း၊ Low-stock သတိပေးချက် သတ်မှတ်ခြင်း
  - **Excel (`.xlsx`) / CSV Import & Export:** ကုန်ပစ္စည်းစာရင်းများကို အလွယ်တကူ အစုလိုက် ထည့်သွင်း/ထုတ်ယူနိုင်ခြင်း
  - **Stock Audit Log:** စတော့အဝင်/အထွက်၊ ပျက်စီး/ပျောက်ဆုံးနှင့် စာရင်းညှိမှု မှတ်တမ်းအပြည့်အစုံ
- **အဆိုင်းနှင့် ငွေစာရင်းကိုက် (Shifts)**
  - ဆိုင်အဖွင့်ငွေ (Opening Cash)၊ ရှိသင့်ငွေ (Expected Cash)၊ တကယ်ရှိငွေ (Actual Cash) နှင့် ငွေပို/ငွေလို (Over/Short) စာရင်းကိုက်ခြင်း
- **ဆိုင်ဖွင့် / ဆိုင်ပိတ် နေ့စဉ်စာရင်းချုပ် (Daily Open / Close Shop & History Detail)**
  - ဆိုင်ဖွင့်ချိန် စတော့မှတ်တမ်း (Opening Stock Snapshot — စုစုပေါင်းအရေအတွက်၊ အရင်း/ရောင်းဈေးတန်ဖိုး၊ Low-stock နှင့် သက်တမ်းကုန်ခါနီး သတိပေးချက်များ)
  - ဆိုင်ပိတ်ချိန် နေ့စဉ်အစီရင်ခံစာ (End-of-Day Z-Report — စုစုပေါင်း/အသားတင်အရောင်း၊ ပြန်အမ်းငွေ၊ ကုန်ကျစရိတ်၊ အသားတင်အမြတ်၊ ငွေပေးချေမှုခွဲခြမ်းစိတ်ဖြာမှုနှင့် Live Over/Short စာရင်း)
  - နေ့စဉ်မှတ်တမ်း (Daily History) ကို နှိပ်၍ ရောင်းချခဲ့သော ပစ္စည်းများနှင့် ပြေစာတစ်ခုချင်းစီကို အသေးစိတ် ကြည့်ရှုနိုင်ခြင်း
- **ဖောက်သည်နှင့် အကြွေးစာရင်း (Customers & Credit)**
  - ဖောက်သည်စာရင်း၊ ကျန်ရှိအကြွေးပမာဏ ကြည့်ရှုခြင်းနှင့် အကြွေးပြန်ဆပ်မှု မှတ်တမ်းတင်ခြင်း
- **အရောင်းမှတ်တမ်းနှင့် ပြေစာ (Sales & Printing)**
  - ပြေစာရှာဖွေခြင်း၊ Void / Full Refund ပြုလုပ်ခြင်း (စတော့နှင့် အကြွေး Auto ပြန်လည်ပြင်ဆင်ပေးသည်)
  - **ပစ္စည်းတစ်ခုချင်း ပြန်အမ်း/လဲလှယ်ခြင်း (Partial Return & Exchange):** ပစ္စည်းတစ်ခုချင်းစီ ပြန်အမ်းခြင်းနှင့် အခြားပစ္စည်းဖြင့် လဲလှယ်ခြင်း (ဈေးနှုန်းကွာဟချက် Auto တွက်ချက်ခြင်း၊ စတော့ပြန်ဖြည့်ခြင်းနှင့် အသားတင်အရောင်း/အမြတ်/အဆိုင်းငွေစာရင်း ချိန်ညှိခြင်း)
  - PDF Export၊ System Print နှင့် LAN Thermal Printer (80mm ESC/POS Port 9100) ဖြင့် မြန်မာစာမပျက် Print ထုတ်နိုင်ခြင်း
  - **Bluetooth Thermal Printer & 58mm / 80mm Paper Support (Android):** Android တွင် တွဲချိတ်ထားသော Bluetooth Thermal Printer များဖြင့် မြန်မာစာမပျက် တိုက်ရိုက် Print ထုတ်နိုင်ခြင်းနှင့် LAN / Bluetooth Printer နှစ်မျိုးလုံးအတွက် 58mm / 80mm စာရွက်အရွယ်အစား ရွေးချယ်နိုင်ခြင်း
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


### တပ်ဆင်အသုံးပြုပုံ အဆင့်ဆင့် / Step-by-Step Guide

#### ၁။ Windows Installer ထည့်သွင်းခြင်း (Installation)

1. **Windows SmartScreen သတိပေးချက် (Step 1: Windows SmartScreen Warning)**
   `YourPOS-Setup-Windows.exe` ကို ဖွင့်ချိန်တွင် Windows SmartScreen ပေါ်လာပါက **More info** ကို နှိပ်ပြီး **Run anyway** ကို ရွေးချယ်၍ ဆက်လက်လုပ်ဆောင်ပါ။

   ![Step 1: Windows SmartScreen Warning](images/01_smartscreen_warning.jpg)

2. **ထည့်သွင်းမည့် Folder ရွေးချယ်ခြင်း (Step 2: Setup Destination Location)**
   Setup Wizard (v1.4.0) ပေါ်လာပါက YourPOS ထည့်သွင်းမည့် နေရာ (Destination Location) ကို စစ်ဆေးပြီး **Next** ကို နှိပ်ပါ။

   ![Step 2: Setup Wizard Destination Location](images/02_setup_destination.jpg)

3. **ထည့်သွင်းမှု ပြီးဆုံးခြင်း (Step 3: Setup Complete)**
   ထည့်သွင်းမှု ပြီးဆုံးပါက **Finish** ကို နှိပ်၍ YourPOS ကို စတင်ဖွင့်လှစ်နိုင်ပါပြီ။

   ![Step 3: Completing the YourPOS Setup Wizard](images/03_setup_complete.jpg)

#### ၂။ ဆိုင်နှင့် Admin အကောင့် စတင်သတ်မှတ်ခြင်း (Initial Setup)

4. **Admin နှင့် ဆိုင်အချက်အလက် ထည့်သွင်းခြင်း (Step 4: Initial Admin & Shop Setup)**
   ပထမဆုံးအကြိမ် ဖွင့်ချိန်တွင် ဆိုင်အမည် (Shop Name)၊ Admin အမည် (Admin Name)၊ PIN နံပါတ်၊ ဆိုင်အမျိုးအစား (Shop Type) နှင့် စမ်းသပ်ရန် Sample Data ထည့်သွင်းလိုပါက Checkbox ကို ရွေးချယ်၍ စတင်နိုင်ပါသည်။

   ![Step 4: Initial Admin & Shop Setup](images/04_initial_admin_setup.png)

#### ၃။ အဓိက အသုံးပြုပုံ မျက်နှာပြင်များ (Core Screens & Features)

5. **အရောင်းကောင်တာ (Step 5: POS Counter / အရောင်းကောင်တာ)**
   ကုန်ပစ္စည်းများကို Category အလိုက် ရွေးချယ်ခြင်း၊ ရှာဖွေခြင်း၊ Cart ထဲထည့်၍ ငွေရှင်းခြင်း (Checkout) တို့ကို လျင်မြန်စွာ ပြုလုပ်နိုင်ပါသည်။

   ![Step 5: POS Counter](images/05_pos_counter.jpg)

6. **ကုန်ပစ္စည်းနှင့် စတော့စီမံခန့်ခွဲမှု (Step 6: Products & Inventory / ကုန်ပစ္စည်းများ)**
   ကုန်ပစ္စည်းရှာဖွေခြင်း၊ Stock အခြေအနေအလိုက် စစ်ထုတ်ခြင်း (Filter)၊ ပစ္စည်းအသစ်ထည့်ခြင်း (Add Product) နှင့် ပြင်ဆင်/ဖျက်ခြင်း (Edit/Delete) တို့ကို စီမံနိုင်ပါသည်။

   ![Step 6: Products & Inventory](images/06_products_inventory.jpg)

7. **အရောင်းမှတ်တမ်းနှင့် ပြေစာထုတ်ခြင်း (Step 7: Sales History / အရောင်းမှတ်တမ်း)**
   ပြေစာနံပါတ် (Invoice) ဖြင့် ရှာဖွေခြင်း၊ ရက်စွဲအလိုက် စစ်ထုတ်ခြင်း၊ Receipt Preview ကြည့်ရှုခြင်းနှင့် Print / PDF / LAN Thermal Printer ဖြင့် ထုတ်ယူခြင်းတို့ ပြုလုပ်နိုင်ပါသည်။

   ![Step 7: Sales History & Receipt Preview](images/07_sales_history.jpg)

8. **အဆိုင်းနှင့် ငွေစာရင်းကိုက်ခြင်း (Step 8: Shifts & Cash Register / အဆိုင်းနှင့် ငွေစာရင်း)**
   ဆိုင်အဖွင့်ငွေ (Opening Cash)၊ စနစ်မှ တွက်ချက်ပေးသော ရှိသင့်ငွေ (Expected Cash)၊ တကယ်ရှိငွေ (Actual Cash) တို့ကို စစ်ဆေးပြီး အဆိုင်းပိတ်ခြင်း (Close Shift) ပြုလုပ်နိုင်ပါသည်။

   ![Step 8: Shifts & Cash Register](images/08_shifts_cash_register.jpg)

9. **ဖောက်သည်နှင့် အကြွေးစာရင်း (Step 9: Customers & Credit / ဖောက်သည်နှင့် အကြွေးစာရင်း)**
   ဖောက်သည်စာရင်းများ ကြည့်ရှုခြင်း၊ ဖောက်သည်အသစ်ထည့်သွင်းခြင်းနှင့် အကြွေးစာရင်းများကို စီမံခန့်ခွဲနိုင်ပါသည်။

   ![Step 9: Customers & Credit](images/09_customers_credit.jpg)

10. **အစီရင်ခံစာများ (Step 10: Reports / အစီရင်ခံစာ)**
    စုစုပေါင်း ရောင်းရငွေ (Revenue)၊ အမြတ်ငွေ (Profit)၊ အော်ဒါအရေအတွက် (Orders)၊ စတော့နည်းပစ္စည်းများ (Low Stock)၊ ကုန်ကျစရိတ် (Expenses) နှင့် ငွေပေးချေမှုနည်းလမ်းများ (Payment Methods) ကို ကြည့်ရှုနိုင်ပါသည်။

    ![Step 10: Reports & Analytics](images/10_reports.jpg)

11. **ပရိုဖိုင်နှင့် ဆိုင်ဆက်တင်များ (Step 11: Profile & Settings / ပရိုဖိုင်)**
    အကောင့်အချက်အလက်၊ PIN ပြောင်းလဲခြင်း၊ ဆိုင်အချက်အလက် ပြင်ဆင်ခြင်းနှင့် ဝန်ထမ်း/အသုံးပြုသူ စီမံခန့်ခွဲခြင်း (Staff & User Management) တို့ကို ပြုလုပ်နိုင်ပါသည်။

    ![Step 11: Profile & Shop Settings](images/11_profile_shop_settings.jpg)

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
  - **Shop-Closed Sale Lock:** Prevents adding items, barcode scanning, or checking out while the shop is closed
- **Inventory & Bulk Tools**
  - Create/edit/soft-delete products, unique SKU/barcode checks, categories, product images, and low-stock thresholds
  - **Bulk CSV / Excel (`.xlsx`) Import & Export** with preview validation and formula-injection escaping
  - **Stock Audit Log & Adjustments** (`restock`, `adjustment`, `damage`, `sale`, `void`, `refund`, `import`)
- **Shifts & Cash Drawer**
  - Open/close cashier shifts with Opening Cash, live Expected Cash calculation, Actual Cash count, and Over/Short reconciliation
- **Daily Open / Close Shop & History Detail**
  - Opening stock snapshot (total units, cost/retail value, low-stock & near-expiry alerts)
  - End-of-Day Z-Report (gross/net sales, returns, expenses, net profit, payment breakdown, live Over/Short preview)
  - Clickable daily history showing sold items and individual receipts
- **Customers & Credit / Debt Ledger**
  - Customer directory with outstanding credit balances, credit sales, and partial/full debt repayments
- **Sales History & Receipts**
  - Searchable invoice history, receipt details, full void/refund with atomic stock & credit reversal
  - **Partial Return & Exchange:** Item-level partial returns and product exchanges with automatic price-difference calculation, stock restoration, and net sales/profit & shift cash reconciliation
  - PDF export, system print dialog, and direct LAN ESC/POS 80mm thermal printing (port 9100) with Myanmar rasterized text support
  - **Bluetooth Thermal Printer & 58mm / 80mm Paper Support (Android):** Print directly to paired Bluetooth thermal printers on Android with Myanmar rasterized text, plus selectable 58mm and 80mm paper widths for both LAN and Bluetooth printers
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
