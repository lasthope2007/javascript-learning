# Conditions — شرط‌ها

**Status:** ✅ Completed  
**Completed:** 2026-12-19  
**Project:** Student Grade System

## Concepts covered

- [x] `if` — اجرای کد بر اساس یک شرط
- [x] `else` — مسیر جایگزین وقتی شرط برقرار نیست
- [x] `else if` — بررسی چند شرط به‌ترتیب
- [x] ترتیب بررسی شرط‌ها؛ اولین شرط درست انتخاب می‌شود.
- [x] تفاوت عملگرها:
  - `=` برای مقداردهی
  - `==` برای مقایسه همراه با تبدیل نوع احتمالی
  - `===` برای مقایسه سخت‌گیرانه مقدار و نوع
- [x] عملگرهای منطقی:
  - `&&` — AND؛ همه شرط‌ها باید درست باشند.
  - `||` — OR؛ کافی است حداقل یکی درست باشد.
  - `!` — NOT؛ نتیجه منطقی را برعکس می‌کند.
- [x] ترکیب چند شرط
- [x] Nested If — قرار دادن یک شرط داخل شرط دیگر
- [x] `switch / case` و نقش `break`
- [x] Ternary operator — شکل کوتاه شرط با `? :`
- [x] Truthy و Falsy — بررسی تبدیل مقادیر به Boolean در شرط‌ها

## Example: validate a score

```javascript
let score = 21;

if (score <= 20 && score >= 0) {
  if (score >= 18) {
    console.log("Excellent");
  } else {
    console.log("Valid score, below excellent");
  }
} else {
  console.log("Invalid score");
}
```

**Expected output:** `Invalid score`

The range check must happen before grade classification so values outside the valid range are rejected.

## Practical project: Student Grade System

A small program applying conditional logic to classify a student's score. The project brought together range validation, comparison, and conditional branches.

## Completion checklist

- [x] Explain and write if/else/else if
- [x] Arrange conditions in the correct order
- [x] Use comparison and logical operators
- [x] Write nested conditions
- [x] Use switch/case and break
- [x] Use the ternary operator
- [x] Understand truthy/falsy values
- [x] Complete the Student Grade System project

**Chapter 04 is complete. Next: Chapter 05 — Loops.**
