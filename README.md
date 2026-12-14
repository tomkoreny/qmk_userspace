# My Aurora Corne keymap

I use a splitkb Aurora Corne rev1 with Liatris controllers. This is my
[Miryoku](https://github.com/manna-harbour/miryoku) layout for QMK, the
firmware that runs on the keyboard.

For typing, I use QWERTY with home-row modifiers: tap a letter to type it,
hold it for a modifier like Shift. That’s awkward when I need to hold a key
to move in a game, so I gave the top-right key a second job.

## Switch between typing and games

Press the **top-right key** to switch from `Base` to `Game`. Press it again
to go back. In `Game`, the movement keys are plain letters and Shift and Ctrl
have their own keys. Hold the left thumb key next to Space, towards the middle
of the board, for `GameN`.

```text
          Game                         GameN
 Tab   Q   W   E   R           Esc   1   2   3   T
Shift  A   S   D   F          Shift  4   5   6   G
 Ctrl  Z   X   C   V           Ctrl  7   8   9   B
```

These are the five active columns on the left half. The primary OLED shows
`Base`, `Game` or `GameN` as you switch, along with the active modifiers.

## Change the layout

- [Layout choices](users/miryoku_553/custom_rules.mk) select QWERTY, Colemak-DH on the extra layer and Vim-style navigation.
- [Custom layers](users/miryoku_553/custom_config.h) define the game keys and the switches between layers.
- [OLED code](keyboards/splitkb/aurora/corne/rev1/keymaps/miryoku_553/keymap.c) draws the layer names and modifier icons.

## Build locally

After [setting up QMK](https://docs.qmk.fm/newbs_getting_started), run these
commands from the root of this checkout. The first command changes QMK’s
[external userspace](https://docs.qmk.fm/newbs_external_userspace) setting
for future builds. The second builds the target in [qmk.json](qmk.json).

```sh
qmk config user.overlay_dir="$(pwd)"
qmk userspace-compile
```

Check the [controller setting](keyboards/splitkb/aurora/corne/rev1/keymaps/miryoku_553/rules.mk)
before flashing. It targets Liatris. My `deploy.sh` assumes a specific local
drive, so don’t use it to flash your board.
