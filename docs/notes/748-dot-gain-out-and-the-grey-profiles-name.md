# §748. Dot Gain 20% out, and the grey profile's name

2026-11-29. Follows the review of the grey export upstream
(jessolmstead/greycard#216).

## Dot Gain 20% is taken out

The Dot Gain 20% profile was a curve of our own: a parabola that adds
20 % at a half-tone dot. Nobody compared it with Photoshop's profile of
the same name. A file that says "Dot Gain 20%" and prints darker or
lighter than Photoshop's is worse than no choice. Upstream took it out
for the same reason.

Grey Gamma 2.2 is the one grey profile. A setting saved as "Dot Gain
20%" reads as Grey Gamma 2.2 (`Space::from_name`). The profile can come
back under that name when a ramp is checked against Photoshop's own.

## The name says "compatible"

The grey profile's description is "Gray Gamma 2.2 (compatible)". The
name is Adobe's and Apple's, and the bytes are made here, as the
Adobe RGB profile already says.

## The accent on the curve and on a chosen row

From the review of the theme upstream (jessolmstead/greycard#213):

- The curve's chosen point was drawn in the stock blue in every build.
  It takes the theme's accent, so Monocard's is amber.
- Monocard's chosen row was a white veil, close to a hovered row's
  grey. It is the amber at a quarter (the brown on a light theme).

The accent itself stays amber. Monocard's warning words are grey, so
the amber does not meet a warning yellow, which was upstream's reason
to change its accent.
