# Moving the mouse and Clicking

- Use `$MOVETO(x, y)` to set mouse position in screen pixels
- Use `$MOVE(x, y)` to move mouse relative to current position:
  - to move the mouse right 50 pixels, use `$MOVE(50, 0)`
  - down: `$MOVE(0, 50)`. left: `$MOVE(-50, 0)`. up: `$MOVE(0, -50)`
- Use `$CLICK(LeftClick)` to click

### Available CLICK arguments:
- LeftClick, LeftDown, LeftUp
- MiddleClick, MiddleDown, MiddleUp
- RightClick, RightDown, RightUp
- XClick, XDown, XUp

`<Button>Down` and `<Button>Up` are used to click-and-drag