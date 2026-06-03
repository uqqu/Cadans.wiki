When creating assignments for events, a number of fields and options are available:  


### > Action

Defines what will be executed when this assignment is reached.  
If the assignment is an intermediate element in a chain, the action is executed on interruption or when explicitly specified.  

Actions can include:
- inserting a single character or full text (from a work email to a cherry pie recipe);
- simulating key presses;
- calling a function;
- for hold events, a special type `modifier` is also available.  

> There are also `disabled` and `default` types.
> These are useful in chains when you don’t need a custom action on interruption, but instead want either the key’s default behavior or no action at all.  
> When creating a new chain, intermediate elements without explicit assignments are automatically set to `default` for tap events, and `disabled` for holds.

##

The `key simulation` type accepts a string in [AHK format](https://www.autohotkey.com/docs/v2/KeyList.htm), with hexadecimal scancodes (see Alt tooltips), for example:  
`{SC01C}`, `+^{Left}`, `{End}{Shift down}{Home}{Shift up}{Backspace}`.  

##

When selecting the `function` type, an additional window opens with a set of predefined functions that can be used as-is – from simple everyday actions like “increment number under cursor”, “insert current date in format …”, “start auto-scroll”, or “stop music after a timer”, to external API calls such as “explain selected term from Wikipedia” or “weather forecast for city N”.  

There are also several functions for managing layers directly through assignments.  

You can define your own functions and call them directly as `function(parameters)` – no need to add them to the predefined list.

> String values for functions should be written *without* quotes, for example: `ExchRates(USD, RUB)`.  
> Characters like `,` and `[` in string values must be escaped with `\`.  
> For functions without parameters (or when using default function behavior), parentheses can be omitted, leaving just the function name – for example: `AutoScrollStart`.  

##

For the `modifier` type, you need to specify a number from `1` to `60`.  
The same modifier value can be assigned to different keys – they will all map to the same set of assignments.  

##

The `chord part` type cannot be set or removed manually.  
It is assigned automatically to hold events (**and may override an existing assignment**) for all involved keys when creating chords, and is removed automatically when chords are deleted.  

##

“Gesture trigger” is not a separate type – it can work together with any other assignment, or without one at all.  

##

### > Action on release

Located in a separate section. This action is triggered when the key is released.  

It can be used as an additional action or as part of more advanced logic.  
In terms of types and values, it works the same way as the main action.  

Like all assignment parameters, it belongs to the specific event it is defined for:  
**Release after a tap and release after a hold are two different cases** – only one of them will be triggered.  

##

### > Time before hold activation

A field where you can specify a custom delay before the hold event is triggered.  
If not set, the global value from settings is used.  

It can be specified in both **tap** and **hold** assignments.  
Within the same layer, if a paired assignment exists, the value is saved to both.  
At runtime, if tap and hold assignments come from different layers with different thresholds, the threshold defined in the hold assignment takes priority.

If there is no corresponding hold assignment, this setting has no effect.  

> Special case for chords:  
> If a hold threshold is specified, it is used as a confirmation time to prevent accidental triggers and resolve overlapping chords.  
> If not set, the chord event is triggered immediately when the keys match.

##

<details><summary>Chain settings (advanced)</summary>

### > In-chain behavior

For assignments used as part of a chain, two additional options are available:

- `instant` – the assignment’s action is executed immediately when the event is accepted, rather than on interruption.  
  The chain itself is not broken and can continue normally.  

  This option is used in the “playful” example from the chains section, where typing `d, a, m, n` triggers the final action on release (shows tooltip) while still producing all intermediate characters.  

  This option is configured per assignment.  

- `irrevocable` – prevents returning to the root level from this assignment, whether due to interruption or after reaching it as a final element.  
  Returning is still possible via other events (unless they are also marked as `irrevocable`).   

  This allows you to enter a deeper level once, perform multiple actions there, and only then return.  

  **Be careful not to lock yourself into a level.**  

##

### > Child assignment behavior

The most basic parameter – the _waiting time for a child event_.  
If no child event occurs within this time, the chain is interrupted.  

The result of the interruption (executing the action and returning to root) depends on the options described above.  
As with the hold threshold, if not specified explicitly, the global value from settings is used (300 ms by default).


The _“behavior for unassigned child events”_ option allows you to control what happens when a chain is interrupted by an event that has no assignment.  

By default, this is: _“execute the current action and return to root”_, after which the triggering event is processed from the root level.  

Alternative behaviors include:
- returning to the previous level instead of the root (search for assignment at the previous level);
- the same options without executing the current action;
- ignoring unassigned events entirely.  

> Ignoring events can be useful to filter out accidental inputs in longer chains.  
> However, when combined with `irrevocable`, it can completely lock you into a level.  
> Be careful with this combination, and **always** ensure there is a way to return to the root.  
> The interface will also request confirmation if you try to add an assignment with a similar combination.</details>

##

### > Gesture overlay settings

A cosmetic section, used when a key acts as a gesture trigger.  
Here you can configure the position of the hint text and separately customize three types of zones – corner, edge, and center/general zone.  

Each type of zone can have its own line color or color sequence, or a special value `random(n)`, which will pick a random color for each new gesture.  

If multiple colors are specified, or `random` with `n > 1` is used, you can also define the `gradient length` and whether it should be `cyclic`.  

Gesture overlay settings are defined in the **tap** assignment and applied from it.  
They can also be specified in the hold assignment, but are still stored in the tap.  
If no tap assignment exists, it is created automatically with default values.

##

### > Window rule

Each assignment can be limited to specific windows with the same rule syntax used by layers: process names, `c:` class rules, `t:` title regular expressions, predefined groups, nested refinements, and inversion with `-`.

By default, an assignment window rule is combined with the layer's window rule. For example, if a layer is limited to `browsers`, an assignment rule `t:GitHub` makes that assignment available only in browser windows whose title contains `GitHub`.

In browsers, the window title usually follows the active tab, so title rules can often be used for tab-specific behavior.

Start the assignment rule with `!` to ignore the layer's window rule for that assignment:

```text
!explorer.exe
```

Leave the field empty to follow only the layer rule.

##

### > Name in GUI

And the simplest option – how this assignment appears in the interface.  

If left empty, the action text will be shown.  
There are no hidden behaviors here – this is simply a way to improve readability, especially for more complex actions such as functions.  

For gestures, this field cannot be empty. If not specified, the action text will be used automatically.

##

https://github.com/user-attachments/assets/d0ebd374-b51b-4404-94bf-0b4216ec0f7c

_Note: Video from v0.8. System modifiers are no longer limited by type._
