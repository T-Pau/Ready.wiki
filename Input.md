# Touch Input

## Keyboard

The on-screen keyboard reflects the keyboard of the emulated C64 variant in appearance and layout. Simply touch a key to press it. Shit Lock is not supported.

## Joystick

The virtual joystick overlays the emulated screen. 

The left two-thirds correspond to the stick: it is centered wherever you put down your finger. Drag in whichever direction you want to press the stick.

The right third is the fire button, touch to press.

## Mouse

The virtual mouse overlays the emulated screen. It works similar to a trackpad on macOS.

- One finger tab for left click.
- Two finger tab for right click.
- One finger drag to move the cursor.
- Two finger drag to right-drag (move the cursor with right button pressed).
- Three finger drag to drag (move the cursor with left button pressed).

While dragging, you can move one finger to move the cursor, and you can also release one finger without ending the drag. This way, you can keep one or two fingers down while moving the cursor with the other finger.

## Paddles

Drag left/right in the lower part of the screen to rotate paddle. Touch the upper part of the screen to press fire.

## Light Pen / Light Gun

Touch the screen to put the light pen on the screen or aim the light gun at the screen. While one finger is touching, touch with a second finger to press the button or trigger; touch with two fingers to press the second button.

# Hardware Keyboard

Hardware keyboards are supported. Keys are mapped symbolically (they produce the corresponding character) rather than positional. Keys not present on a modern keyboard use the following shortcuts:

- `Option-1` .. `Option-8` for `F1` .. `F8`
- `Tab` for `Run/Stop`
- `\` for `Restore` (For `Run/Stop-Restore` press `Tab` and `\` simultaneously.)
- `` ` `` for `←`
- `Caps Lock` for `C=`

Due to limitations of iOS, long key presses are not supported; they are translated into repeatedly pressing the key. Hardware function keys are also not supported.

# Apple Pencil

The Apple Pencil acts like a normal touch. Multi-touch gestures do not work, since you cannot mix Apple Pencil and finger input at once.

For Light Gun / Light Pen, press hard with the pencil to press the button or trigger.

# MfI Controller

MFi controllers are supported. 

## Joystick

Use either the dpad or the left thumbstick to move the stick. Press Ⓐ for fire.

## Paddle

Rotate the left tumbstick to move the paddle. Press Ⓐ for fire.