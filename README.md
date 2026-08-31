# Actor Chroma Outline for Unreal Engine 5 (UE5)

![Actor Chroma Outline](Image/ActorOutlinePlugin_Logo.png)

[简体中文](README_CN.md)

Actor Chroma Outline is a Blueprint-friendly Unreal Engine runtime plugin for adding colored outlines to gameplay Actors. Add the included component to an Actor, place one Setup Actor in the level, and control the effect from Blueprint or C++.

The plugin uses Unreal Engine Custom Depth, Custom Stencil, and an unbound post-process material. It includes five visible colors, timed color transitions, locking, events, and gameplay grouping.

## Compatibility

| Item | Value |
| --- | --- |
| Plugin version | `0.4.3` |
| Native Unreal Engine version | `5.4-5.8` |
| Declared platform | Windows 64-bit (`Win64`) |
| Module | `ActorChromaOutline` |
| Module type | Runtime |
| Loading phase | Default |
| Blueprint assets | 0 |
| User-facing C++ classes | 2 |

The repository files were reviewed statically for this documentation. Build and runtime verification must be performed in the target Unreal Engine installation.

## Features

- Five built-in outline colors: Blue, Green, Red, White, and Yellow.
- Blueprint-callable controls for setting, showing, hiding, locking, and unlocking outlines.
- Timed transitions from an initial color to a final color.
- Cancellation of a pending timed transition.
- Blueprint events for outline changes and completed timed transitions.
- Optional gameplay groups for categorizing outlined Actors.
- A level Setup Actor that applies the included outline post-process material.
- Optional automatic activation of Custom Depth with Stencil.
- No per-frame Tick in the outline component or Setup Actor.

## Included Files

The plugin includes:

- `UActorChromaOutlineComponent` — the Blueprint-spawnable runtime component.
- `AActorChromaOutlineSetupActor` — the level-wide post-process Setup Actor.
- `M_OutlineColored` — the outline post-process material.
- `MI_OutlineColored` — the default outline material instance.
- `T_Setup_Icon256X256` — the editor icon used by the Setup Actor.

No Blueprint assets are included. The Blueprint nodes are exposed by the C++ component.

## Installation from Fab

1. Sign in to [Fab](https://www.fab.com/) with your Epic Games account and open the Actor Chroma Outline product page.
2. Purchase the plugin, or add it to **My Library** if it is offered for free.
3. Open **Epic Games Launcher > Unreal Engine > Library**.
4. Find the plugin under **Fab Library** and click **Install to Engine**.
5. Select a supported installed Unreal Engine version and complete the installation.
6. Open your project and enable **Actor Chroma Outline** under **Edit > Plugins** if required.
7. Restart Unreal Editor when prompted.

If installation reports a `403` error or another connection error, verify the network connection and confirm that Fab and Epic Games Launcher can access their online services.

## Quick Start

### 1. Add the Setup Actor

Open the level that will use outlines. In the **Place Actors** panel, search for:

```text
Actor Chroma Outline Setup
```

Place one instance in the level. Its position does not affect the result because its Post Process Component is unbound.

### 2. Add the Outline Component

Open the Blueprint class for the Actor that needs an outline. In the **Components** panel, add:

```text
Actor Chroma Outline Component
```

Compile and save the Blueprint.

### 3. Set an Outline Color

In the Blueprint Event Graph, get the component and call:

```text
Set Outline Color
```

Choose `Blue`, `Green`, `Red`, `White`, or `Yellow`.

### Expected Result

When the Blueprint runs, all valid Primitive Components owned directly by that Actor render with the selected outline color. Calling `Set Outline Color` with `None`, or calling `Hide Outline`, disables the outline.

## Blueprint API

All callable nodes are under the **Chroma Outline** category.

| Node | Purpose |
| --- | --- |
| `Get Outline Color` | Returns the currently stored `EChromaColor`. |
| `Set Outline Color` | Immediately applies a new color. `None` disables the outline. |
| `Show Outline` | Restores the most recent visible color. |
| `Hide Outline` | Disables the outline while retaining the last visible color. |
| `Start Outline Timer` | Applies `Initial Color`, waits for `Seconds`, then applies `Final Color`. |
| `Cancel Outline Timer` | Cancels the timer created by `Start Outline Timer`. It does not change the current color. |
| `Lock Outline` | Prevents subsequent color and timed-transition changes. |
| `Unlock Outline` | Allows outline changes again. |

If `Start Outline Timer` receives a value of `0` or less for `Seconds`, it applies the final color immediately.

### Blueprint Events

| Event | When it runs |
| --- | --- |
| `On Outline Changed` | After a successful outline color change. |
| `On Outline Duration Finished` | After a timed transition successfully reaches its final color. |
| `Receive Outline Color Updated` | Blueprint override called whenever the stored outline color is reapplied. |

## Colors and Stencil Values

| `EChromaColor` | Default Stencil value |
| --- | ---: |
| `None` | 0 |
| `Blue` | 251 |
| `Green` | 252 |
| `Red` | 253 |
| `White` | 254 |
| `Yellow` | 255 |

The component writes the mapped value to the owning Actor's Primitive Components. The included post-process material reads the Custom Stencil value and draws the matching color.

## Gameplay Groups

`EChromaGroup` provides optional categories:

```text
None, Team, Enemy, Loot, Interaction, Neutral, Friendly,
Objective, Quest, Boss, NPC
```

`Outline Group` is classification data for project logic. The current plugin does not automatically change colors or behavior based on the selected group.

## Timed Outline Example

Use `Start Outline Timer` to display a temporary color:

```text
Initial Color: Yellow
Final Color: None
Seconds: 1.5
```

This displays a yellow outline for 1.5 seconds and then disables it. Starting another timed transition replaces the previous pending timer. `Cancel Outline Timer` stops the pending final-color change.

## Locking

After `Lock Outline` is called, `Set Outline Color`, `Show Outline`, `Hide Outline`, and `Start Outline Timer` cannot change the component state. Call `Unlock Outline` before requesting another change.

If the component becomes locked while a duration timer is already running, the timer cannot apply its final color while the component remains locked.

## Setup Actor

Place one `Actor Chroma Outline Setup` Actor in each level that uses the effect.

It performs the following work:

1. Creates an unbound Post Process Component.
2. Loads `MI_OutlineColored` as the default outline material.
3. Checks `r.CustomDepth` when **Force Custom Depth With Stencil** is enabled.
4. Sets `r.CustomDepth` to `3` only when it is not already `3`.
5. Adds the selected outline material to its Post Process Component.

The setup is reapplied during Actor construction and at `BeginPlay`. The Setup Actor does not write colors to gameplay Actors; each Actor's outline component writes its own Custom Depth and Custom Stencil state.

### Force Custom Depth With Stencil

The default value is enabled.

- Enabled: the Setup Actor checks `r.CustomDepth` and requests mode `3` when necessary.
- Disabled: the plugin does not change the console variable. Configure **Custom Depth-Stencil Pass** yourself so stencil values are available.

`r.CustomDepth` is an engine console variable for the running editor/game process. It is not stored as a per-level setting by this plugin.

## C++ Usage

Include the component header and call the same runtime API exposed to Blueprint:

```cpp
#include "ActorChromaOutlineComponent.h"

if (UActorChromaOutlineComponent* Outline =
        Actor->FindComponentByClass<UActorChromaOutlineComponent>())
{
    Outline->SetOutlineColor(EChromaColor::Yellow);
}
```

Timed transition example:

```cpp
Outline->StartOutlineTimer(
    EChromaColor::Red,
    EChromaColor::None,
    1.0f);
```

## Important Limitations

- The component updates valid Primitive Components owned directly by its Actor. It does not recursively manage separate Child Actor instances.
- The current release provides five fixed visible colors and their default stencil mappings.
- Gameplay groups are labels only; they do not automatically select a color.
- The current release does not provide built-in network synchronization. Multiplayer projects must synchronize outline state through their own gameplay code.
- The Setup Actor should exist in every level that needs the post-process effect.
- A project that already uses Custom Stencil values `251–255` must coordinate those values with this plugin.
- Other post-process effects, translucent materials, rendering paths, or project-specific Custom Depth settings can affect the visual result.

## Troubleshooting

### No outline is visible

- Confirm that one `Actor Chroma Outline Setup` Actor exists in the current level.
- Confirm that the target Actor has an `Actor Chroma Outline Component`.
- Confirm that the selected color is not `None`.
- Confirm that the Actor owns at least one valid Primitive Component.
- Confirm that Custom Depth with Stencil is enabled. Leave **Force Custom Depth With Stencil** enabled or configure the project manually.
- Check whether another system uses the same Custom Stencil values.

### `Show Outline` does not display anything

Call `Set Outline Color` with a visible color at least once. `Show Outline` restores the most recent visible color; it cannot restore a color when none has been recorded.

### Outline changes are ignored

- Check whether the component is locked.
- Confirm that the requested color has a valid stencil mapping.

### A timed transition does not reach the final color

- Check whether `Cancel Outline Timer` was called.
- Check whether the component became locked before the timer completed.

### Fab installation reports `403`

Check the network connection and confirm that Fab and Epic Games Launcher can access their online services.

## Documentation and Support

- Documentation and repository: <https://github.com/givecode/ActorChromaOutline>
- Issue tracker: <https://github.com/givecode/ActorChromaOutline/issues>

When reporting an issue, include the Unreal Engine version, operating system, reproduction steps, and related Output Log messages.

## Copyright

Copyright (c) 2026 haozena. All Rights Reserved.
