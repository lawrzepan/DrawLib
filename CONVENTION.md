This document specifies 'conventions' or 'assumptions' you should follow while using this library.

## General:
Always use program relative addresses

Pixel aligned means the `vec2` has whole number fields, but the fields are still `f32t`.
Do not use `i32t` fields in this case.

## Drawing:
If a function specifies a `vec2` parameter, then use the address to the `.x` field of the `vec2`.

Set `State.FillColour` to a `luma` value to change the colour drawn by this library's functions.

## Structs:
Below is a list of structs used throughout this library. Note that order matters.

### vec2:
```
vec2:
  x: f32t
  y: f32t
```