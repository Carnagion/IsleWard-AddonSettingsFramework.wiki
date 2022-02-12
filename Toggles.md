**Toggles** are settings with a set of possible values.

When clicked, a toggle will change its current value to the next value, or wrap back to the first value if it is currently on the last value; i.e. toggles cycle through their values when clicked.

# Function

Toggles can be created using the `toggle()` function.

```javascript
window.settings.toggle(name, values, heading);
```

`name` refers to the name of the toggle. This must be a unique `String`. If a setting with that name already exists, the function will return that setting instead of creating a new one.

`values` refers to the set of possible values that the toggle can have. This must be an array of `String`s or `number`s. There is no maximum limit on the number of elements in the array, but there must be at least 1 element. Duplicate entries are also permitted, but are not recommended as they might confuse users.

`heading` refers to the heading under which the toggle will appear. This must be a `String`. If a heading with that name already exists, the toggle will be put under it. If no such heading exists yet, a new heading with that name will be created and the toggle will be put under it.

The function returns a `jQuery` value which is a reference to the toggle element. This return value is usually not needed and can be ignored.

# Event

When clicked, the `onSettingsToggleClick` event is emitted. This event can be subscribed to in the `init` function of an addon and passes four arguments to callbacks. An example is shown below.

```javascript
init: function(events)
{
    events.on("onSettingsToggleClick", this.onSettingsToggleClick.bind(this));
},
onSettingsToggleClick: function(name, heading, previous, now)
{
    // Do something here
},
```

`name` refers to the name of the toggle that was clicked.  
`heading` refers to the heading that the toggle was under.  
`previous` refers to the previous value of the toggle (before it was clicked).  
`now` refers to the current value of the toggle (after it was clicked).