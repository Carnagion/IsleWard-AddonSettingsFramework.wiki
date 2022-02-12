**Sliders** are settings with a range of numerical values.

Each slider has an increase and decrease button, which when clicked will increase or decrease the current value by a certain amount. A slider's value will not go below its minimum or above its maximum allowed value.

# Function

Sliders can be created using the `slider()` function.

```javascript
window.settings.slider(name, min, max, amount, initial, heading);
```

`name` refers to the name of the slider. This must be a unique `String`. If a setting with that name already exists, the function will return that setting instead of creating a new one.

`min` refers to the minimum possible value of the slider. This must be a `number` less than `max`.

`max` refers to the maximum possible value of the slider. This must be a `number` greater than `min`.

`amount` refers to the number of times the increase or decrease button must be clicked to get from `min` to `max` or `max` to `min`. In other words, this is the number of times the slider will "stop" between `min` and `max`. This must be a `number` greater than 0.

`initial` refers to the initial value of the slider. This must be a `number`. If it is set to a value greater than `max` or less than `min`, it is automatically clamped to the closest valid value.

`heading` refers to the heading under which the slider will appear. This must be a `String`. If a heading with that name already exists, the slider will be put under it. If no such heading exists yet, a new heading with that name will be created and the slider will be put under it.

The function returns a `jQuery` value which is a reference to the slider element. This return value is usually not needed and can be ignored.

# Event

When either the increase or decrease button is clicked, the `onSettingsSliderClick` event is emitted. This event can be subscribed to in the `init` function of an addon and passes four arguments to callbacks. An example is shown below.

```javascript
init: function(events)
{
    events.on("onSettingsSliderClick", this.onSettingsSliderClick.bind(this));
},
onSettingsSliderClick: function(name, heading, previous, now)
{
    // Do something here
},
```

`name` refers to the name of the slider that was clicked.  
`heading` refers to the heading that the slider was under.  
`previous` refers to the previous value of the slider (before it was clicked).  
`now` refers to the current value of the slider (after it was clicked).