# Practice

You can add alt colorgrades by adding the "Alt Colorgrade" effect as a foreground styleground.
It expects two colourgrade images (they can be the same), an amount to blend between them, and an alpha value for how much of an effect the colorgrades have.

# Theory

Normally, you can only use one colourgrade at once:

```py
# value global to the level
colorgrade = <colorgrade image>

def vanilla_colourgrade(col):
  # directly look up how to change the colour on the colourgrade image
  output = colourgrade(col)
```

Using colourgrade fade triggers, you can blend between two colourgrades:

```py
# values global to the level
colorgrade_A = <colorgrade image>
colorgrade_B = <colorgrade image>
blend = <some number, 0.0 to 1.0>

def vanilla_colourgrade_blended(col):
  # look up the colour on both images, and blend between the results
  return linear_interpolate(colourgrade_A(col),
                            colourgrade_B(col),
                            blend)
```

But sometimes this isn't enough — if you want to apply several colourgrades sequentially, or do a more complex fade, _alt colourgrades_ are what you need.
They work like this:

```py
# sequence of as many alt colourgrades as you want:
col1 = alt_colourgrade_1(col)
col2 = alt_colourgrade_2(col1)
col3 = alt_colourgrade_3(col2)
# ...

output = vanilla_colourgrade_blended(colN)
```

Each alt colourgrade step works like this:

```py
# values specific to this alt colorgrade effect
colorgrade_NA = <colorgrade image>
colorgrade_NB = <colorgrade image>
blendN = <some number, 0.0 to 1.0>
fadeN  = <some number, 0.0 to 1.0>

def alt_colourgrade_N(col):
  # look up the colour on both images, and blend between the results
  graded = linear_interpolate(colourgrade_NA(col),
                              colourgrade_NB(col),
                              blendN)

  # then also blend that with the input colour
  faded = linear_interpolate(col, graded, fadeN)

  return faded
```

That's a lot more powerful!
