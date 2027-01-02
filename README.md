# FreeScope

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/jackvmakes)

https://github.com/user-attachments/assets/c87d685b-56a2-4b81-ac21-2d9adb470c84

<sub>The video shows an earlier version, from before the Gallery was added.</sub>

FreeScope is my own firmware for one of those little round-screen "card
magnifiers," the 2.1-inch digital loupe sold under a pile of names (they're all
the same ODM hardware, a Generalplus camera SoC behind a macro lens). The stock
firmware shows a magnified live picture and takes photos and video. FreeScope
keeps all of that and adds an on-screen ruler and a set of measuring and
inspection tools for trading cards, with its own name and logo instead of the
seller's.

It is not a fresh firmware: it's the stock firmware with the branding rewritten
and our code added in the spare room on the chip, everything else left alone. A
ready-to-flash FreeScope image is in [releases](https://github.com/Jackv-makes/FreeScope/releases/latest), copy it on and go
(see [Flashing](#flashing)).

## Disclaimer

I am not a firmware engineer and this is a hobby project. It has been checked
against an emulator of the chip and flashed and used on a real unit, but it
hasn't had much testing beyond my own, so treat it as rough. When I say the
branding is stripped I mean "nothing I could find," not "nothing". I can't
promise I caught every byte. Use it at your own risk. Flashing replaces the firmware on your device; if it
bricks or otherwise damages the magnifier, or causes any other problem, that is
on you. I take no responsibility for any damage, loss or other issues, and I am
under no obligation to provide support or to help you troubleshoot. The update
path is the stock one (a file on the USB drive), and the loader falls back to the
factory code if our part doesn't check out, but no promises.

The documentation was written with AI help. I've gone
over it, but if the text and the firmware disagree, trust the firmware.

## What you need

- The magnifier. Plugging it into USB shows a small drive.
- The `gp_cardvr_upgrade.bin` from [releases](https://github.com/Jackv-makes/FreeScope/releases/latest).

### Where to buy

- [AliExpress](https://s.click.aliexpress.com/e/_bRiBQ5gM)
- [Alibaba](https://alibaba.com/x/B2tbYz?ck=pdp)

I may earn a small commission if you buy through the AliExpress link.

I've only tested FreeScope on my own unit. Sellers can change what's inside without
changing the listing, so I can't promise every one will work.

## Flashing

1. Plug the magnifier into USB and copy `gp_cardvr_upgrade.bin` to the root of
   its drive. Keep the file name as it is.
2. Eject the drive, unplug, and power the magnifier on. It updates itself, the
   same way the stock firmware does.
3. Leave it alone until it's done. If the progress bar just sits there grey, plug
   the USB cable back in. If it still hasn't moved, turn the magnifier off and on a
   few times. Both have got mine going. Don't cut the power once the bar is moving.

Updating from an older FreeScope works the same way.

At boot the loader checks our added code against a hash and, if it doesn't match,
keeps the factory behaviour, so a bad measuring-set payload falls back to a plain
magnifier rather than a dead one. That protects our part; it can't rescue a
corrupt base image.

The SHA256 checksum is on the [releases page](https://github.com/Jackv-makes/FreeScope/releases/latest)
if you want to check your download.

## Buttons

Everything runs on the buttons the magnifier already has.

| Button | On the live picture | With the menu open | With a tool up |
|---|---|---|---|
| **Up / Down** | Open the menu | Move through it | Change the tool's value |
| **Light, tap** | Brightness | Pick the highlighted item | Brightness, or OK in Calibrate and Centering |
| **Light, hold** | Open the menu | Same as a tap | Open the menu, or OK in Calibrate and Centering |
| **Photo** | Take a photo | Take a photo | Take a photo |
| **Video** | Record | Record | Record |
| **Power, short press** | Zoom: 10x, 13x, 15x | Zoom | Zoom |

A few things worth knowing:

- Tap Up or Down twice quickly in the same direction to jump a bigger step.
- Ruler and Crosshair have nothing to adjust, so Up and Down open the menu there.
- In the Gallery, hold Light to go back to the live picture.
- In the White view with no tool up, Up and Down set the sensitivity instead. Hold
  Light to get to the menu.
  
## The menu

The menu wraps around, so going Up from the first item takes you to the last. In
order:

| Item | What it does |
|---|---|
| **Off** | Puts the current tool away. A view stays on until you change it. |
| **View** | Changes the picture: Normal, Relief, White, Wear |
| **Ruler** | Millimetre scale |
| **Centering** | Measures the four borders |
| **Corner** | Corner radius |
| **Spot size** | Size of a mark or ding |
| **Crosshair** | Straight lines for edges and tilt |
| **Calibrate** | Sets the scale for the zoom you're on |
| **Gallery** | Shows the photos you've taken |

### Calibrate

Do this first if you want real millimetres. Two guides come up. Put something you
know under the lens, like a steel ruler, set the guides exactly 1 mm apart with Up
and Down, and tap Light to save.

Calibration is per zoom level and stays saved when the magnifier is off. Until you've
done it for the zoom you're on, the sizes are estimates: the ruler, corner and
spot tools say NOT SET, and centering puts ABOUT in front of the width.

### Tools

- **Ruler.** A millimetre scale across the middle of the picture.
- **Centering.** Measures the left, right, top and bottom borders in turn. Put the
  dashed line on the card edge, slide the solid line to the end of the border with
  Up and Down, and tap Light for the next side. The result is a target with a dot
  showing where the print sits, rings at 55, 60 and 65, the left/right and
  top/bottom ratios, and the closest split it fits within, like 60/40. The ratios
  don't need calibration. Stay on one zoom while you measure, changing it
  part-way starts you over. Pick Centering again for the next card.
- **Corner.** An ideal corner curve at a radius you set with Up and Down. Line it
  up over a real corner to judge how sharp or rounded it is. It reads out the
  radius in mm.
- **Spot size.** A circle you grow or shrink to fit around a mark or ding. It reads
  out the width across in mm.
- **Crosshair.** Straight full-width lines and a circle for checking edges and tilt.

### Views

**View** changes the picture itself, with or without a tool on top. Each tap of
Light steps to the next look, and the menu stays open so you can see it change. Up
or Down moves you on to another item. To close the menu, pick the tool you want,
or Off for none.

- **Normal.** The plain picture.
- **Relief.** Shows only the changes from point to point, like a raking light
  across the surface, for scratches and dents.
- **White.** Near-white points go red and the rest is dimmed, a quick way to spot
  print defects and whitening anywhere in the frame. With no tool up, Up and Down
  set how bright a point has to be to count (Down marks more), and the level saves
  itself. It also does the work of a UV check: shine your own UV lamp on the card
  and the repairs and whitening that fluoresce show up red.
- **Wear.** Automatic corner and edge whitening. A near-white point that actually
  *touches* the dark border is painted red and the rest is dimmed, so the fray on
  a worn corner or edge stands out on its own. Unlike White, it won't light up a
  whole pale card face. **This only works on a dark border** (black-bordered cards
  and the like). White fray on a light or white border is invisible to the camera,
  and no amount of processing brings it back. It can't tell a bright background
  from white fray either, so put the card on something dark and dull, or the plain
  edge of the card gets outlined too.

### Photos and the Gallery

Photos are saved in the view that's on, at full size. Go back to Normal for a plain
photo. The ruler and the other tools are not drawn into photos.

**Gallery** opens the magnifier's own photo viewer. On the stock firmware Up and
Down open it from the live picture, but FreeScope uses those for the menu, so it
has its own item now. It's the last one, so with no tool up you can press Up twice
and tap Light. Inside it, Up and Down go through your photos. Hold Light to leave
and go back to the live picture. Photo and Video do that too.

You can also plug the magnifier into a computer and copy the photos off its drive.

## In use

A few shots from a run on real cards. They're from an earlier version, so some of
the wording on screen has changed (centering now takes a tap of Light, not a hold).

<table>
  <tr>
    <td width="50%">
      <img src="docs/img/menu.jpg" alt="The tool menu" width="100%"><br>
      <sub><b>The tool menu.</b> Pick a tool, a view or the Gallery.</sub>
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
aren't there: no real depth or thickness, no UV light of its own, no raking light
from a chosen angle (the Relief view fakes the look of one, it isn't real
lighting), and no automatic grade. The tools and views are also only on the
magnifier's own screen, not in the picture it sends as a USB webcam. The tools measure and highlight; the judgement is yours.

## Support

If FreeScope is useful to you, you can buy me a coffee:

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/jackvmakes)

## Licensing

FreeScope is free to use, copy, modify and share, **but not to sell**. It's
under the PolyForm Noncommercial License. The licence covers only the code I
wrote, not the stock firmware it is layered on (which isn't mine) or the
hardware. See [NOTICE.md](NOTICE.md) for the plain-English version and
[LICENSE](LICENSE) for the full text.
