# 08 — DOM and Events

**Status:** ✅ Completed  
**Completed:** 2026-12-30

## What the DOM is

The browser represents an HTML document as a tree of objects. JavaScript can select those objects, read their content, change their appearance, create new elements, and respond to user actions.

## Selecting elements

```javascript
const title = document.querySelector("#title");
const buttons = document.querySelectorAll("button");
```

- `getElementById()` selects an element by its ID.
- `getElementsByClassName()` and `getElementsByTagName()` select collections.
- `querySelector()` returns the first matching element.
- `querySelectorAll()` returns all matching elements.

## Reading and changing content

```javascript
element.textContent = "Updated text";
element.innerHTML = "<strong>Updated HTML</strong>";
```

Use `textContent` for plain text, especially when displaying user-provided content. `innerHTML` parses HTML markup.

## Styles, classes, attributes, and properties

```javascript
element.style.backgroundColor = "tomato";
element.classList.add("active");
element.classList.remove("active");
element.classList.toggle("active");

element.setAttribute("aria-label", "Close");
const currentValue = input.value;
```

Also covered: `getAttribute()`, `removeAttribute()`, and the difference between an HTML attribute and a live DOM property such as `input.value`.

## Creating and removing elements

```javascript
const item = document.createElement("li");
item.textContent = "New item";
list.appendChild(item);
item.remove();
```

## Events

Register an event listener with `addEventListener()`:

```javascript
button.addEventListener("click", function (event) {
  console.log(event.type);
  console.log(event.target);
});
```

Events practised:

- Mouse: `click`, `dblclick`, `mouseover`, `mouseout`, `mousedown`, and `mouseup`.
- Keyboard: `keydown` and `keyup`.
- Form controls: `input`, `change`, and `submit`.

Useful event properties include `event.target`, `event.type`, `event.key`, and `event.code`.

## Bubbling and delegation

A bubbling event travels from the target element toward its ancestors. Event delegation uses one listener on a parent to handle events from its children.

```javascript
parent.addEventListener("click", function (event) {
  if (event.target.tagName === "BUTTON") {
    console.log(event.target.textContent);
  }
});
```

Use `event.stopPropagation()` when an event should not continue bubbling.

## Default browser behaviour

Use `event.preventDefault()` to prevent a browser's default action, such as a form's normal page submission.

```javascript
form.addEventListener("submit", function (event) {
  event.preventDefault();
  console.log("Form submitted");
});
```

## Reading form values

The current value of a text input is available through its `value` property.

```javascript
nameInput.addEventListener("input", function () {
  preview.textContent = nameInput.value || "Nothing entered yet";
});
```

- `input` fires as the value changes.
- `change` fires when a changed value is committed; for text inputs this commonly happens when the field loses focus.
- `submit` handles form submission, including submission initiated with Enter where applicable.

## Completion check

The learner independently completed practical exercises for selecting and updating elements, handling events, event delegation, preventing default form submission, stopping propagation, and building a live input preview.
