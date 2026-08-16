Welcome to the direct-key-handler wiki!

# Key Tokens

## Special Key Names

## Special Keys without Control Codes

| KeyName   | Dec   | Historic   | Description                             |
| --------- | ----- | ---------- | --------------------------------------- |
| Space     |    32 | SPC        | Spacebar                                |
| FDel      |  ~127 | DEL        | "Del" on an IBM PC Compatible Keyboard  |
| Insert    |       |            | "Ins" on an IBM PC Compatible Keyboard  |
| Enter           | |            | Numeric Keypad Enter                    |
| Home            | |            |                                         |
| End             | |            |                                         |
| PageUp          | |            |                                         |
| PageDown        | |            |                                         |
| Up              | Arrow Up     |                                         |
| Down            | Arrow Down   |                                         |
| Left            | Arrow Left   |                                         |
| Right           | Arrow Right  |                                         |
| CapsLock        | | |
| ScrollLock      | | |
| NumLock         | | Pad Lock |
| PrintScreen     | | SysRq |
| Pause           | | Break |
| Menu            | | Context Menu Key |
| F1 F2 F3 F4     | | Function Keys |
| F5 F6 F7 F8     | | Function Keys |
| F9 F10 F11 F12  | | Function Keys |
| F13 F14 F15 F16 | | Extended Function Keys |
| F17 F18 F19 F20 | | Extended Function Keys |

## Special Keys with Control Codes

| KeyName     | Same As | Dec | Historic | Description          |
| ----------- | ------- | --- | -------- | -------------------- |
| Backspace   | ^H ^8   |   8 | BS       |                      |
| Tab         | ^I      |   9 | HT       |                      |
| Return      | ^M      |  13 | CR       |                      |
| Escape      | ^[      |  27 | ESC      |                      |
| ^Backspace  |         | 127 | DEL      |                      |

## Regular Control Codes

| KeyName | Dec | Desc    |    | KeyName | Dec | Desc     |
| ------- | --- | ------- | -- | ------- | --- | -------- |
| ^A      |   1 | SOH     |    | ^N      |  14 | SO       |
| ^B      |   2 | STX     |    | ^O      |  15 | SI       |
| ^C      |   3 | ETX     |    | ^P      |  16 | DLE      |
| ^D      |   4 | EOT     |    | ^Q      |  17 | DC1 XON  |
| ^E      |   5 | ENQ     |    | ^R      |  18 | DC2      |
| ^F      |   6 | ACK     |    | ^S      |  19 | DC3 XOFF |
| ^G      |   7 | BEL     |    | ^T      |  20 | DC4      |
|         |   8 |         |    | ^U      |  21 | NAK      |
|         |   9 |         |    | ^V      |  22 | SYN      |
| ^J      |  10 | LF      |    | ^W      |  23 | ETB      |
| ^K      |  11 | VT      |    | ^X      |  24 | CAN      |
| ^L      |  12 | FF      |    | ^Y      |  25 | EM       |
|         |  13 |         |    | ^Z      |  26 | SUB      |

## Historic Numeric Key Control Codes

| KeyName            | Dec | Historic | Description   |
| ------------------ | --- | -------- | ------------- |
| ^@ or ^2           |   0 | NUL      | Control+Space |
| ^[ or ^3 or Escape |  27 | ESC      | Escape Key    |
| ^\ or ^4           |  28 | FS       |               |
| ^] or ^5           |  29 | GS       |               |
| ^^ or ^6           |  30 | RS       |               |
| ^_ or ^7           |  31 | US       |               |

## When "kitty protocol" is Enabled

| KeyName  | Dec | Difference                           |
| -------- | --- | ------------------------------------ |
| ^H       |   8 | Distinct from Backspace              |
| ^I       |   9 | Distinct from Tab                    |
| ^M       |  13 | Distinct from Return                 |
| ^`       |     | No longer a dead key or plain `      |
| ^~       |     | Distinct from Unshifted ^`           |
| ^1       |     | No longer a dead key or plain 1      |
| ^2 ^3 ^4 |     | Distinct from their Shifted Versions |
| ^5 ^6 ^7 |     | Distinct from their Shifted Versions |
| ^8       |     | Distinct from BS (8)                 |
| ^9       |     | No longer a dead key or plain 9      |
| ^0       |     | No longer a dead key or plain 0      |
| ^-       |     | Distinct from Shifted ^_             |
| ^=       |     | No longer a dead key or plain        |
| ^; ^'    |     | No longer dead keys or plain symbols |
| ^, ^.    |     | No longer dead keys or plain symbols |
| ^/       |     | Distinct from Shifted ^? and ^_      |
| ^?       |     | Distinct from Unshifted ^/ and Shifted ^_ |
