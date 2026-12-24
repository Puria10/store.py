# 🧾 Small Shop Cash Register

<div align="center">

### A Simple Python-Based Cash Register Application

**Developed by Pouria Baharlou**

A command-line shopping and billing system built with Python.

</div>

---

## 📌 About the Project | درباره پروژه

| English | فارسی |
|---|---|
| Small Shop Cash Register is a university academic project developed in Python. It simulates a basic shop checkout system, allowing users to add products, calculate purchase totals, apply discounts, and generate a final invoice with tax. | پروژه صندوق فروشگاهی یک پروژه دانشگاهی است که با زبان پایتون توسعه داده شده است. این برنامه یک سیستم ساده صندوق فروشگاهی را شبیه‌سازی می‌کند و امکان افزودن کالا، محاسبه مبلغ خرید، اعمال تخفیف و صدور فاکتور نهایی همراه با مالیات را فراهم می‌کند. |

## ✨ Features | امکانات

**English**

- Add products with custom names.
- Enter unit prices and quantities.
- Validate user input and reject invalid or non-positive numbers.
- Calculate individual item totals automatically.
- Track the total quantity of purchased items.
- Display the current subtotal at any time.
- Apply automatic tiered discounts.
- Calculate 10% tax after discount.
- Generate a formatted final invoice.
- Exit without generating an invoice.

**فارسی**

- افزودن کالا با نام دلخواه.
- وارد کردن قیمت واحد و تعداد کالا.
- اعتبارسنجی ورودی‌ها و جلوگیری از ثبت مقادیر نامعتبر، صفر و منفی.
- محاسبه خودکار مبلغ هر کالا.
- شمارش مجموع تعداد کالاهای خریداری‌شده.
- نمایش مبلغ اولیه خرید در هر زمان.
- اعمال خودکار تخفیف پلکانی.
- محاسبه ۱۰ درصد مالیات پس از تخفیف.
- تولید فاکتور نهایی با قالب‌بندی مناسب.
- خروج از برنامه بدون صدور فاکتور.

---

## 💰 Discount System | سیستم تخفیف

The program applies discounts automatically based on the purchase subtotal.

| Purchase Subtotal | Discount |
|---|---:|
| Below 500,000 Toman | 0% |
| 500,000 – 1,999,999 Toman | 5% |
| 2,000,000 Toman and above | 10% |

**Tax Rate:** 10% (calculated after applying the discount).

سیستم تخفیف بر اساس مبلغ اولیه خرید به‌صورت خودکار عمل می‌کند و مالیات پس از کسر تخفیف محاسبه می‌شود.

---

## 🛠️ Technologies Used | ابزارهای استفاده‌شده

| Technology | Purpose |
|---|---|
| Python 3.10+ | Main programming language |
| `while` loops | Repeating the main menu and validating inputs |
| `match-case` | Handling menu options |
| `if-elif-else` | Discount calculation and conditional logic |
| Functions & variables | Organizing calculations and storing data |
| f-strings | Formatting prices and invoices |

---

## 📂 Project Structure | ساختار پروژه

```text
Small-Shop-Cash-Register/
│
├── store.py
└── README.md
```

`store.py` contains the entire application, including the menu system, input validation, product calculations, discount and tax logic, and final invoice generation.

---

## 🚀 Requirements | پیش‌نیازها

- Python 3.10 or newer.
- A terminal or command prompt.
- No external Python libraries are required.

---

## ▶️ How to Run | نحوه اجرا

1. Clone the repository or download the project.
2. Open the project directory in your terminal.
3. Run the following command:

```bash
python store.py
```

---

## 📝 Notes | نکات

- This is a basic command-line application designed for a single shopping session.
- Product information and transactions are stored temporarily in memory.
- The program does not currently support file or database storage.
- All monetary calculations use whole numbers (Toman).
- The tax rate is currently set to 10% as a predefined example.

---

## 👨‍💻 Authorship & AI Disclosure | توضیح درباره نگارش و هوش مصنوعی

**The entire project source code was written by me, by hand.**

No AI was used to write the program code. AI assistance was used only for preparing and structuring this README file, as I am still developing my technical documentation skills.

**تمام کد منبع این پروژه را خودم و به‌صورت دستی نوشته‌ام.**

برای نوشتن کد برنامه از هوش مصنوعی استفاده نشده است. تنها برای تهیه و ساختاربندی فایل README از هوش مصنوعی کمک گرفته‌ام، زیرا هنوز در حال تقویت مهارت‌های مستندسازی فنی خود هستم.

---

<div align="center">

**Developed with Python 🐍**

*Learn. Build. Improve. Repeat.*

**Pouria Baharlou**

</div>
