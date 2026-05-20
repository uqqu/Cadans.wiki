# Window contexts

Window contexts let you limit a layer to specific windows.

A context can match:

- a process name
- a window class
- a window title
- a predefined group
- nested combinations of all of the above

This is useful when the same event should behave differently in different applications, windows, tabs, panels, or other title states.

## 

By default, a layer is active everywhere.

If a layer has window rules, Cadans checks the currently active window and decides whether that layer should be active in the current context.

Context tracking is enabled only when at least one active layer uses window rules, automatically switches to a simplified tracking mode when no active rules contain title conditions, and relies on Windows event subscriptions rather than continuous polling.

Window rules are configured in the layer meta editing form.

The following sections describe what kinds of conditions can be used inside those rules.

## Process names

Use executable names as shown in Task Manager:

```text
firefox.exe
chrome.exe
explorer.exe
```

Process names are case-insensitive.

For explicit syntax, you can also use:

```text
p:firefox.exe
```


## Window class rules

Use the `c:` prefix to match a window class:

```text
c:XamlExplorerHostIslandWindow
```

This matches windows whose class is `XamlExplorerHostIslandWindow`.

A class can be used either as a standalone condition or as a refinement of another condition:

```text
explorer.exe[c:XamlExplorerHostIslandWindow]
```

This means:

```text
Explorer windows whose class is XamlExplorerHostIslandWindow
```


## Title rules

Use the `t:` prefix to match a window title using a regular expression:

```text
t:^Cadans|^GitHub
```

This matches windows whose title starts with `Cadans` or `GitHub`.

Title rules use [AutoHotkey regular expressions](https://www.autohotkey.com/docs/v2/misc/RegEx-QuickRef.htm) (PCRE-based syntax).

You can also refine a process or class with a title rule:

```text
firefox.exe[t:i)Cadans]
explorer.exe[t:^Task View$]
```

This means:

```text
Firefox windows whose title, by current tab, contains Cadans (case-insensitive)
Explorer windows whose title is exactly Task View
```

You can also refine refinements:

```text
explorer.exe[c:XamlExplorerHostIslandWindow[t:^Task View$]]
```

This means:

```text
process is explorer.exe
  and class is XamlExplorerHostIslandWindow
    and title is exactly Task View
```

Nested rules are useful when one process contains many different internal windows or panels.


## Inversion

Use `-` to invert a condition level.

`-firefox.exe` – all windows except Firefox

`firefox.exe[-t:Google]` – Firefox windows, excluding titles containing Google

`-firefox.exe[t:Google]` – all windows, except Firefox windows whose title contains Google

`-firefox.exe[-t:Google]` – all windows, except Firefox windows whose title does NOT contain Google (in other words: Firefox windows with Google in the title still match)


## Multiple conditions

Layer rules can contain multiple independent conditions separated by commas:

```text
c:XamlExplorerHostIslandWindow, firefox.exe[-t:Google|Yahoo], t:^Total Commander
```
```text
-explorer.exe[t:File Explorer$], -browsers[-firefox.exe, -chrome.exe], -games
```

Do not mix inversion on the same level.  
Either all conditions are normal, or all are inverted, within a single level.


## Groups

You can define reusable groups in the settings and use them inside window rules.

Example:

```text
browsers = firefox.exe, chrome.exe, msedge.exe, opera.exe, vivaldi.exe
```

Then a layer rule can simply be:

```text
browsers
```

or:

```text
-browsers
```

Groups can also be refined:

```text
browsers[t:Cadans]
```

Meaning:

```text
browser windows whose title contains Cadans
```

This is equivalent to:

```text
firefox.exe[t:Cadans], chrome.exe[t:Cadans], …
```

Inverted refinements also work:

```text
browsers[-t:i)Google]
```

Meaning:

```text
browser windows whose title does NOT contain Google
```

Groups use the same syntax as ordinary rules and may themselves contain refinements:

```text
browsers = firefox.exe[-t:Google], chrome.exe[-t:Yahoo], …
```

Use caution when refining groups that already contain refinements.

You can also use refinements to exclude items from a group:

```text
browsers[-firefox.exe]
```

Treated directly as `browsers without firefox`:

```text
chrome.exe, msedge.exe, opera.exe, vivaldi.exe
```


## Empty rule

Just leave the rule empty to keep the layer active everywhere.


## Display in the GUI

In the context dropdown, Cadans may compress matching process sets back into their group names when possible.

For example, all browser processes in the one context will be displayed just as `browsers`.

Refinements like `browsers[-t:Google]` are preserved.

Hold `Alt` over the selected context to see the fully expanded form.

##

Contexts with identical runtime behavior are merged into a single displayed context.

Conversely, a single layer rule may split into multiple visible contexts depending on how other layers interact with it.

Example:

```text
layer1_rule = browsers
layer2_rule = browsers, games
```

Displayed contexts:

```text
browsers (layer1 & layer2)
games (layer2)
```

With `Alt` you can see which layer rules formed the current context.


## Notes

Window contexts are based on the currently active foreground window.

Cadans tracks foreground changes, title changes, and some additional window events to handle special Windows UI transitions such as Task View, Explorer panels, and the taskbar.

Some Windows shell elements are not ordinary application windows, so their process/class/title values may look unusual.