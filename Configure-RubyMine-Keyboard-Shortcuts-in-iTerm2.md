## Configure iTerm2 with RubyMine Hotkeys

### 1. iTerm2 Preferences -> Profiles -> Keys

  1. Remove entry for &#x2325;&#x2190;
  1. Remove entry for &#x2325;&#x2192;

  NOTE: The above steps are necessary to allow the &#x2325;&#x2190; and &#x2325;&#x2192; shortcuts in the next step to work.

### 2. iTerm2 Preferences -> Keys -> Key Bindings

  Add the following shortcuts:

  | Description | Keyboard Shortcut | Action | Code |
  | --- | --- | --- | --- |
  | Delete line | &#x2318; &#x232B; | Send Hex Code | 0x15 |
  | Delete word | &#x2325; &#x232B; | Send Hex Code | 0x17 |
  | Move to beginning of line | &#x2318; &#x2190; | Send Hex Code | 0x01 |
  | Move to end of line | &#x2318; &#x2192; | Send Hex Code | 0x05 |
  | Move one word left | &#x2325; &#x2190; | Send Escape Sequence | b |
  | Move one word right | &#x2325; &#x2192; | Send Escape Sequence | f |
