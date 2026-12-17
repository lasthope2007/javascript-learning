# Conditions — شرط‌ها

**Status:** 🟡 In progress  
**Last studied:** 2026-12-18

## What has been learned

- [x] `if` — اجرای کد بر اساس یک شرط
- [x] `else` — مسیر جایگزین وقتی شرط برقرار نیست
- [x] `else if` — بررسی چند شرط به‌ترتیب
- [x] ترتیب بررسی شرط‌ها؛ اولین شرط درست انتخاب می‌شود.
- [x] تفاوت assignment و comparison:
  - `=` برای مقداردهی
  - `==` برای مقایسه همراه با تبدیل نوع در صورت نیاز
  - `===` برای مقایسه سخت‌گیرانه مقدار و نوع
- [x] عملگرهای منطقی:
  - `&&` — AND؛ همه شرط‌ها باید درست باشند.
  - `||` — OR؛ کافی است حداقل یکی درست باشد.
  - `!` — NOT؛ مقدار منطقی را برعکس می‌کند.
- [x] ترکیب چند شرط با عملگرهای منطقی
- [x] Nested If — قرار دادن یک `if` داخل شرط دیگر
- [x] ساختار آکولادها `{}` و اتصال درست `else` به `if` مربوط

## Example practiced

```javascript
let age = 20;
let hasTicket = true;

if (age >= 18) {
  if (hasTicket) {
    console.log("Welcome");
  } else {
    console.log("Buy a ticket");
  }
} else {
  console.log("Too young");
}
```

**Expected output:** `Welcome`

The nested structure and brace placement were successfully written in the latest exercise.

## Still to learn

- [ ] `switch / case`
- [ ] Ternary operator (`? :`)
- [ ] Truthy and Falsy values
- [ ] Independent mixed exercises from scratch
- [ ] A small practical project using conditions
- [ ] Final review before marking this chapter complete

> This chapter remains in progress. Understanding output and writing the code independently are both required before completion.
