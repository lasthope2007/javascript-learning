# 09 — Modern JavaScript (ES6+)

**Status:** ✅ Completed  
**Completion:** Confirmed on 2026-12-30. These topics were covered earlier in the learning journey; this chapter is recorded as completed rather than restarted.

## Topics covered

### Block-scoped declarations

- `let` for variables that may be reassigned.
- `const` for bindings that should not be reassigned.

### Template literals

Use backticks for interpolation and multiline strings:

```javascript
const name = "Saeed";
const message = `Hello, ${name}!`;
```

### Destructuring

Extract values from arrays or properties from objects:

```javascript
const [first, second] = ["A", "B"];
const { title, year } = movie;
```

### Spread and rest syntax

- Spread expands iterable values or object properties.
- Rest gathers remaining values into an array or object.

```javascript
const combined = [...firstList, ...secondList];

function showItems(...items) {
  console.log(items);
}
```

### Optional chaining

Safely access a nested property that may be missing:

```javascript
const city = user.address?.city;
```

### Nullish coalescing

Use a fallback only when the left side is `null` or `undefined`:

```javascript
const displayName = user.name ?? "Guest";
```

### Modern array methods

Covered methods include iteration, transformation, searching, filtering, testing, and reducing:

- `forEach()`
- `map()`
- `filter()`
- `find()`
- `some()` and `every()`
- `reduce()`
- `sort()`

### Set and Map

- `Set` stores unique values.
- `Map` stores key/value pairs and allows keys of different types.

## Completion check

This chapter is marked complete based on the learner's confirmation that these concepts had already been taught and practised earlier. No duplicate lesson sequence is required before proceeding.
