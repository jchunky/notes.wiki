## Configure iTerm2 with RubyMine Hotkeys

### 1. iTerm2 Preferences -> Profiles -> Keys

  1. Remove entry for <kbd>option</kbd> <kbd>&larr;</kbd>
  1. Remove entry for <kbd>option</kbd> <kbd>&rarr;</kbd>

  NOTE: The above steps are necessary to allow the corresponding shortcuts in the next step to work.

### 2. iTerm2 Preferences -> Keys -> Key Bindings

  Add the following shortcuts:

  | Description | Keyboard Shortcut | Action | Code |
  | --- | --- | --- | --- |
  | Delete line | <kbd>command</kbd> <kbd>delete</kbd> | Send Hex Code | 0x15 |
  | Delete word | <kbd>option</kbd> <kbd>delete</kbd> | Send Hex Code | 0x17 |
  | Move to beginning of line | <kbd>command</kbd> <kbd>&larr;</kbd> | Send Hex Code | 0x01 |
  | Move to end of line | <kbd>command</kbd> <kbd>&rarr;</kbd> | Send Hex Code | 0x05 |
  | Move one word left | <kbd>option</kbd> <kbd>&larr;</kbd> | Send Escape Sequence | b |
  | Move one word right | <kbd>option</kbd> <kbd>&rarr;</kbd> | Send Escape Sequence | f |
