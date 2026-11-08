# Narrative Canvas

Narrative Canvas adds a Theatre of the Mind presentation stage to Foundry Virtual Tabletop. Game Masters can prepare reusable narrative scenes and present backgrounds, handout images, actors, dialogue lines and audio without changing the active Foundry scene.

For story-driven sessions, it offers an alternative to Foundry's usual map and tactical interface. The GM controls what players see and hear, presenting locations, characters, dialogue, handouts, and sound at the right moment. By bringing these controls together in one place, Narrative Canvas helps create an immersive roleplaying experience where the group can focus on the story instead of the technical setup.

This guide covers installation, configuration, scene preparation, Director Controls, the dialogue system with speech output, and the player experience. It describes the 0.14 feature set.

## Requirements

- Foundry Virtual Tabletop 14 or later within the module's supported version range.
- No specific game system is required. Pathfinder 2e and Call of Cthulhu 7e have adapters for system-specific behavior.
- Optional: [ACD Talking Actors](https://github.com/acd-jake/acd-talking-actors) to read dialogue lines aloud and [Polyglot](https://foundryvtt.com/packages/polyglot) for dialogue languages. Without them, only the corresponding dialogue controls are missing.

## Installation

### Install through Foundry

In Foundry Setup, open **Add-on Modules** and select **Install Module**. Search for **Narrative Canvas**, or select **Manifest URL** and enter:

```
https://github.com/acd-jake/narrative-canvas/releases/latest/download/module.json
```

After installation, open your world, go to **Manage Modules**, enable **Narrative Canvas**, and reload if Foundry prompts you to do so.

### Install from GitHub

Download `module.zip` from the [latest GitHub release](https://github.com/acd-jake/narrative-canvas/releases) and extract it into Foundry's `Data/modules` directory. The resulting `narrative-canvas` folder must contain `module.json` at its root. Then enable the module in **Manage Modules** and reload your world.

## Configure the Module

Open **Game Settings → Configure Settings → Module Settings → Narrative Canvas**. The settings are grouped into General, Appearance, Journal and Dialogue system.

### General and appearance

- **Activation Permission Role** selects the minimum Foundry role for the module's activation control. The Scene Configurator is for GMs; players can view the Canvas only when the GM publishes it.
- **Canvas Background Color** sets the color behind the presentation when no image covers the stage. The default is black.
- **Default Background Image** is an optional fallback shown when no presentation background is selected.
- **Visual Novel Actor Image Height** controls staged actor image height relative to the stage. The default is 30%.
- **Visual Theme** chooses the default theme. The Director toolbar can temporarily change the theme for the current presentation.
- **Enable Toast Notifications** controls player notifications when their Canvas view opens or closes. Enabled by default.
- **Offer Character Sheets (Experimental)** enables or disables the character sheet dock. Disabled by default.
- **Fade Duration** sets transition duration in milliseconds. The default is 500 ms; set it to `0` to disable fades.
- **Log Level** controls diagnostic output: Off, Error, Warn, Info, Debug or Trace. The default is Warn.

### Journal

- **Journal Viewer Root Folder** limits the journals shown in the Director's Journal Viewer to a folder and its subfolders. This setting is local to each user.
- **Read-aloud sections in journals** selects the CSS class that marks read-aloud text: a preset for Call of Cthulhu 7e (`keeper-read-aloud`) or Pathfinder 2e (`narrative`), or a **Custom CSS class** without leading dot.

### Dialogue system

- **Name for unknown speakers** is shown when an actor's nameplate is hidden.
- **Dialogue text reveal** and **Narrator text reveal** choose whether text appears character by character, line by line or paragraph by paragraph.
- **Dialogue line / Narrator line text size (%)**: 100% is the theme's font size plus one third.
- **Maximum narrator line height (% of canvas height)**, **reveal and reading speed**, and **scroll speed for long text**.
- **Hold time: base and extra per line (seconds)** apply to dialogue and narrator lines.
- **Post spoken dialogue lines to chat** controls whether lines read aloud also appear in the chat.

The Scene Configurator's Tile Size slider is managed in the editor rather than the settings menu. Tile size, Director panel widths and section or list heights are saved locally for each user. The speaker highlight color is part of the selected theme.

## Themes

Narrative Canvas includes eight themes: Fantasy, Dark Fantasy, Science Fiction, Noir, Cyberpunk, Cosmic Horror, Western and Art Deco. Themes define colors, fonts, styles and frame artwork for subtitles, dialogue lines, handout captions and frames, actor nameplates and speaker highlights.

Choose the default in **Visual Theme** module settings. During a presentation, use the palette menu in the Director toolbar to switch themes temporarily for the GM and players. The temporary choice is not the saved default.

Additional themes can be added as directories under `themes/`. Each directory contains a `theme.json` and any required image assets; register the theme in the `narrative-canvas` flags in `module.json`.

## How Narrative Canvas Works

Narrative Canvas has three main parts:

- The **Scene Configurator** stores reusable scenes and their assets.
- The **Narrative Canvas** is the presentation stage. Its Director Controls let the GM choose and present scene assets.
- The **Player Canvas** is a passive view of the published presentation.

The GM can open the Canvas in **PREPARING** mode and arrange a presentation privately. Select **Publish to Players** to make its visual content available. Visual changes are synchronized while the Canvas is published. Audio playback is synchronized separately, so audio started from the Director can be heard even when the visual Canvas is not published.

Players do not receive the Scene Configurator or Director Controls. They can view the presentation and close it locally, but cannot change its content.

## Prepare Scenes in the Scene Configurator

Select **Token Controls → Open Narrative Scene Configurator**. Create scenes with the plus button, rename a scene by editing its title, or remove it with its delete control. Removing an asset from a scene does not delete the source document or file. Scenes, background and handout images, actors and audio entries can be reordered by dragging; playlist entries move as a group.

### Free and Journal-Linked Scenes

The Configurator can float independently or dock beside a Journal Entry sheet. If no journal is open when the Configurator is opened, it floats and shows all scenes. Scenes created in this mode are not linked to a journal.

To create scenes for a particular journal, open its Journal Entry sheet before opening the Configurator. The Configurator docks beside the journal and filters the scene list to scenes linked to it. Scenes created while docked are linked to that journal. When the journal closes, the Configurator returns to its previous floating position and restores its previous scene selection. If several journal sheets are open, activate the one you want the Configurator to follow.

When docked, the editor shows a **Journal Assets** shelf with actors and images referenced by that journal. Drag an asset from the shelf into the corresponding scene area.

### Background Images and Handout Images

Each scene has separate **Background Images** and **Handout Images** collections. Add an image with the plus button in the relevant section, or drag a supported journal image from Journal Assets into that section. Move an image tile between collections to change its role; its description settings move with it.

A background fills the stage behind actors and dialogue. A handout appears in front of the background as an overlay. A scene can contain several handouts, and the GM can open multiple handouts during a presentation.

Use an image's description control to enter rich-text content. Its visibility control determines whether the description appears during the presentation. Background descriptions appear on the stage; handout descriptions appear over their image.

Each scene can have one automatic background. Mark a background with the bolt control to display it whenever its scene is activated. Marking another background replaces the previous automatic selection.

### Actors

Drag Actor documents from Foundry's sidebar into the editor workspace. They are added to the scene's **Stage Actors** collection with their name and image. Use an actor's name control to decide whether its nameplate appears on stage.

The scene's actor collection defines which characters are available to the Director. It does not mean every actor appears as soon as the scene is selected; the GM chooses who appears using the actor carousel on the Canvas.

### Audio

Drag a Foundry Playlist Sound or Playlist into the audio area of the editor. Playlist entries appear as a group; individual sounds can also be added separately. Use an entry's preview control to audition it for the GM, and its remove control to take it out of the scene.

The bolt control marks an audio entry for automatic playback when its scene is activated. A scene can have one automatic audio selection. For a playlist, the selection applies to the playlist as a group. Starting a scene track or playlist stops other active scene audio. Foundry Playlists use Foundry's native synchronization.

## Open and Prepare the Narrative Canvas

Select **Token Controls → Open Narrative Canvas (Theatre of the Mind)**. Director Controls appear on the GM's Canvas, and the status indicator shows whether the presentation is PREPARING or LIVE.

In PREPARING mode, the GM can select a scene, choose images and actors, and arrange the stage without showing its visual presentation to players. Selecting a scene changes which assets are available in the Director Controls. It does not automatically clear the current background or close handout overlays.

If the selected scene has an automatic background, it is displayed when the scene is selected. If it has automatic audio, that selection starts as well. If no background is marked automatic, the existing background remains until the GM selects another one or resets it.

When no scene is active, selecting a journal in the Journal Viewer can provide actors and images referenced by that journal. This journal-based source does not provide scene backgrounds or audio tracks.

## Use the Director Controls

### Scene List and Journal Viewer

The left sidebar contains the scene list and Journal Viewer. Search the scene list by name, then select a scene to make its assets available to the Director. **Journal Only** filters the list to the selected journal. **Auto-activate first scene** determines whether the first visible scene is selected when a journal change filters out the active scene.

The Journal Viewer browses folders, journals and journal pages. Its contents are limited by **Journal Viewer Root Folder**. Use page navigation to browse a journal, then use an image's overlay control to show it on the stage without adding it to a scene. The Journal Viewer also has controls to increase or decrease page text size, and it can send text to the dialogue input (see [Dialogue and Speech Output](#dialogue-and-speech-output)).

The scene list, Journal Viewer and their sections can be collapsed independently. Drag their resize handles to adjust the left sidebar and its sections.

### Backgrounds and Handouts

The right-hand **Media & Audio** panel lists backgrounds and handouts assigned to the active scene. Select a background tile to display it. The file-picker control can select a background that is not part of the scene; this does not add the image to the scene's collection.

Select a handout tile to show it over the stage. Selecting an already open handout brings it forward. Drag a handout to reposition it, including partly beyond the stage edge, and use its resize handle to change its size. Its close button removes it from the current presentation. **Close All Handouts** closes all open handout overlays.

Use an image's caption control in the Director panel to show or hide its saved description. The image description belongs to the scene; opening or closing the overlay changes the current presentation. Image tiles wrap into additional rows when the panel has enough width. Drag the panel handle to resize it, or click the handle to collapse or restore the panel.

### Actors and the Visual Novel Overlay

Actors assigned to the active scene appear in the carousel along the bottom of the Director view. Select an actor card to add the actor to the stage or remove it. New actors are added alternately on the right (when an odd number is already shown) and on the left. Drag actors on the stage to reorder them. The actor carousel is a GM control; players see the actors on stage, not the carousel.

Use an actor's speech-bubble control to mark that actor as the active speaker. Select it again to remove the highlight. If the selected speaker is not already on stage, the module adds that actor. The active speaker is shown larger and highlighted while other staged actors are dimmed. Use the name control to show or hide the actor's nameplate. The remove control, or a right-click on the actor card, removes that actor from the stage.

The toolbar can remove all staged actors, or hide the Visual Novel overlay from players while keeping a dimmed preview for the GM.

### Dialogue and Speech Output

Switch the dialogue system on in the Director toolbar. A control row appears below the actor carousel:

- **Speaker**: an actor, or the narrator. It follows the active speaker; with no active speaker it is the narrator.
- **Voice toggle** (microphone, only with Talking Actors): read lines aloud.
- **Language** (only with Polyglot): the language of the line. Players who do not know it see scrambled text. The narrator uses the default language.
- **Text input**: **Enter** sends the line, **Shift+Enter** inserts a line break.
- **Speed**: a multiplier from ×0.5 to ×5, saved per user, that also adjusts the line currently shown.

Actor lines fade in with the theme's subtitle look and show the speaker's name on the top edge (or the unknown-speaker label when the nameplate is hidden). Narrator lines are centered on the screen without a name. While a narrator line is revealed, the part that is already shown is centered vertically in the narrator bar, so the first line or paragraph appears in the middle. Then the text scrolls as it fills the bar: short texts that fit completely end vertically centered, longer texts end at the bottom of the bar. Only one line is shown at a time; the send button stays locked until the line has completely faded out. A click on a line fades it out early for everyone. Long text is height-limited and scrolls automatically.

#### Speech output with Talking Actors

When the voice toggle is on and the canvas is released to the players, lines are sent to Talking Actors as `/talk {actor}` or, for the narrator, `/narrate`. The **Live badge** shows the state:

| Badge | Meaning |
| --- | --- |
| Voice on | Lines are read aloud. |
| Voice paused | Voice is on, but lines are read aloud only once the canvas is released to the players. |
| Voice off | Lines are only displayed. |

The module setting **Post spoken dialogue lines to chat** decides whether spoken lines also appear in the chat.

#### Stage directions

A text in parentheses at the start of a line is a stage direction for Talking Actors:

```text
(whispering, afraid of being heard) They are right behind us.
```

- The direction is passed on, for example as `/talk {actor} (whispering, afraid of being heard) They are right behind us.`
- It is never shown on the canvas, neither in dialogue nor in narrator lines.
- It only has an effect on the voice when speech output is active.
- If the line consists only of the parentheses, it is treated as normal text.

#### Sending journal text to the dialogue input

While the dialogue system is active, the Journal Viewer offers these ways to put text into the input field:

| Source | Action |
| --- | --- |
| Selected text | Right-click, then **Use selection as dialogue line** |
| Read-aloud section of the game system | Button in the block, or right-click the button |
| Direct speech in „…“, “…”, "…", »…« or «…» | Button behind the speech, or right-click the button. The quotation marks are removed. |

If a text in parentheses stands directly before the selection or the direct speech, for example `(angrily) „Get out!“`, and speech output is possible, two more controls are offered:

- A second button (masks icon) behind the direct speech.
- The context menu entry **Use selection with stage direction**, also available when right-clicking the buttons.

The text then appears in the input field as `(direction) text` and can be edited before it is sent.

Speech output is possible when all of the following apply: the dialogue system is active, the voice toggle is on, the canvas is released to the players and Talking Actors is active. Otherwise the stage direction controls are hidden.

#### Sending read-aloud text directly to the narrator line

Read-aloud sections have a second button (scroll icon) next to the existing one. It sends the text of the section straight to the narrator line without going through the input field. The same action is available as the context menu entry **Send directly to the narrator line**, on the buttons of a read-aloud section and on selected text. If the line is still being shown, the action is ignored.

When speech output is possible, the text is also read aloud with `/narrate` through Talking Actors. A leading text in parentheses is used as a stage direction, as described above.

The buttons of read-aloud sections are semi-transparent and become clearly visible when the pointer is over them.

The Journal Viewer has its own read-aloud controls. The Talking Actors read-aloud button and its context menu are therefore hidden in the Journal Viewer; in other journal windows they work as usual.

### Audio Controls

The Audio section lists tracks assigned to the active scene. Expand playlist entries to see their tracks and playback states. Use play/pause and stop buttons to control tracks or playlists. The **Now Playing** line identifies the active track or playlist track, and the master-volume slider adjusts the scene-audio volume controlled by the Director.

The Director's **Mute Audio** control silences scene audio independently of **Stop All Audio**. Muting does not stop playback; Stop All Audio stops scene tracks and playlists. Playlist playback uses Foundry's native synchronization.

Players have their own volume slider and mute control on the Player Canvas. These controls affect only that player's client and do not change the GM's or other players' volume.

### Character Sheets and Roll Toasts

With **Offer Character Sheets (Experimental)** enabled, moving the mouse to the bottom edge of the left third of the canvas slides in the tokens of player characters (all for the GM, only owned ones for players). Clicking a token opens or closes that character's sheet centered above the canvas; only one sheet is open at a time. The dock hides 2 seconds after the pointer leaves and stays visible while a sheet is open. A Director toolbar button lets the GM block or release character sheets for players; blocking closes the sheets players opened.

While the canvas is shown, rolls of actors appear as a chat card in the bottom right corner for 8 seconds (paused while hovered). Visibility follows the roll mode, and with Dice So Nice the card appears once the dice have settled.

### Canvas Toolbar and Layout

The toolbar provides controls to publish or hide the presentation, reopen player views, mute or stop audio, close all handouts, switch the dialogue system on or off, select a theme, reset the background and turn off the Canvas.

**Reset Background** clears the selected presentation background. If a Default Background Image is configured, that fallback image may appear instead. **Hide from Players** and **Turn Off Canvas** are different actions: hiding closes player views while leaving the GM's Canvas open; turning the Canvas off closes it for all clients.

Drag the resize handles to adjust the left and right sidebars. Click a handle to collapse or restore its panel. Section headers can collapse their contents, and dragging a section boundary changes its height along with the adjacent section. Panel widths and section or list heights are saved locally for the current user.

## Publish and End a Presentation

When the GM selects **Publish to Players**, the status changes to LIVE and players can open the Player Canvas. While it is live, visual changes are synchronized to players whose Canvas is open.

Select **Hide from Players** to close player views and return to preparation. The GM's Canvas remains open, so the GM can continue setting up before publishing again. **Reopen Narrative Canvas for players** reopens the view only for clients that dismissed it; players who still have it open are unaffected.

Select **Turn Off Canvas** to close the presentation for all clients. If the GM disconnects, the module ends the presentation.

## What Players See

Players see the presentation stage without Director panels. Depending on the GM's selections, it can show a background, staged actors and nameplates, handout overlays, visible image descriptions, dialogue and narrator lines, roll toasts and character sheets. Players cannot change those presentation elements.

Players hear scene audio started from the Director's audio controls and, when speech output is active, the voices of Talking Actors. Playlist audio uses Foundry's native Playlist synchronization. The audio slider and mute button on the Player Canvas affect only the local player's audio mix.

Each player can close the Canvas with the X button in its upper-right corner. This closes the view only on that player's client; the GM's publication remains live, and other players are unaffected. The player can reopen the view from Token Controls while the GM is still publishing it. The GM can also reopen views for players who dismissed them.

The visual Canvas is not visible to players in PREPARING mode. Publishing it is an explicit GM action.

## Example: Preparing a Tavern Scene

Create a scene named *The Lantern Room* in the Scene Configurator. Add a tavern background and mark it as the automatic background. Drag the relevant Actor documents into Stage Actors, then add a Foundry Playlist for the room's ambience and optionally mark it for automatic playback.

Open the Narrative Canvas and select *The Lantern Room*. The automatic background and audio selection are applied. Use the actor carousel to add the characters who should appear, set the current speaker and adjust nameplates. When ready, select **Publish to Players**.

Players see the tavern background and selected characters, with the current speaker highlighted. They do not see the scene editor, actor carousel or Director panels. Their audio volume and mute controls remain local to each client.

## Example: Revealing a Journal Clue

Open the relevant Journal Entry sheet, then open the Scene Configurator. It docks beside the journal. Create a scene while docked and drag a journal image from Journal Assets into Handout Images. You can also drag referenced actors into the scene so they are available during the presentation.

Open the Narrative Canvas, select the scene and choose the handout image in the right-hand panel. Reposition or resize the overlay as needed, then publish the Canvas. Players see the image as a foreground handout and cannot move or resize it.

For a one-time reveal, browse to the journal in the Director's Journal Viewer and show an image directly from its page. This displays the image without adding it to a scene.

## Example: Speaking a Line from a Journal

Switch the dialogue system and the voice toggle on and publish the Canvas. In the Journal Viewer, a passage reads `(coldly) „You are too late.“`. Select the speaker in the dialogue row, then click the masks button behind the quotation. The input field contains `(coldly) You are too late.`. Send it with Enter: players see *You are too late.* on the stage, and Talking Actors speaks it with the direction *coldly*.

## Troubleshooting

**Players cannot open the Canvas.** Confirm that the GM has opened the Canvas and selected Publish to Players. The player control is unavailable while the Canvas is unpublished.

**A player closed their view.** The player can reopen the Canvas from Token Controls while it remains published. The GM can also select Reopen Narrative Canvas for players.

**An image is not available in the Director panel.** Confirm that it was added to the active scene's Background Images or Handout Images collection. Selecting a file with the Director's file picker changes the current background but does not add the image to the scene.

**An image description is not shown.** Confirm that a description has been saved and its visibility control is enabled.

**A scene is missing from the editor.** When the Configurator is docked to a journal, it shows scenes linked to that journal. Close the journal to return to the full scene list.

**A journal asset is missing.** The Journal Assets shelf contains actors and images referenced by the active journal. Confirm that the correct Journal Entry is open and that it references the asset.

**A player cannot hear scene audio.** Confirm that the track was started from the Director's scene-audio controls and that the player's local volume is above zero and not muted. Playlist tracks use Foundry's native synchronization.

**The theme does not change.** Check the Director toolbar selection and confirm the default Visual Theme in Module Settings. A toolbar selection is temporary and does not change the saved default.

**Changes are not reaching players.** Confirm that the Canvas is published and active. Hide from Players closes player views but leaves the GM's Canvas open; Turn Off Canvas closes the Canvas for all clients.

**Lines are not read aloud.** Confirm that Talking Actors is active, the voice toggle is on and the Live badge does not show *Voice paused*; the canvas must be released to the players.

**The stage direction button or menu entry is missing.** They appear only when speech output is possible and a text in parentheses stands directly before the selection or direct speech, in the same paragraph.

**The text in parentheses is shown on the canvas.** Only a text in parentheses at the very start of the line is treated as a stage direction.

## Data and Localization

Scene definitions and their assets are stored in the world's Narrative Canvas settings. The GM's active presentation state is saved so selected scenes, backgrounds, handout overlays and staged actors can be restored. Journal Viewer selections and Director layout settings are saved locally for each user. Removing an image or audio entry from a scene does not delete its source file or Foundry document.

Narrative Canvas includes English and German translations. Foundry's language setting determines which translation is displayed.
