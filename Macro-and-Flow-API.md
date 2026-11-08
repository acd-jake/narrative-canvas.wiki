# Macro and Flow API

Narrative Canvas exposes an API for Foundry script macros. GMs can inspect the available Narrative Canvas scenes and their assets, control the presentation directly, or build a sequence of actions with a flow. This API controls the Narrative Canvas presentation; it does not change the active Foundry scene.

The API is available after Narrative Canvas has initialized:

```js
const api = game.modules.get("narrative-canvas").api;
```

Run the examples as **Script** macros with a GM account. All actions require a GM and return promises. Use `await` for a direct action or finish a flow with `await ...run()`. The examples use placeholder IDs and paths: replace them with values from your world. The API is available only in module versions that include the macro API.

## Find Scenes and Assets

Narrative Canvas scenes are separate from Foundry scenes. First list the available Narrative Canvas scenes, then open the Canvas and select one before looking up its assets:

```js
const api = game.modules.get("narrative-canvas").api;

console.log("Narrative scenes", api.getScenes());

await api.open();
await api.selectScene("scene-id");

console.log("Backgrounds", api.getBackgrounds());
console.log("Handouts", api.getHandouts());
console.log("Actors", api.getActors());
console.log("Audio", api.getAudio());
```

Inspect the browser console to find the IDs, paths and other details returned by these calls. Actors use Foundry Actor IDs; tracks use PlaylistSound IDs; playlist actions use Playlist IDs. Backgrounds and handouts accept their scene asset ID or image path. Selecting a scene also applies its automatic background and audio, if configured, as in the Director.

Queries return detached snapshots: changing a returned object does not change the presentation. Available queries are:

| Method | Result |
| --- | --- |
| `getScenes()` | All Narrative Canvas scenes. |
| `getScene()` | The current scene or journal asset source, or `null`. |
| `getState()` | The current presentation state. |
| `getBackgrounds()` | Backgrounds in the current scene. |
| `getHandouts()` | Handout images in the current scene or journal asset source. |
| `getOpenHandouts()` | Currently displayed handout overlays, including their overlay IDs. |
| `getActors()` | Actors available in the current scene or journal asset source. |
| `getStagedActors()` | Actors currently on the Visual Novel stage. |
| `getAudio()` | Audio entries in the current scene, including each track's `playState`: `playing`, `paused`, or `stopped`. |
| `getLayouts()` | Available actor and handout layouts and dialogue position modes. |

## Create a Flow

A flow runs its actions sequentially. Creating the flow does not execute its actions; `run()` starts it. Each step waits for the preceding action to complete before starting.

```js
const api = game.modules.get("narrative-canvas").api;

await api.flow()
  .open()
  .selectScene("scene-id")
  .background("background-id")
  .showHandout("handout-id", { x: 0.25, y: 0.5, size: 0.8, zIndex: 0 })
  .addActor("actor-id")
  .setSpeaker("actor-id")
  .setPlayerVisibility(true)
  .dialogue("Good evening.", { voice: true })
  .wait(5000)
  .narrate("The door opens.", { voice: false })
  .playAudio("track-id")
  .run();
```

`wait(milliseconds)` adds an explicit delay. It does not automatically wait for a line's reveal animation, speech, or audio playback to finish. Only one dialogue or narrator line is shown at a time, so add suitable delays between lines.

Flows stop on the first error. Earlier actions are not rolled back. Separate flows can run concurrently and may interleave; the same flow cannot be run twice at the same time.

### Pause, Resume, and Cancel

Keep a reference to a flow to pause or resume it. Pausing an active `wait()` also pauses its remaining time. To cancel, pass an `AbortSignal` to `run()`; cancellation interrupts a wait and prevents later steps, but does not undo or interrupt an action already in progress.

```js
const api = game.modules.get("narrative-canvas").api;
const controller = new AbortController();
const flow = api.flow().narrate("A moment later...").wait(10000).clearActors();
const running = flow.run({ signal: controller.signal });

flow.pause();
flow.resume();
// controller.abort(); // Cancel the remaining steps instead.

try {
  await running;
} catch (error) {
  if (!controller.signal.aborted) throw error;
}
```

## Control the Presentation Directly

All flow actions below are also asynchronous methods on `api`. Direct actions return their result where applicable, for example the overlay ID from `showHandout()`.

### Canvas and Scenes

| Method | Effect |
| --- | --- |
| `open()` | Open the GM's Narrative Canvas. |
| `close()` | Turn off the Canvas for all clients. |
| `setPlayerVisibility(true)` | Publish the Canvas to players. |
| `setPlayerVisibility(false)` | Hide the Canvas from players while keeping the GM's view open. |
| `selectScene(sceneId)` | Select a Narrative Canvas scene. Pass `null` to clear the selection. |

Open the Canvas before publishing it or starting audio. Visual presentation and voice output require the Canvas to be published to players. Foundry playlist audio is synchronized separately and can play while the visual Canvas is in preparation mode.

### Backgrounds and Handouts

```js
const api = game.modules.get("narrative-canvas").api;

await api.background("background-id");
const overlayId = await api.showHandout("handout-id", { x: 0.3, y: 0.5 });
await api.positionHandout(overlayId, { size: 0.9, zIndex: 0 });
await api.closeHandout(overlayId);
```

| Method | Effect |
| --- | --- |
| `background(idOrPath)` | Show a scene background. |
| `clearBackground()` | Clear the selected background; the configured fallback may still appear. |
| `showHandout(idOrPath, options)` | Open a scene handout, or update an already open one. Returns its overlay ID. |
| `positionHandout(idOrPathOrOverlayId, options)` | Move, resize or reorder an open handout. |
| `closeHandout(idOrPathOrOverlayId)` | Close an open handout; closing one that is not open is a no-op. |
| `closeAllHandouts()` | Close all handout overlays. |

All handout options are optional. `x` and `y` are normalized stage coordinates from `0` to `1`, with `0.5` at the center. `size` ranges from `0.25` to `1.5`. `zIndex` is a zero-based integer in the current open handout order, from back to front. Manual positions apply to the free handout layout; managed layouts arrange handouts themselves.

### Actors and Layouts

```js
const api = game.modules.get("narrative-canvas").api;

await api.addActor("actor-one-id");
await api.addActor("actor-two-id");
await api.orderActors(["actor-two-id", "actor-one-id"]);
await api.setSpeaker("actor-one-id");
```

| Method | Effect |
| --- | --- |
| `addActor(id)` / `removeActor(id)` | Add an available scene actor to the stage or remove a staged actor. |
| `clearActors()` | Remove all staged actors and clear the active speaker. |
| `orderActors(ids)` | Reorder staged actors. Omitted actors remain at the end. IDs must be unique and already staged. |
| `setSpeaker(idOrNull)` | Set or clear the active speaker. Setting an available actor as speaker also stages them. |
| `setVisualNovelVisibility(boolean)` | Show or hide the Visual Novel overlay for players. |
| `setActorLayout(idOrNull)` | Temporarily choose an actor layout; `null` restores the module setting. |
| `setHandoutLayout(idOrNull)` | Temporarily choose a handout layout; `null` restores the module setting. |
| `setDialoguePosition(modeOrNull)` | Temporarily choose the actor/dialogue position mode; `null` restores the module setting. |

Use `getLayouts()` to inspect the available layout IDs and modes. Adding an already staged actor or setting the current speaker again does not toggle them off. Removing an actor who is not staged is a no-op.

### Dialogue and Narration

```js
const api = game.modules.get("narrative-canvas").api;

await api.setSpeaker("actor-id");
await api.dialogue("(whispering) They are right behind us.", { voice: true });
await api.narrate("The corridor falls silent.", { voice: false });
```

| Method | Effect |
| --- | --- |
| `setDialogueEnabled(boolean)` | Enable or disable the dialogue system. |
| `dialogue(text, options)` | Send an actor line. Uses the active speaker unless `options.speakerId` is supplied. |
| `narrate(text, options)` | Send a narrator line without a speaker name. |
| `dismissDialogue()` | Dismiss the currently displayed line. |

Sending a line enables the dialogue system. Both line methods accept `voice` (default `false`) and `speedFactor`. Dialogue also accepts `speakerId` and a Polyglot `language` ID. A leading `(stage direction)` is passed to Talking Actors and omitted from the displayed line; a line consisting only of parentheses is treated as normal text.

Voice output requires the optional Talking Actors module and a Canvas published to players. Polyglot language handling requires the optional Polyglot module. The setting **Post spoken dialogue lines to chat** also applies to API speech.

### Audio

```js
const api = game.modules.get("narrative-canvas").api;

await api.open();
await api.selectScene("scene-id");
await api.setVolume(0.5);
await api.playAudio("track-id");
// Later:
await api.stopAudio("track-id");
```

| Method | Effect |
| --- | --- |
| `playAudio(trackId)` / `stopAudio(trackId)` | Start or stop a scene PlaylistSound. |
| `playPlaylist(playlistId)` / `stopPlaylist(playlistId)` | Start or stop a playlist group in the current scene. |
| `setVolume(volume)` | Set scene audio volume from `0` to `1`. |
| `setMuted(boolean)` | Mute or unmute scene audio without stopping playback. |

Starting audio requires the Director Canvas to be open. Starting a track or playlist stops other active scene audio, as in the Director. Tracks must reference existing Foundry PlaylistSound documents; playlist methods require a playlist group assigned to the current scene.

## Troubleshooting

- **The API is undefined:** Check that a Narrative Canvas version containing the macro API is enabled and that the world has finished loading.
- **An action requires a GM:** Run the script macro as a GM. Read-only queries do not change the presentation.
- **An asset is unknown or ambiguous:** Select the intended Narrative Canvas scene first and inspect the matching query results in the browser console. Use the exact ID or supported image path from the results.
- **A handout is not where expected:** Use normalized coordinates, not pixel values. Confirm the free handout layout is active; a managed layout controls positions itself.
- **Players do not see the presentation or hear speech:** Open and publish the Canvas. For speech, also enable Talking Actors and set `voice: true` on the line.
- **Audio will not start:** Open the Director Canvas, select the scene, and confirm the track or playlist is linked to an existing Foundry Playlist document.
- **A flow appears to skip a line:** A new line replaces the current line. Add a `wait()` long enough for the line to be displayed and, if applicable, spoken.