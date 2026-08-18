Welcome to the direct-key-handler wiki!

# Key Chord Tokens

A key chord token is a combination of optional modifier prefixes plus a base KeyName.

## Modifiers

| Modifier    | DKH Prefix  | IBM PC             | Mac              | kitty | X11 Mask or KeySym   | ISO Shift     |
| ----------- | ----------- | ------------------ | ---------------- | ----- | -------------------- | ------------- |
| None        |             |                    |                  |     0 | 0 None               | Level 1       |
| Shift       | S-          | ⇧ Shift+           | ⇧ shift          |     1 | 1 ShiftMask          | Level 2       |
| CapsLock    |             | Caps Lock          | caps lock        |    64 | 2 LockMask           |               |
| Control     | C- or ^     | Ctrl+              | ⌃ control        |     4 | 4 ControlMask        |               |
| Mega        | M-          | Alt+               | ⌥ option         |     2 | 8 Alt (Mod1Mask) **  |               |
| Micro       | m-          | ⎇ N/A             | ⎇ N/A            |    32 | 8 Mod1Mask (Meta) ** |               |
| NumLock     |             | NumLock            | ⌧ clear          |   128 | 16 Mod2Mask          |               |
| ScrollLock  |             | ScrollLock         |                  |       | 32 Mod3Mask          |               |
| Super       | s-          | ❖/⊞ System         | ⌘ command        |     8 | 64 Mod4Mask          |               |
| Glyph       | G-          | AltGr+ (Right Alt) | N/A              |  256* | 128 Mod5Mask         | Levels 3 & 4  |
| Hyper       | H-          | Both Alts/Ctrls/Systems | Both Option/Ctrls/Cmds |    16 | Hyper_L or Hyper_R   |               |
| KanaLock    |             |                    |                  |       |                      |               |
| HangulLock  |             |                    |                  |       |                      |               |
| Pad         | P-          | Numeric Keypad     | Numeric Keypad   |       |                      |               |
| Pad Archaic | p-          |                    | N/A              |       |                      |               |

Canonical Spelling Order: C-G-M-m-S-s-H-P-p-^KeyName, but when "G-" is used, the Glyph (provided by the host OS) itself is given in place of the ordinary KeyName.

      * We accept a kitty protocol unofficial extension where kitty modifier
        bitmask 256 indicates an AltGr shifted character.

     ** Under X11 on an IBM/PC, where there isn't a native "Meta" key, "Alt"
        is frequently mapped to Mod1Mask.

## Regular Keys

KeyNames are given for each applicable Row / Column location:

|       | -6 | -5 | -4 | -3 | -2 | -1 |  0 | +1 | +2 | +3 | +4 | +5 | +6 | +7 | +8 |
| ----- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Row-2 |    |  ` |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |  0 |  - |  = |    |
| Row-1 |    |    |  q |  w |  e |  r |  t |  y |  u |  i |  o |  p |  [ |  ] | \\ |
| Row-H |    |    |  a |  s |  d |  f |  g |  h |  j |  k |  l |  ; |  ' |    |    |
| Row+1 |    |    |  z |  x |  c |  v |  b |  n |  m |  , |  . |  / |    |    |    |

## Shifted Keys

When a Shifted Key is in a chord, its shifted symbol takes the place of the "S-" modifier prefix.
KeyNames are given for each appliacble Row / Column location:

|       | -6 | -5 | -4 | -3 | -2 | -1 |  0 | +1 | +2 | +3 | +4 | +5 | +6 | +7 | +8 |
| ----- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Row-2 |    |  ~ |  ! |  @ |  # |  $ |  % |  ^ |  & |  * |  ( |  ) |  _ |  + |    |
| Row-1 |    |    |  Q |  W |  E |  R |  T |  Y |  U |  I |  O |  P |  { |  } | \| |
| Row-H |    |    |  A |  S |  D |  F |  G |  H |  J |  K |  L |  : |  " |    |    |
| Row+1 |    |    |  Z |  X |  C |  V |  B |  N |  M |  < |  > |  ? |    |    |    |

## Special Keys and Modifiers in Context

Diagram for quick reference, but check facts below.

|       | -6    | -5 | -4 | -3 | -2 | -1 |  0 | +1 | +2 | +3 | +4 | +5 | +6 |  +7 |  +8 | +9 |
| ----- | ----- | -- | -- | -- | -- | :--: | :--: | :--: | :--: | -- | -- | -- | -- | -- | -- | -- |
| Row-3 | Escape | F1 | F2 | F3 | F4 |    | F5 | F6 | F7 | F8 |    | F9 | F10 | F11 | F12 | Power |
| Row-2 |       |  ` |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |  0 |  - |  = | Yen | Delete |
| Row-1 | Tab   |    |  q |  w |  e |  r |  t |  y |  u |  i |  o |  p |  { |  } | \| |
| Row-H |       |    |  a |  s |  d |  f |  g |  h |  j |  k |  l |  : |  " | Zig | Return |
| Row+1 |  S-   | Zag |  z |  x |  c |  v |  b |  n |  m |  < |  > |  ? | Ro | Up |  S-    |

| Row+2  | (fn)  |  ^  | M-  | s-  |     | Space |      | s- | G- | Left | Down | Right |    |
| ------ | ----- | --- | --- | --- | --- | ----- | ---- | -- | -- | ---- | ---- | ----- | -- |
| Row+2J |       |     |     |   | Muhenkan | Space | KanaLock   | Henkan |     |       |    |
| Row+2K |       |     |     |   |    Hanja | Space | HangulLock |        |     |       |    |

## The Numeric Keypad

The status of NumLock determines whether the keypad is in Application Mode (off) or Numeric Mode (On):

| Off:  |  Col 1    | Col 2   | Col 3      | Col 4   |    | On:   | Col 1 | Col 2  | Col 3 | Col 4    |
| ----- | --------- | ------- | ---------- | ------- | -- | ------| ----- | ------ | ----- | -------- |
| Row-2 |  P-=      | P-/     | P-*        | P-Minus |    | Row-2 | P-=   |  P-/   | P-*   | P-Minus  |
| Row-1 |  P-Home   | P-Up    | P-PageUp   | P-Plus  |    | Row-1 | P-7   |  P-8   | P-9   | P-Plus   |
| Row-H |  P-Left   | P-Begin | P-Right    | p-,     |    | Row-H | P-4   |  P-5   | P-6   | p-,      |
| Row+1 |  P-End    | P-Down  | P-PageDown | p-=     |    | Row+1 | P-1   |  P-2   | P-3   | p-=      |
| Row+2 |  P-Insert | P-,     | P-Delete   | P-Enter |    | Row+2 | P-0   |  P-,   | P-.   | P-Enter  |

The lock cap itself is not a key. Pressed alone — with no modifier but the pad's
own — DKH eats it, flips the lock, and reports the new state to whoever asked
for it, so a UI can show an indicator even on a Mac, where the OS keeps no such
latch. Pressed WITH a modifier it is the KeyName "Clear", which is a binding
worth having; the state is not.

The "P-" and "p-" prefixes fallback to each other unless they are separately bound.

    - "P-," is a bottom row separator comma from PC98.
    - "p-," is the separator comma above Enter on the DEC LK201 and AS-400, and a comma in the same position is on some modern USB keypads.
    - "P-=" is the equal sign on the top row of the Numeric Keypad.
    - "p-=" is the equal sign above KeyPad enter on the AS-400.

## Events That Are Not Key Chords

Everything above names a key. DKH also reports things that are not chords, and
they share one shape so a consumer can learn the vocabulary once.

### Event Suffixes

| Suffix    | Meaning                                                     |
| --------- | ----------------------------------------------------------- |
| (none)    | A press. The plain name IS the press.                       |
| :Repeat   | The key is still down and the terminal said so again.       |
| :Release  | The key came up.                                            |

A release is reported under the name its PRESS was reported under, not one
derived again from the modifiers as they stand at release time — let go of
Control a moment before the letter and the two would otherwise not match. A
release for a key DKH never reported down is not sent at all.

### Modifier Keys Reporting Themselves

Under the kitty protocol's report_all_keys enhancement the modifier keys send
their own presses. They are named by side and by the letter their prefix uses:

| Event           | Meaning                                       |
| --------------- | --------------------------------------------- |
| LMod:S          | Left Shift went down                          |
| RMod:C          | Right Control went down                       |
| LMod:M:Release  | Left Mega came up                             |
| Mod:H           | A Hyper with no side to report                |

The letters are the prefix letters: S C M m s H G. The side leads because a
chord already carries which modifiers were held — a modifier reporting itself
is only worth hearing when the question is WHICH cap. A producer that cannot
tell the sides apart, or a modifier with only one key, reports "Mod".

Modifiers do not repeat: nothing has changed between one report and the next.

### Mouse

| Event                | Meaning                                            |
| -------------------- | -------------------------------------------------- |
| Mouse@x,y            | Where the pointer is. Sent before its action.      |
| MouseLeft            | Left button down (also MouseMiddle, MouseRight)    |
| MouseLeft:Release    | Left button up                                     |
| MouseDragLeft@x,y    | Motion with the left button held                   |
| MouseDrag@x,y        | Motion with NO button held (all-motion tracking)   |
| MouseScrollUp        | Wheel (also Down, Left, Right)                     |

Coordinates are 1-based, and are cells unless the terminal was asked for
SGR-Pixels, in which case they are pixels. A drag carries its position in the
name because a drag IS its position; everything else is preceded by Mouse@x,y.

Modifier prefixes apply as they do to keys: "C-M-S-MouseLeft". The mouse
encodings carry only Shift, Mega and Control.

The X10 encoding's release does not say which button came up. DKH remembers
which buttons it reported down and releases each of them by name, so there is
never a release naming no button.

### Terminal Replies

| Event      | Meaning                                                     |
| ---------- | ----------------------------------------------------------- |
| APC:body   | An Application Program Command reply, body verbatim         |
| DA1:params | A Device Attributes reply, parameters verbatim              |

## Special Keys without Control Codes

| KeyName   | Codepoint | Historic | Description                             |
| --------- | ----- | ------------ | --------------------------------------- |
| Space       |  32 | SPC          | Spacebar                                |
| FDel        | N/A |              | "Del" on an IBM PC Compatible Keyboard  |
| Insert      | N/A |              | "Ins" on an IBM PC Compatible Keyboard  |
| Enter       | N/A |              | Numeric Keypad Enter                    |
| Begin       | N/A |              | Numeric Keypad Begin (Application Mode "5") |
| Home        | N/A |              |                                          |
| End         | N/A |              |                                          |
| Zig         | N/A |              | ISO Extra Key Left of Return             |
| Zag         | N/A |              | ISO Extra Key Left of Z                  |
| Yen         | N/A |              | JIS Extra Key Between "=" and Delete     |
| Ro          | N/A |              | JIS Extra Key Left of Right Shift        |
| Henkan      | N/A |              | JIS Convert Phonetic Hiragana into Kanji |
| Muhenkan    | N/A |              | JIS Disable Convert to Kanji             |
| KanaLock    | N/A |              | JIS Toggles Hiragana / Roman (English)   |
| Hanja       | N/A |              | Convert Korean to Chinese Hanja          |
| HangulLock  | N/A |              | Toggles Korean Hangul / Roman (English)  |
| PageUp      | N/A |              |                                          |
| PageDown    | N/A |              |                                          |
| Up          | N/A |              | Arrow Up                                 |
| Down        | N/A |              | Arrow Down                               |
| Left        | N/A |              | Arrow Left                               |
| Right       | N/A |              | Arrow Right                              |
| CapsLock    | N/A |              |            |
| ScrollLock  | N/A |              |            |
| Clear       | N/A |              | Reported when NumLock is pressed with a Held Modifier |
| PrintScreen | N/A |              | SysRq                  |
| Pause       | N/A |              | Break                  |
| Menu        | N/A |              | Context Menu (Application Key)       |
| F1 F2 F3 F4     | N/A |          | Function Keys          |
| F5 F6 F7 F8     | N/A |          | Function Keys          |
| F9 F10 F11 F12  | N/A |          | Function Keys          |
| F13 F14 F15 F16 | N/A |        | Extended Function Keys   |
| F17 F18 F19 F20 | N/A |        | Extended Function Keys   |
| Power           | N/A |        | Probably invisible (Host's Power key) |

## Special Keys with Historic Control Key Equivalents

The "Same As" column gives equivalencies relevant for many historic Terminals.
If the Terminal supports the "kitty protocol", these are no longer conflated (see below.)

| KeyName     | Same As        | Codepoint | Historic | Description          |
| ----------- | -------------- | --- | -------- | -------------------- |
| Backspace   | ^H C-Delete    |   8 | BS       | Some Newer Terminals Swap with Delete    |
| Tab         | ^I             |   9 | HT       |                      |
| Return      | ^M             |  13 | CR       |                      |
| Escape      | ^[             |  27 | ESC      |                      |
| Delete      | ^8 C-Backspace | 127 | DEL      | Some Newer Terminals Swap with Backspace |

## Regular Control Codes

| KeyName | Codepoint | Desc    |    | KeyName | Dec | Desc     |
| ------- | --- | ------- | -- | ------- | --- | -------- |
| ^A      |   1 | SOH     |    | ^N      |  14 | SO       |
| ^B      |   2 | STX     |    | ^O      |  15 | SI       |
| ^C      |   3 | ETX     |    | ^P      |  16 | DLE      |
| ^D      |   4 | EOT     |    | ^Q      |  17 | DC1 XON  |
| ^E      |   5 | ENQ     |    | ^R      |  18 | DC2      |
| ^F      |   6 | ACK     |    | ^S      |  19 | DC3 XOFF |
| ^G      |   7 | BEL     |    | ^T      |  20 | DC4      |
| See Above |   8 | BS    |    | ^U      |  21 | NAK      |
| See Above |   9 | HT    |    | ^V      |  22 | SYN      |
| ^J      |  10 | LF      |    | ^W      |  23 | ETB      |
| ^K      |  11 | VT      |    | ^X      |  24 | CAN      |
| ^L      |  12 | FF      |    | ^Y      |  25 | EM       |
| See Above |  13 | CR    |    | ^Z      |  26 | SUB      |

## Historic Numeric Key Control Codes

The "Key Names" column gives KeyName equivalencies relevant for many historic Terminals.
If the Terminal supports the "kitty protocol", these are no longer conflated (see below.)

| Key Names | Conflated With  | Codepoint | Historic | Description   |
| --------- | --------------- | --------- | -------- | ------------- |
| ^@        | ^Space or ^2    |         0 | NUL      | Control+Space |
| Escape    | ^[ or ^3        |        27 | ESC      | Escape Key    |
| ^\        | ^4              |        28 | FS       |               |
| ^]        | ^5              |        29 | GS       |               |
| ^^        | ^6              |        30 | RS       |               |
| ^_        | ^/ or ^7        |        31 | US       |               |

## Additional Keys when "kitty protocol" is Enabled

| KeyName  | Codepoint | Difference                          |
| -------- | --- | ----------------------------------------- |
| ^H       |   8 | Distinct from Backspace                   |
| ^I       |   9 | Distinct from Tab                         |
| ^M       |  13 | Distinct from Return                      |
| ^`       | N/A | No longer a dead key or plain `           |
| ^~       | N/A | Distinct from Unshifted ^`                |
| ^1       | N/A | No longer a dead key or plain 1           |
| ^2 ^3 ^4 | N/A | Distinct from their Shifted Versions      |
| ^5 ^6 ^7 | N/A | Distinct from their Shifted Versions      |
| ^8       | N/A | Distinct from Delete (DEL/127)            |
| ^9       | N/A | No longer a dead key or plain 9           |
| ^0       | N/A | No longer a dead key or plain 0           |
| ^-       | N/A | Distinct from Shifted ^_                  |
| ^=       | N/A | No longer a dead key or plain             |
| ^; ^'    | N/A | No longer dead keys or plain symbols      |
| ^, ^.    | N/A | No longer dead keys or plain symbols      |
| ^/       | N/A | Distinct from Shifted ^? and ^_           |
| ^?       | N/A | Distinct from Unshifted ^/ and Shifted ^_ |
