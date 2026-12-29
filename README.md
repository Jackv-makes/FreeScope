# FreeScope

<p align="center">
  <img src="docs/img/boot.jpg" alt="FreeScope booting on the magnifier" width="440">
</p>

FreeScope is my own firmware for one of those little round-screen "card
magnifiers," the 2.1-inch digital loupe sold under a pile of names (they're all
the same ODM hardware, a Generalplus camera SoC behind a macro lens). The stock
firmware just shows a magnified live picture. FreeScope keeps that and adds an
on-screen ruler and a set of measuring and inspection tools for trading cards,
with its own name and logo instead of the seller's.

It is not a fresh firmware: it's the stock firmware with the branding rewritten
and our code added in the spare room on the chip, everything else left alone. A
ready-to-flash FreeScope image is in [releases](https://github.com/Jackv-makes/FreeScope/releases/latest) — copy it on and go
(see [Flashing](#flashing)).

## Disclaimer

I am not a firmware engineer and this is a hobby project. It has been checked
against an emulator of the chip and flashed and used on a real unit, but it
hasn't had much testing beyond my own, so treat it as rough. When I say the
branding is stripped I mean "nothing I could find," not "nothing" — I can't
promise I caught every byte. Use it at your own risk. Flashing replaces the firmware on your device; if it
bricks or otherwise damages the magnifier, or causes any other problem, that is
on you. I take no responsibility for any damage, loss or other issues, and I am
under no obligation to provide support or to help you troubleshoot. The update
path is the stock one (a file on the USB drive), and the loader falls back to the
factory code if our part doesn't check out — but no promises.

The documentation was written with AI help. I've gone
over it, but if the text and the firmware disagree, trust the firmware.

## What you need

- The magnifier. Plugging it into USB shows a small drive.
- The `gp_cardvr_upgrade.bin` from [releases](https://github.com/Jackv-makes/FreeScope/releases/latest).

## Flashing

Copy the `gp_cardvr_upgrade.bin` from [releases](https://github.com/Jackv-makes/FreeScope/releases/latest) to the root of the
magnifier's USB drive, eject, unplug, and power it on — the same way the stock
firmware updates itself. At boot the loader checks our added code against a hash
and, if it doesn't match, keeps the factory behaviour, so a bad measuring-set
payload falls back to a plain magnifier rather than a dead one. (That protects
our part; it can't rescue a corrupt base image.)

The latest release and its SHA256 checksum are on the [releases page](https://github.com/Jackv-makes/FreeScope/releases/latest).

## The measuring set

Everything is driven by the buttons the magnifier already has. **Up and Down**
step through the tool menu and, once a tool is up, change its value — a quick
double-tap in the same direction jumps a coarser step. **Tap Light** for OK: it
picks the highlighted menu item, saves a calibration, or steps to the next
centering border. The rest of the time a Light tap still works the factory
brightness, and **holding Light** opens the menu. Photo takes photos, Video
records, and a short press of Power switches the magnification (10x, 13x, 15x).
With nothing of ours on screen, Up or Down opens the menu too.

- **Ruler.** A millimetre scale across the picture. Pick Calibrate first:
  two guides come up, set them exactly 1 mm apart against something you know and
  save. Calibration is per zoom level.
- **Centering.** Measure each of the four borders in turn (put the dashed line
  on the card edge, slide the solid line to the end of the border, tap Light
  for the next side). The result is a target with a dot showing where the print
  sits, plus the left/right and top/bottom ratios. The ratio needs no
  calibration.
- **Corner.** An ideal corner curve at a radius you set with Up/Down. Line
  it up over a real corner to judge how sharp or rounded it is; it reads out the
  radius in mm.
- **Spot size.** A circle you grow or shrink to fit around a mark or ding; it
  reads out the size in mm.
- **Crosshair.** Straight full-width lines for checking edges and tilt.

### Views

The **View** menu item changes the picture itself, with or without a tool on
top. Tap Light on it again to step to the next look. Photos are saved with the
view that is on, at full size; go back to the normal look for a plain photo. The
ruler and the other tools are not drawn into photos.

- **Relief.** Shows only the changes from point to point, like a raking light
  across the surface, for scratches and dents.
- **White.** Near-white points go red, the rest is dimmed — a quick way to spot
  print defects and whitening anywhere in the frame. With no tool up, Up and
  Down dial how bright a point has to be to count, and the level saves itself.
  It also does the work of a UV check: shine your own UV lamp on the card and
  the repairs and whitening that fluoresce show up red.
- **Wear.** Automatic corner and edge whitening. A near-white point that
  actually *touches* the dark border is painted red and the rest of the view is
  dimmed, so the fray on a worn corner or edge stands out on its own. Unlike the
  White view it won't light up a whole pale card face, only white against the
  border. **This only works on a dark border** (black-bordered cards and the
  like); white fray on a light or white border is invisible to the camera, and
  no amount of processing brings it back. It can't tell a bright background from
  white fray either, so put the card on something dark and dull, or the plain
  edge of the card gets outlined too.

## In use

A few shots from a run on real cards (black-bordered Pokémon cards here):

<table>
  <tr>
    <td width="50%">
      <img src="docs/img/menu.jpg" alt="The tool menu" width="100%"><br>
      <sub><b>The tool menu.</b> Pick a tool or a view.</sub>
    </td>
    <td width="50%">
      <img src="docs/img/centering.jpg" alt="Centering a border" width="100%"><br>
      <sub><b>Centering.</b> Each border read out in mm, with the live left/right split.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/img/relief.jpg" alt="Relief view" width="100%"><br>
      <sub><b>Relief view.</b> Surface texture and embossed print stand out.</sub>
    </td>
    <td width="50%">
      <img src="docs/img/white.jpg" alt="White view" width="100%"><br>
      <sub><b>White view.</b> The brightest points go red, to spot whitening and print defects.</sub>
    </td>
  </tr>
</table>

## What it can't do

The hardware is a fixed camera and a fixed ring light, so some things just
aren't there: no real depth or thickness, no UV light of its own, no raking light from a chosen
angle (the Relief view fakes the look of one, it isn't real lighting), and no
automatic grade. The tools measure and highlight; the judgement is yours.

## Licensing

FreeScope is free to use, copy, modify and share, **but not to sell**. It's
under the PolyForm Noncommercial License. The licence covers only the code I
wrote, not the stock firmware it is layered on (which isn't mine) or the
hardware. See [NOTICE.md](NOTICE.md) for the plain-English version and
[LICENSE](LICENSE) for the full text.
