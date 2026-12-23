# Chapter 05 — Loops

**Status:** Completed  
**Date:** 2026-12-19

## 1. What is a loop?

A loop repeats a block of code while a condition allows it to continue. Loops help avoid writing the same instruction many times.

## 2. while

Checks its condition before each iteration.

```javascript
let i = 1;

while (i <= 5) {
  console.log(i);
  i++;
}
```

## 3. do...while

Runs the body first, then checks the condition. Therefore, its body executes at least once.

```javascript
let i = 5;

do {
  console.log(i);
  i++;
} while (i < 5);
```

## 4. for

Useful when the loop has a clear initialization, condition, and update.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

- Initialization runs once.
- Condition is checked before each iteration.
- Update runs after each iteration.

## 5. for...of

Iterates over values in an iterable, such as an array or string.

```javascript
const names = ["Ali", "Sara", "Reza"];

for (const name of names) {
  console.log(name);
}
```

## 6. for...in

Iterates over enumerable property keys of an object.

```javascript
const student = {
  name: "Saeed",
  age: 19,
  city: "Shiraz"
};

for (const key in student) {
  console.log(key, student[key]);
}
```

Use `object[key]` when the key is stored in a variable. For ordinary array iteration, prefer `for...of` or array methods.

## 7. break

Stops the loop completely.

```javascript
for (let i = 1; i <= 20; i++) {
  if (i === 8) {
    break;
  }
  console.log(i);
}
```

## 8. continue

Skips the rest of the current iteration and moves to the next one.

```javascript
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    continue;
  }
  console.log(i);
}
```

## 9. Nested loops

A nested loop is a loop inside another loop. The inner loop completes its iterations for each iteration of the outer loop.

```javascript
for (let i = 1; i <= 3; i++) {
  let line = "";

  for (let j = 1; j <= 4; j++) {
    line += j + " ";
  }

  console.log(line);
}
```

Output:

```text
1 2 3 4
1 2 3 4
1 2 3 4
```

In this example, `i` controls the rows and `j` controls the values inside each row. Moving `console.log(line)` outside the inner loop prints one completed row at a time.

## 10. Infinite loops

An infinite loop continues because its stopping condition never becomes false. A common cause is forgetting to update the counter.

```javascript
let i = 1;

while (i <= 5) {
  console.log(i);
  i++; // update the counter
}
```

Always check that the loop can eventually reach its stopping condition.

## 11. Practice completed

The chapter practice included:

- Counting forward and backward.
- Calculating sums of ranges and even numbers.
- Finding and counting multiples.
- Iterating over arrays, strings, and object properties.
- Using `break` and `continue`.
- Creating a multiplication table with nested loops.
- Generating number and star patterns.

### Final practice: Number & Pattern Generator

The final work was completed as a collection of focused exercises rather than one integrated menu-driven program. The basic nested-loop pattern was also solved independently after guided examples.

Example pattern:

```javascript
for (let i = 1; i <= 3; i++) {
  let line = "";

  for (let j = 1; j <= 4; j++) {
    line += j + " ";
  }

  console.log(line);
}
```

Output:

```text
1 2 3 4
1 2 3 4
1 2 3 4
```

## Completion check

Chapter 05 is marked complete. More independent practice with complex nested-loop patterns can be revisited later.

**Next chapter:** Chapter 06 — Functions.
