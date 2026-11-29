# §749. A held pan, and the Original curve

2026-11-29. From the user's use of 0.5.4.

## A drag holds the picture to its frame

A drag of the photo (the mouse, the middle button, or the hand tool)
moved its center with no limit, at any zoom. At fit, a drag moved the
whole photo off the middle, and it could leave the view. A touchpad's
scroll was already held to the frame (`zoom::wheel_pan`).

The drag now takes the same path, `zoom::held_pan`:

- Zoomed past the view, the photo moves up to its edge and stops.
- Where the whole frame is in view, its place is the middle. A drag
  does not move it there.
- A center already outside where it may be is never pulled in at a
  jump. A pan can only take it back, or leave it.

This changes the stock build too: its drag was the same code.

## Original in the curve's presets

A raw that starts from its camera's mode opens with the curve the mode's
fitted look gives, up to 16 points. Choosing a preset wrote over it,
and only an undo, or the BASIC panel's reset (which resets every BASIC
control), brought it back.

The edit's Preset list now starts with **Original**:
`looks::original_curve` puts the look on again from the curve before it,
at the look's strength, and takes its curve. So it is the camera mode's
curve on a camera start, the look's curve under any look that names
one, and the straight line with no look. A mask's presets have no
Original: a mask has no look.

The list does not mark Original as chosen. Telling it apart would put
the look on again at each refresh of the panel.
