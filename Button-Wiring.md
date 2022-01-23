### Direct Wiring

### Matrix Wiring

A common method with DIY is making a matrix of inputs, similar to how most Keyboards work. The benefit of matrix wiring is that you can have a large number of inputs from using a low number of pins on your microcontroller, however, it can be quite confusing as it's not as straightforward as directly wiring each input to a pin.

You create a matrix by placing your inputs in a grid - the size of this grid depends on how many inputs you need and is made up of columns and rows. You connect each of these to your microcontroller, depending on the code, it will scan this all the time, either from row to column, or column to row.

Something you should note with this method is to use diodes on either the row or column - this depends on your code. This is to prevent what's called ghosting where you will see ghost inputs caused by the microcontroller being unable to tell precisely which inputs on the rows and columns are being pressed if you're holding down more than one key at a time. For this reason, we recommend you to directly connect your shifter inputs to their own pins.

Sparkfun explains how this very well so it's worth having a read to get a better understanding - read from section "A Classic Example".
https://learn.sparkfun.com/tutorials/button-pad-hookup-guide/all



The easiest way to create the code for an Arduino is by using [SimHub](https://github.com/SHWotever/SimHub/wiki/Arduino---Button-matrix).

Matrix wiring can be made a lot easier to do by creating a [Breakout Board PCB](Breakout-Board).