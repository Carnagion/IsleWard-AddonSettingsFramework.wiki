**Headings** are used to categorise settings.

A heading has no other functionality, but makes the options menu look neater and prevents clutter. Every setting, regardless of what kind of setting it is (toggle, switch, slider, etc), must be under a heading.

# Function

Headings can be created using the `heading()` function.

```javascript
window.settings.heading(name);
```

`name` refers to the name of the heading. This must be a unique `String`. If a heading with that name already exists, the function will return that heading instead of creating a new one.

The function returns a `jQuery` value which is a reference to the heading element. This return value is usually not needed and can be ignored.