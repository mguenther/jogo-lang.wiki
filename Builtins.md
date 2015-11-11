Built-in functions are functions that emit a command to a `Turtle`. These are:

| Function Name | Function Alias | Arguments | Description |
| ------------- | -------------- | --------- | ----------- |
| home          | -              | -         | Resets the position of the `Turtle` to position (0,0). |
| penup         | pu             | -         | Disables drawing. Moving the `Turtle` using `forward` or `back` will *not* draw its path. |
| pendown       | pd             | -         | Enables drawing. Moving the `Turtle` using `forward`or `back` will draw its path. |
| clean         | cg             | -         | Clears all state the `Turtle` has generated. |
| hideturtle    | ht             | -         | Hides the turtle. |
| showturtle    | st             | -         | Shows the turtle. |
| setpencolor   | setc, setpc    | color: int| Sets the pen color. Admissible values for argument `color` are in range of [0-15]. A mapping from integer to color is given underneath. |
| forward       | fd             | steps: int| Moves the turtle `steps` forward. |
| back          | bk             | steps: int| Moves the turtle `steps` backward.|
| left          | lt             | degrees: int | Turns the turtle by `degrees` to the left. |
| right         | rt             | degress: int | Turns the turtle by `degrees` to the right. |

The mapping from color numbers to colors is in adherence to the original LOGO specification.

| Number | Color |
| ------- | ----- |
| 0 | black |
| 1 | blue |
| 2 | green |
| 3 | cyan |
| 4 | red |
| 5 | magenta |
| 6 | yellow |
| 7 | white |
| 8 | brown |
| 9 | tan |
| 10 | forest |
| 11 | aqua |
| 12 | salmon |
| 13 | violet |
| 14 | orange |
| 15 | grey |
