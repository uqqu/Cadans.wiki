# 🚀 Events

> All animations and their frames are slowed down for clarity

### > Taps and holds

Basic events: one key – two actions.  

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/taphold.gif" width="400">


The hold trigger timing can be configured globally or set individually for each key.  

Tap/hold handling does not delay input. Events trigger on timer, on key release, or on subsequent input:  
- the base input is sent immediately on key release (0.04–0.08s – typical keydown–keyup timing during typing);  
- hold actions trigger as soon as the timer expires (as configured; typically 0.1–0.15s), regardless of how long the key continues to be held.  

> This only applies if a hold action is defined.  
> Otherwise, no extra checks are performed and the key behaves according to its tap assignment or just natively:

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/unassigned.gif" width="400">

##

### > Chords / combos

The next event type is chords. Simple: press the assigned combination – the event triggers.  

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/chords.gif" width="400">

Each key can participate in any number of chords.  
To resolve overlaps (`1+2` and `1+2+3`) and to prevent accidental triggers, an optional chord confirmation can be enabled, as in the example above.  

It follows the same hold logic: the chord is only accepted after a short hold.  
If the combination breaks during that time, it won’t trigger.  
If no confirmation time is set, the chord triggers immediately when the combination is matched.

##

### > Gestures

Any key can act as a trigger for another type of event – gestures.  
If gestures are assigned to a key, it automatically becomes a trigger without restricting other assignments.  

When held, it enters drawing mode: mouse movement leaves a trail, and upon release, the drawn shape is matched with the assigned gestures.  
If a match is found, the gesture event is triggered.  

If no movement occurs, the key behaves as if no gestures were assigned at all – as a tap, with hold branching, as part of a chord, as a modifier, or according to its default system behavior.  
The same applies if no gesture is recognized.  

Gestures are divided into 9 zones – 4 along the screen edges, 4 corner zones, and one central zone – based on where the drawing starts.  
This zoning can be adjusted or completely disabled in the settings.

Gestures for each zone are defined independently. When determining whether to activate gesture drawing, only gestures from the current zone (based on cursor position) are considered.  
If no gestures are defined for that zone, gesture drawing does not activate, and the key behaves according to its other assignments or system defaults.

The example below demonstrates zone-specific assignments – gestures are assigned to RMB in all zones except the center.  
As a result, behavior in the center remains system-default, while outside of it, 8 independent gesture groups become available. (mp4):

https://github.com/user-attachments/assets/1d3c148d-8408-46f2-87c9-88a7a4533e1c

> This example is part of the default preset, which you can use as-is or customize  

##

Also, each gesture has its own recognition options:
- rotation invariance;
- direction invariance (including reverse);
- sensitivity to the original gesture size;
- for closed shapes: starting-point independence along the path.

These options can be combined within a single gesture or across multiple gestures.  

Trigger keys also include visual settings for gestures: line color, gradient length and cycling, hint text position and its visibility during drawing. (mp4):

https://github.com/user-attachments/assets/1559d7d0-45ea-4503-865a-50629ccd3015

##

### > Custom modifiers

The last type of assignment is a modifier. It allows you to define new actions for **all** other events when they are used together with it.  
`q (hold) → ~`  
`[mod_1] + q → °`  
`[mod_1] + q (hold) → ¬`  

A modifier is a unique type of hold assignment and does not affect the tap behavior or assigned gestures of the same key.  
It applies instantly, without waiting for the hold threshold. The threshold only determines whether the key is treated as a tap:  
if the key is released quickly – it is treated as a tap; if held – the tap action is ignored (an attempt to use it as a modifier).  
If the modifier is used in at least one event, the key’s tap action will no longer trigger – regardless of the hold threshold.  

The program only intercepts combinations that you explicitly assign. For example, if you define `Alt[mod_1]+F4 → (some_action)`, it will override the system behavior and execute your custom action, while other combinations without explicit assignments will continue to work as usual – `Alt+Tab`, `Alt+Esc`, ….  

Modifiers can be combined with each other to create new assignments – `Alt[mod_1] + q → §`, `RMB[mod_2] + Alt[mod_1] + q → ∑`, in any combination you define.

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/modifiers.gif" width="400">

##

### > Event sources

In addition to the keyboard (including extra key rows), **mouse** events are supported on the same terms and with the same capabilities.  
They can also be part of chords, act as modifiers, have their own actions, holds, gestures, and transitions. They are not treated as a separate subsystem and can be used in the same way as keyboard events.  

There are only three exceptions:
- mouse scroll supports only trigger events, as it has no hold state by nature;
- for safety reasons, basic mouse button presses are not available at the **root** level **without** modifiers (gestures are still allowed);
- `Alt` and `Win` do not support _tap_ or _gesture_ assignments, ensuring full compatibility with standard system behavior.

Everything else is available without restrictions, in any combination, and with no hardware requirements.  
<br>

# 🗂️ Grouping and scope of assignments

### > Layers

All assignments are stored in separate files – layers, which can be configured independently and used to group assignments by categories and usage scenarios.  

Each layer’s active state can be toggled at any time, either through the interface or via assignments.  

Each active layer has its own priority, which is used to resolve conflicts between overlapping assignments for the same events.  

Switching layers or sets of layers can be part of your regular workflow:  
`\+1 → Toggle navigation layer`  
`\+2 → Disable all layers except *n*`  
`\+3 → Enable layer set *abc*`

##

### > Layouts

Assignments you add to a layer are global by default – they work as long as the layer is active, without additional conditions.  
However, you can extend this behavior by adding assignments for specific keyboard layouts – they only apply to those layouts.  
On each layer, you can define assignments for different layouts, and they always take priority over that layer’s global assignments.

For example, you can define a global assignment `Alt+o → ø`, and on the same layer add a layout-specific one – `Alt+o → ö`.  
This way, the event in the specified layout will have its own action, while all others will use the global one.  

You can also omit the global assignment entirely – in that case, the event will not be handled by the program on other layouts, and the default system behavior will remain.  

The number of layouts and assignments is not limited.  

[ru] `o (hold) → «`, `. (hold) → »`  
[en] `o (hold) → “`, `. (hold) → ”`  
[de] `o (hold) → „`, `. (hold) → “`  

> You can redirect assignments from one layout to another in the settings (`User` → `Layout aliases`).  
> This is useful if you use a non-standard keyboard layout, such as Colemak, but want to always use assignments created for qwerty, since assignments are bound to physical keys (scancodes), not to the characters they produce.

##

### > Window contexts

You can also set a window rule for each layer. A layer's assignments can be excluded from certain applications, or limited to a specific process, window class, title state, tab title, or predefined group.

This allows you to fine-tune the behavior of each event depending on the active window and layout - without having to think about it during use.

Layers without window rules apply everywhere.

Rules can use process names, `c:` for window classes, `t:` for title regular expressions, nested refinements, inversion with `-`, and predefined groups from the settings:

```text
browsers[t:Cadans]
explorer.exe[c:XamlExplorerHostIslandWindow]
-games
```

Individual assignments can also have their own window rules. By default, an assignment rule is applied together with the layer rule, narrowing where that assignment is available. If the assignment rule starts with `!`, it overrides the layer rule for that assignment.

For example, a browser-scoped layer can contain one assignment limited to `t:GitHub`, while another assignment can use `!explorer.exe` and work in Explorer independently of the layer's browser rule.

For convenience, processes can be grouped in the settings - `browsers=firefox.exe, chrome.exe, edge.exe, ...`.
Updating a group in the settings automatically affects all layers and assignments where it is used.

##

### > Assignment tree

All assignments are combined into a single tree based on the logic described above.  
For each active layer, layout, and process context, the final assignments are resolved with all priorities taken into account.

During runtime, the system simply moves through this prebuilt tree, where all of this logic is already resolved...  

### _“What tree”? Oh, right:_  
<br>

# 🔗 Event chains / sequences

Each assignment is not just an action – it also contains a nested table of assignments: keys, chords, and gestures. This table is structured the same way as the root level, but with its own assignment possibilities.

If no children are defined and the nested table remains empty, the assignment is considered final, and the behavior reduces to a simple `event = action`, without additional logic.  

If children are present, triggering the event transitions into its assignment table and continues along the chain until a final node is reached or the chain is interrupted.

An interruption occurs in two cases:
- if no new events happen within the waiting time (300 ms by default);
- if a new event cannot continue or complete the chain.

On interruption, the current assignment’s action is executed, and the system returns to the root level.  
If the interruption was caused by a new event with no matching assignment, it will be processed from the root after returning.

> This is the default behavior – but importantly, **all** of it can be customized to fit **any** use case.  

All chain logic and transitions are handled by the system – you don’t need to explicitly control when a chain resets, which action is final, or which one should start a new chain.  
You simply continue your input, and all transitions and interruptions are handled automatically according to the assignments you defined.

<details><summary>Detailed: how chain interruption works</summary>

This slowed-down example demonstrates two simple chains – `a, e → æ` and `n, ~ → ñ`, with no additional assignments.

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/chain_interruptions_detailed.gif" width="400">

Take a look at the sequence `a, n, ~`:
- `a` starts a chain – the system begins waiting for the next event;
- `n` interrupts it, since there is no assignment for `a, n`;
- …due to the interruption, the action of `a` is executed, and after returning to root, the system **immediately** starts a new chain from `n`;
- the final `~` completes the chain from `n`, triggering `ñ`, and the system returns to root again.  

No explicit reset actions were performed.  
No special handling was defined to execute the base `a`.  
No manual transition to a new chain was needed, even though `n` occurred during the previous one.  

We simply typed three characters, leaving all chain logic and transitions to the system.</details>

##

And of course, chains can use all types of events – from taps and holds to chords and gestures from different zones.  
The example below shows simple hold-based branching with control actions: two keys, two levels, one branch – up to 16 possible actions.

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/chains.gif" width="400">


There are no depth limits for chains – from something like Morse code to full word autocorrection, anything you can come up with.  

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/morse.gif" width="400">

Chains can consist of any event types, including chains made up entirely of chords or gestures. (mp4):

https://github.com/user-attachments/assets/c8595311-d7a6-46d7-a846-d1d9c4055fa7

> The only type that does not have its own transition is the modifier.  
> It plays the same logical role – opening new assignment fields – but within the current level.  
> And those assignments can introduce further transitions.

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/chain_with_chords.gif" width="400">

##

Even in this basic form, chains can already be considered an _advanced feature_.  
In practice, the vast majority of your assignments will likely be simple and standalone, without complex logic.  
But when needed – anything is possible.  

Each element in a chain can be configured in detail:
- waiting time for the next event;
- return-to-root behavior;
- 5 child-event behavior modes;
- intermediate action execution without breaking the chain.

Any behavior can be implemented.  
The example below shows a simple tap-based chain where all intermediate elements are executed (native behavior), along with an additional final action.  
A slightly playful example – but fully functional:  

<img src="https://raw.githubusercontent.com/uqqu/.other/refs/heads/master/readme_images/Cadans/chain_instant.gif" width="400">


> Each level of each chain is defined independently, and the same key can act differently at different levels – as a modifier, part of a chord, a simple tap, a gesture trigger, or a node with further transitions.  
> Each new level is a new, clean assignment space.  
>  
> `\[modifier]+e, \[tap], \[hold], chord[\+z+x], \+[gesture] → ƒ Start pomodoro timer`

##

Technical notes:

- Pressing `modifiers` and `chord keys` at non-root levels already pauses the interruption timer, even if the combination is not yet complete. In this case, the interruption will occur on key release.
- At runtime, when transitioning with a held `modifier`, if that key also has an assignment of the same type on the next level (even with a different value), its value is updated accordingly without requiring it to be released and pressed again:  
  - for example, `Alt[mod_1]+q, Alt[mod_2]+w → (some_action)` – if `Alt` is held through the transition, it acts as `1` on the first level and automatically becomes `2` on the next;
  - if no modifier assignment exists for the held key after the transition, it is reset and will not trigger any action on release;
- When building the structure for UI and runtime, child elements of identical assignments across layers are merged.  
For different assignments, the higher-priority one is selected, and only its children are used.  
- Special handling for `Shift` and `Ctrl` to preserve their native behavior when used as system modifiers with other keys:
  - taps trigger **only** on explicit press + release below the hold threshold;
  - interrupted taps and unrecognized gestures (no fallback to tap/hold) are discarded to preserve native behavior;
  - recognized gestures, chords, and holds behave without changes.