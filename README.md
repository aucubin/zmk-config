# zmk-config

ZMK config for the swweeep (36 keys, split), the Bad Wings v2 (36 keys, with
Cirque touchpad), the berylline (30 keys, split) and the zilpzalp (28 keys).

| Keyboard | Keymap | Firmware artifact |
|---|---|---|
| swweeep, Aptmak | `config/swweeep.keymap` | `swweeep_left-nice_nano_v2-zmk` |
| swweeep, right half | (keymap lives on the left half) | `swweeep_right-nice_nano_v2-zmk` |
| Bad Wings v2, Aptmak | `config/bw2.keymap` | `bw2_cirque-bw2-zmk` |
| berylline, Aptmak | `config/berylline.keymap` | `berylline_left-nice_nano_v2-zmk` |
| berylline, right half | (keymap lives on the left half) | `berylline_right-nice_nano_v2-zmk` |
| zilpzalp, Aptmak | `config/zilpzalp.keymap` | `zilpzalp-seeeduino_xiao_rp2040-zmk` |

The left half of each split is the central and holds the keymap, so keymap
changes only need the left-half firmware flashed. ZMK picks each keymap by shield
name (`swweeep_left` → `config/swweeep.keymap`), so `build.yaml` only needs extra
cmake args for the berylline PCB overlays.

The swweeep and the bw2 share `config/base_36_key.dtsi` (behaviors, combos,
macros) and `config/base_36_key_layers.dtsi` (NUM, NAV, SYM). Each keyboard adds
its own FUN/BT layers in `config/<keyboard>_layers.dtsi`.

After editing a keymap, `python3 scripts/align_keymap.py <files>` re-aligns the
binding columns.

All keymaps assume US International with dead keys on both Mac and Linux
(Linux runs Toshy), so each has a single base layer.

**Legend:** `X/▸L` tap X, hold layer L · `⌃ ⌥ ⌘ ⇧` home row mod on hold
(Ctrl, Alt, GUI, Shift) · `⌥r` right Alt · `·` nothing · `boot` bootloader ·
`rst` reset · `,;` `.:` comma/dot that give `;`/`:` with Shift.

## swweeep

Thumbs, layers and combos follow the zilpzalp, the extra keys are filled in.

```
Base — Aptmak
V    W    F    P    B    | J    L    U    Y    ;
R⌃   S⌥   T⌘   H⇧   K⌥r  | X⌥r  N⇧   A⌘   I⌥   O⌃
Z    C    G    D    Q    | '    M    ,;   .:   /
  ESC/▸BT  '/▸NUM  SPC/▸NAV | E/▸SYM  ENT/▸FUN  TAB
```

The layers below follow the base layer.

```
NUM (left thumb)
·    9    8    7    *    | +    7    8    9    ·
0⌃   6⌥   5⌘   4⇧   /    | -    4    5    6    .
·    3    2    1    ·    | ·    1    2    3    ·
                         | E    0
```

```
NAV (left thumb)
·    INS  ↑    BSPC VOL- | VOL+ BSPC DEL  INS  ·
⌃    ←⌥   ↓⌘   →⇧   MUTE | ←    ↓    ↑    →    TAB
·    HOME PGDN END  ·    | ·    HOME PGUP END  ·
```

```
SYM (right thumb)
·    `    "    °    {    | }    \    |    <    ·
!    @    #    $    (    | )    &    *    %    ^
·    ~    '    _    ·    | ·    -    +    =    ·
          [    ]         |
```
`°` is AltGr+Shift+; (US International).

```
FUN (right thumb)
·    ·    ·    ·    ·    | F12  F7   F8   F9   rst
·    ·    ·    ·    ·    | F11  F4   F5   F6   F10
·    ·    ·    ·    ·    | ·    F1   F2   F3   boot
```

```
BT (left thumb)
CLR  boot ·    BT4  BT2  | ·    ·    ·    ·    ·
NXT  rst  ·    BT3  BT1  | ·    ·    ·    ·    ·
PRV  ·    ·    ·    BT0  | ·    ·    ·    ·    ·
```
`BTn` selects Bluetooth profile n. Each half's bootloader/reset sits on a layer
held by that half's thumb.

**Combos** (same physical keys as on the zilpzalp)

| Combo | Keys |
|---|---|
| V | W+F |
| Q | F+P |
| Z | C+G |
| ESC | G+D |
| `-` | M+, |
| `/` | ,+. |
| `{` `[` `(` `<` | W+S, F+T, P+H, B+K |
| `>` `)` `]` `}` | J+X, L+N, U+A, Y+I |
| Caps word | H+N |
| Caps lock | W+Y |
| Backspace | L+U |
| Delete | U+Y |
| Delete word (Ctrl+BSPC) | L+Y |
| ä / ö / ü (`"` then the letter) | A+E, O+E, U+E |
| ß (AltGr+S) | S+Space |

## Bad Wings v2 (bw2)

Same base layer, layers and combos as the swweeep (it uses
`config/base_36_key.dtsi` and `config/base_36_key_layers.dtsi`; its FUN layer is
in `config/bw2_layers.dtsi`).
Board and touchpad shield come from
[hazels-garage/zmk-bad-wings-2](https://github.com/hazels-garage/zmk-bad-wings-2).
Differences, since the bw2 is USB only:

- ESC (left thumb) is a plain key, there is no BT layer.
- FUN has the touchpad's right/middle click on the left half (left click is a
  tap on the touchpad):

```
FUN (right thumb)
·    ·    ·    ·    ·    | F12  F7   F8   F9   rst
·    ·    ·    ·    RCLK | F11  F4   F5   F6   F10
·    ·    ·    ·    MCLK | ·    F1   F2   F3   boot
```

## berylline

Board from [jcmkk3/zmk-keyboard-berylline](https://github.com/jcmkk3/zmk-keyboard-berylline)
on nice_nano_v2. Standalone keymap (`config/berylline.keymap`) with the
swweeep's layers and combos, minus the outer bottom keys and the ESC/TAB thumbs
(ESC is the G+D combo, TAB is on NAV). The left half is the central. BT keys sit
on the left half of the FUN layer.

```
Base — Aptmak
V    W    F    P    B    | J    L    U    Y    ;
R⌃   S⌥   T⌘   H⇧   K⌥r  | X⌥r  N⇧   A⌘   I⌥   O⌃
     C    G    D         |      M    ,;   .:
          '/▸NUM  SPC/▸NAV | E/▸SYM  ENT/▸FUN
```

```
FUN (right thumb)
CLR  boot ·    BT4  BT2  | F12  F7   F8   F9   F10
off  rst  NXT  BT3  BT1  | F11  F4   F5   F6   off
     PRV  ·    BT0       |      F1   F2   F3
```
`off` is soft off (hold 3s) on the lower pinky key of each half. The same key wakes
that half again (`config/berylline_<side>_pcb.overlay`, added via
`EXTRA_DTC_OVERLAY_FILE` in `build.yaml`).

NUM, NAV, SYM and the combos are the same as on the swweeep.

The shield's own pin lists don't match the v0.4 PCB, so
`config/berylline_<side>_pcb.overlay` overrides `kscan_faceup` with pins taken
from the PCB netlist (nice!nano face up on both halves). That matched the left
half; the right half is wired differently, so its list was measured on the built board.

## zilpzalp — Aptmak

```
Base
     W    F    P    B    | J    L    U    Y
R⌃   S⌥   T⌘   H⇧   K⌥r  | X⌥r  N⇧   A⌘   I⌥   O⌃
     C    G    D         |      M    ,;   .:
          '/▸NUM  SPC/▸NAV | E/▸SYM  ENT/▸FUN
```

```
NUM (left thumb)
     9    8    7    *    | +    7    8    9
0⌃   6⌥   5⌘   4⇧   /    | -    4    5    6    .
     3    2    1         |      1    2    3
                         | E    0
```

```
NAV (left thumb)
     INS  ↑    BSPC VOL- | VOL+ BSPC DEL  INS
⌃    ←⌥   ↓⌘   →⇧   MUTE | ←    ↓    ↑    →    TAB
     HOME PGDN END       |      HOME PGUP END
```

```
SYM (right thumb)
     `    "    °    {    | }    \    |    <
!    @    #    $    (    | )    &    *    %    ^
     ~    '    _         |      -    +    =
          [    ]         |
```

```
FUN (right thumb)
     ·    ·    ·    ·    | F12  F7   F8   F9
boot ·    ·    ·    ·    | F11  F4   F5   F6   F10
     ·    ·    ·         |      F1   F2   F3
```

**Combos**

| Combo | Keys |
|---|---|
| V | W+F |
| Q | F+P |
| Z | C+G |
| ESC | G+D |
| `-` | M+, |
| `/` | ,+. |
| `{` `[` `(` `<` | W+S, F+T, P+H, B+K |
| `>` `)` `]` `}` | J+X, L+N, U+A, Y+I |
| Caps word | H+N |
| Caps lock | W+Y |
| Backspace | L+U |
| Delete | U+Y |
| Delete word (Ctrl+BSPC) | L+Y |
| ä / ö / ü | A+E, O+E, U+E (`"` then the letter) |
| ß (AltGr+S) | S+Space |
