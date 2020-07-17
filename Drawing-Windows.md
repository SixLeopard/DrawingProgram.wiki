### Interacting with the drawing window

***
## Pen Interaction 
`button = tk.Button(master = root, text="Pen", fg="black", command=pen4, highlightthickness=5, bd=0.5)`

`button.pack(side=tk.LEFT, padx=[10,20], pady=[5,5])`

When the pen button is pressed it executes Pen4
Pen4 binds B1 to the draw42 and disables the on screen slicks for the turtle shapes.

` def pen4():`

     `screen.onscreenclick(none2)`

     `canvasturtle=screen.getcanvas()`

     `t.penup()`

     `canvasturtle.bind("<B1-Motion>", draw42)`

     `canvasturtle.bind("<Button-1>", draw42)`



## Shape Interaction