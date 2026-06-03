> All GUI elements have tooltips that appear when hovering while holding `Alt`.  
> If any tooltip feels unclear or incomplete, please [report it](https://github.com/uqqu/Cadans/issues).


GUI view with almost all built-in layers enabled:

<p align="center">
<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/gui_enabled_layers.png">
</p>

> The modified layout shown in the screenshot is not remapping – it is simply a [different keyboard layout](https://github.com/uqqu/qPhyx_layout).

##

### > Keyboard view

The main part of the interface is a keyboard view, with additional mouse buttons placed around the numpad, and a helper key showing the current modifier(-s) state.  

Each key displays all active assignments for tap events (top part of the key) and hold events (bottom part, if assigned), based on the current chain path.  

The outline color of a key indicates the assignment type.  
Additional markers show locally overridden settings, and counters in the corners indicate the number of child assignments (top for tap events, bottom for hold).  
All colors can be configured in the settings.  

If an event has multiple overlapping assignments across layers, only the highest-priority one is shown – exactly as it will be used at runtime.  

> Note: the interface shows global and layout-specific assignments separately, while runtime behavior is based on their merged result (with layout-specific assignments taking priority).

`LMB` and `RMB` on keys navigate through tap and hold events respectively.  
Basic navigation is also available using physical keyboard taps/holds.  

For modifiers, which do not have their own transition by design, `RMB`/hold toggles the modifier state itself, immediately affecting other assignments.  
Events that do not have own hold behavior, such as `part of chord` and mouse scroll, cannot be navigated via hold.

The special `Mod` key acts as an indicator of the current active modifier set, based on the internal representation `sum(modifier_value²)`.  
Pressing it resets all active modifiers.  
Active modifier values are shown individually in the top path bar and are also indicated by distinct outline colors on the corresponding modifier keys.  

Additional key rows (F13-24 keys and multimedia/office keys) can be enabled in the settings.  
Numpad key state separation can also be enabled there.  
Without separation, assignments follow the physical key; with it, they depend on the current NumLock state.

##

### > Transition path and adding assignments

<p align="center">
<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/gui_path.png">
</p>

At the top, the current chain / transition path is displayed.  
All levels are clickable – you can return to any of them (preserving the modifier state of that transition).

The transition event and modifier value (if present) are shown between levels:  
`➤` for taps, `▲` for holds, `▼` for chords, and `•` for gestures.

Assignments are added to the event at the current path.  
So, to add an assignment for `q` (more precisely, `sc016`), navigate to that event and use the buttons in the top-right corner to open the assignment creation/edit form.

The text next to the assignment buttons indicates the current action type with a single letter.  
The buttons themselves include indicators and counters, just like on the central view.  
Next to them are buttons for resetting the current assignment and all of its children.

> Transitions via taps and holds always display assignment buttons for both “base” events, so for simple assignments it does not matter which event was used to enter the level.
> However, all child assignments are shown and added strictly according to the current path.

Clicking an assignment button opens a form with all parameters from the previous section.

If the assignment is edited outside of a single-layer view, a dropdown appears at the top of the form to select the layer the assignment will be added to.

##

### > Layouts

Below the keyboard view, on the right side next to the settings button, there is a dropdown for switching layouts.  

In the interface, global and layout-specific assignments are shown **separately**, while at runtime they are merged – with layout-specific ones taking priority.  

All navigation and assignment creation happen for the layout currently selected in the list.  

Holding `Alt` on this dropdown list shows which layouts have child assignments at the current path.  

> If a layer appears empty where assignments are expected, check other layouts.

The layout list always includes global assignments, layouts installed in your system, and (if the corresponding option is enabled) layouts not present in the system but used in layers.  

##

### > Window contexts

The left dropdown, under the “arrows”, is used to select the window context.  

If window rules are set on active layers or individual assignments, the list will include, in addition to the general context `*`, separate contexts derived from those rules.

A context is a runtime grouping of windows that end up using the same execution branches. It does not always directly correspond to window rules (this is expected).  

Selecting an item in this menu shows which assignments are applied for that context at runtime.  

In single-layer view/edit mode, this menu is disabled and simply displays the layer's window rule in its raw form.  

When a non-global context is selected, holding `Alt` shows which layers contributed to this context, with expanded process groups where possible.

##

### > Chords

The bottom-right list shows chords assigned at the current path. Clicking any of them will also highlight the corresponding keys on the keyboard view.  

Along with the key/button combination and assigned action, the list also shows the number of child assignments (if any), as well as the layers the chord is defined on.  

To add a new chord, click the corresponding button, select the desired combination in the interface or on your keyboard/mouse, and press `Save` to proceed to assignment setup.  

For chords, the hold time parameter defines the “confirmation” delay before the event is accepted.

To navigate into a chord and view or add child assignments, double-click it in the list.  

##

### > Gestures

The bottom-center list shows gestures assigned at the current path. The last event in the current path acts as the “trigger”.  
Gestures cannot be added at the root level, under chords, or directly under other gestures – in these cases, there is no trigger.  

> Gestures are tied to the `tap` event, as drawing mode starts immediately on key press.  
> When navigating via `hold`, gestures are still shown in the list and can be modified, but this is simply the same list as for the `tap` transition.  
> The same applies to the `gesture overlay` settings in the forms – they belong to the `tap` assignment, but are also accessible via `hold`.

At levels where gestures cannot be added, the list shows trigger keys (if any), along with their modifiers and the number of gestures assigned to them.  

At other levels, only the gestures themselves are shown, along with:
- a short zone label;
- custom recognition options;
- number of child assignments;
- the layer the gesture is defined on.  

Holding `Alt` allows you to inspect all gesture parameters (non-default ones are marked with `>`), including inherited color from the parent.  

##

The buttons below the list allow you to preview the “reference” gesture or modify the assignment. Redrawing the gesture is not required when editing.  

When previewing, the gesture is displayed in the zone it was assigned to. The parent color is also applied.  

For gestures with the `bidirectional` and/or `any start point` options, the preview reflects these behaviors by choosing a random direction or position.  
If `scale impact` is non-zero, the gesture is shown at its original size; otherwise, it is displayed in a normalized (scaled-down) form.  

When editing an assignment, additional recognition options can be configured.  

The `any start point` option is only available for closed gestures (distance between the first and last points < 10% of total length).  
When enabled, the gesture is automatically smoothed to a unified start and end point.  

##

### > Layers

<p align="center">
<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/gui_layers.png" width="600">
</p>

The bottom-left list shows all layers. Technically, these are files and subfolders inside the `layers` directory, preserving the same structure.  

The checkbox toggles layer activity (`RMB` – enable with highest priority). Active layers display their relative priority.  
The `increase/decrease priority` buttons also support `RMB` – the layer is moved directly to the top or bottom.  

At the root level, the number of assignments for the current and other layouts is also shown for each layer (treating “global” individually).  
At other levels, assignments at the current path and the number of child assignments for base events are displayed – separately for each layer.  

Folders always show the number of nested layers.  

##

Above the list is a tag menu that lets you filter layers by their assigned tags.  
This is purely a visual feature – it does not affect layer activity.  
Selected tags are preserved between sessions.  

##

The `Meta` button allows you to edit the layer name (and path), its description (with `Alt`), tags, and most importantly – the layer's window rule.  

The rule applies to the entire layer:
- to enable the layer only in specific applications or window states - `app.exe`, `browsers[t:Cadans]`;
- to enable it everywhere except specified ones - `-app.exe`, `-games`.  

Rules can use process names, window classes with `c:`, title regular expressions with `t:`, nested refinements, inversion with `-`, and group names from settings. Changes to a group do not require updating layer or assignment rules that reference it.

Rules take effect immediately after saving.  

##

Double-clicking a layer switches to a separate view/edit mode.  

In this mode, assignments shown on the layout are taken only from the current layer – regardless of other layers’ activity.  
When adding or editing assignments, the form does not include a layer selection – the current layer is implied.  
The `root` level in the path is replaced with the layer name.  

You can return to the full active-layer view using the corresponding button below the list.  

##

The program includes several predefined layers that you can enable and test immediately  
(in another window – the interface intercepts events for transitions and other purposes).  

From typographic and language-specific symbols to gestures, an emoji keyboard, temporary keyboard layouts, control actions, and functions. There are also a couple of playful ones.  

If something catches your interest – use it as a starting point and adapt it to your needs.  
Or maybe you’ll create your own useful layer and want to share it?  

##

<details><summary>JSON Layer Format</summary>
<br>

> You don’t need to edit JSON directly – everything is available through the GUI.  
> This section is here for reference, if you’re curious how things work under the hood.

Each file represents a single layer and contains assignments grouped by layouts.

File structure:

> Values in square brackets indicate defaults.

```jsonc
// meta information: version, tags, description, window rule
{
  "<LAYOUT_ID>": [  // "0" – global assignments
    "gesture_options",  // string (color settings for child gestures)
    {  // scancode table
      "<scancode>": {
        "<modifier>": [
          "action_type",               // int (1-7)
          "value",                     // string
          "up_action_type",            // int (1-7) [1 – disabled]
          "up_value",                  // string [""]
          "is_instant",                // bool [false]
          "is_irrevocable",            // bool [false]
          "custom_long_press_time",    // int [0]
          "custom_next_key_time",      // int [0]
          "unassigned_child_behavior", // int (1-5) [4]
          "gui_shortname",             // string [""]
          "<nested>"  // gesture_options, scancodes{}, chords{}, gestures{}
        ],
        "<modifier + 1>": [  // assignment for hold event
          // ...
        ],
      },
    },
    {  // chord table
      "<chord_scancodes>": {
        "<modifier>": [
          // …same structure
        ],
      },
    },
    {  // gesture table
      "<pool+vectors>": {
        "<modifier>": [
          // …same structure
          // gesture_options here contains recognition settings
        ],
      },
    }
  ],
}
```
</details>

##

### > Assignment swapping

The first button to the right of the process selector switches the interface into swap mode `🔀`. In this mode, navigation and modifier toggling are disabled.  

You can swap assignments by dragging with the mouse or by pressing two physical keys sequentially. The swap includes all child events.  

> Only assignments inside the program are affected – the system layout remains unchanged.  
> Therefore, if you swap two keys with the `{Default}` action type, their visible “action” will not change. The swap still occurs – both keys simply continue to display their base value according to the layout.  

After making changes, you can save them.  
By default, only the swaps visible in the current view are saved – without applying them to other layouts or assignments hidden under modifiers.  

If you need a more global swap, open the dropdown next to the `Save` button and choose the appropriate option.  

Swaps are applied to all active layers.  
In single-layer view/edit mode, they apply only to that layer.  

##

While dragging an assignment button, all incompatible swap targets, according to constraints, are disabled.  

For example:
- a key with a tap or hold assignment, except a modifier, cannot be swapped with system modifier keys;
- a key with a hold assignment cannot be swapped with keys that do not support that event.

##

### > Copying and pasting assignments

The three buttons next to swap mode control the assignment clipboard. It is available only in layer edit mode.  

In the copy menu (`⧉`) three options are available:
- copy current view – only the currently visible assignments – **child assignments for the current path and modifier**;
- copy entire level – the current **tap** assignment and all its child assignments across **all modifiers** at the current path;
- copy extended level – everything from the previous option **+ the same for hold**.  

At the root level, the third option is unavailable (there is no “paired” event), and copying the entire level ignores the tap assignment (as it does not exist there).  

##

The copied view or level is placed into the clipboard, which can be opened via `👁`.  

In clipboard view mode, assignments cannot be added or edited, but they can be **swapped**.  

If an “extended level” was copied, switching between base events in the view is done via a dedicated button next to their assignments.  

##

If the clipboard contains assignments, the paste menu `📋` becomes available in layer edit mode.  

Three paste options are available:
- append – add only assignments from the clipboard that are not present in the current view;
- merge – paste all assignments from the clipboard, replacing conflicting;
- replace – completely clear the current view and insert all assignments from the clipboard, even if there are no conflicts.  

In all cases, the clipboard is preserved and updated:
- append – the clipboard retains only assignments that were not inserted (if all are inserted, it becomes empty);
- merge – all replaced assignments are moved into the clipboard;
- replace – the entire removed view is moved into the clipboard.  


> Paste ignores active modifiers in the current view – assignments are applied only to the current path.  ; TODO

##

### > Settings

Finally, you can configure global behavior and interface preferences in the settings `🔧`.

Here you can adjust everything from tap/hold timing and child-event timeouts to gesture colors and visual appearance.  

Also check what the indicator and outline colors represent, and change them if needed (the `Colors` tab).  

Before creating your first assignments, it is recommended to set the correct keyboard format (two-level Enter – `ISO`, otherwise – `ANSI`) and adjust the visual settings for comfort (the `GUI` tab: gui scale, reference height, font scale and name).  
