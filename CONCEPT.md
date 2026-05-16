# Group Slider

A HACS Slider widget that controls multiple entities at the same time.

## Details

The group slider is a HACS widget for Home Assistant.
On the "frontend" it looks simply like a slider, which slides from 0 to 100.

When configuring this widget, a more complex UI is presented.
The user can add multiple entries to the group slider.
For each entry, the user can set the following values:

* An entity (e.g. a ligh)
* min value [0-100]: the slider value at which this entry is triggered
* max value [0-100]: a slider value higher than min, after which there is no more effect
* property id: the property of the entity which should change (e.g. brightness)
* initial value: the value for which the property should be set when slider value is min or less
* final value: the value for which the property should be set when the slider value is max or more

When the user moves the slider, the widget automatically interpolates the correct value for each of the entries.

### Example Configuration

* Entry 1
  * entity: light.ceiling
  * min: 50
  * max: 100
  * property: brightness
  * initial: 0
  * final: 255
* Entry 2
  * entity: light.sofa
  * min: 0
  * max: 25
  * property: brightness
  * initial: 0
  * final: 255
* Entry 2
  * entity: light.sofa
  * min: 20
  * max: 75
  * property: hs_color
  * initial: [350, 80] # deep red
  * final: [40, 80] # yellow

In this example, we have 2 lights and 3 entries.
The first entry turns on the ceiling lamp at 50, and increases the brightness to max as the slider moves up.
The second entry quickly increases the sofa lamp brightness to max at 25.
The third entry also modifies the sofa lamp, but instead changes the color from red, to ogange, to yellow.

## Stack

* Lit web components
* Typescript
* Home Assistant’s Lovelace card API
