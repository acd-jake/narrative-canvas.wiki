# Narrative Canvas

Narrative Canvas adds a Theatre of the Mind presentation stage to Foundry Virtual Tabletop. Game Masters can prepare reusable narrative scenes and present them independently of the active Foundry scene. A presentation can include backgrounds, handout images, actors and audio.

This guide explains installation and configuration, how to prepare scenes, and how to use the Director Controls during a game. It also describes what players see when the Canvas is published.

## Requirements

Narrative Canvas requires Foundry Virtual Tabletop 14 or a later version within the module's supported version range. It does not require a particular game system.

## Installation

### Install through Foundry

In Foundry Setup, open **Add-on Modules** and select **Install Module**. Search for **Narrative Canvas**, or select **Manifest URL** and enter:

`https://github.com/acd-jake/narrative-canvas/releases/latest/download/module.json`

After installation, open your world, go to **Manage Modules**, enable **Narrative Canvas**, and reload the world if Foundry prompts you to do so.

### Install from GitHub

Download `module.zip` from the latest [GitHub release](https://github.com/acd-jake/narrative-canvas/releases) and extract it into Foundry's `Data/modules` directory. The resulting `narrative-canvas` folder must contain `module.json` at its root. Then enable the module in **Manage Modules** and reload your world.

## Configure the Module

Open **Game Settings → Configure Settings → Module Settings → Narrative Canvas** to review the available settings.

**Activation Permission Role** selects the minimum Foundry role used by the module's activation permission check. The Scene Configurator is available to GMs, and player access to the Canvas still depends on the GM publishing it.

**Canvas Background Color** sets the color visible behind the presentation when no background image covers the stage. Its default is black. **Default Background Image** is an optional fallback image used when no presentation background is selected.

**Visual Novel Actor Image Height** controls how large staged actor images appear relative to the stage; its default is 30% of the stage height. **Active Speaker Highlight Color** sets the highlight used for the current speaker; the default is gold.

**Journal Viewer Root Folder** limits which journals appear in the Director's Journal Viewer to a selected folder and its subfolders. This setting is local to each user.

**Enable Toast Notifications** controls whether players receive a notification when their Canvas view opens or closes. Notifications are enabled by default. **Fade Duration** sets the duration of visual transitions in milliseconds. Its default is 500 ms; set it to `0` to disable fades.

The Scene Configurator's **Tile Size** slider is not part of the global settings menu. It changes the asset tile size for the current user only. Director panel sizes and layout are also saved locally per user.

## How Narrative Canvas Works

Narrative Canvas has three main parts. The **Scene Configurator** is where the GM creates reusable scenes and assigns their assets. The **Narrative Canvas** is the presentation stage, with **Director Controls** for choosing and presenting those assets. The **Player Canvas** is a passive view of the published presentation.

The GM can open the Canvas in **Preparation** mode before showing it to players. Selecting **Publish to Players** makes the visual presentation available to them. Changes to the presentation are synchronized while it is published. Audio playback is synchronized separately, so starting audio from the Director Controls can be heard by players even when the visual Canvas is not yet published.

Players do not receive the Scene Configurator or Director Controls. They can view the presentation and close the Canvas on their own client, but they cannot change its contents.

## Prepare Scenes in the Scene Configurator

Select **Token Controls → Open Narrative Scene Configurator** to open the editor. Its scene list is on the left; the selected scene's assets and settings appear in the workspace. Create scenes with the plus button, rename one by editing its title, or remove it with its delete control. Removing an asset from a scene does not delete the source file.

### Free and Journal-Linked Scenes

The Configurator can float independently or dock beside a Journal Entry sheet. If no journal is open when the Configurator is opened, it appears as a floating window and shows all scenes. Scenes created in this mode are not linked to a journal.

To create scenes for a particular journal, open its Journal Entry sheet before opening the Configurator. The Configurator docks beside the journal and filters the scene list to scenes linked to it. Scenes created while docked are linked to that journal. When the journal closes, the Configurator returns to its previous floating position and restores its previous scene selection. If several journal sheets are open, activate the one you want the Configurator to follow.

When docked, the editor also shows a **Journal Assets** shelf with actors and images referenced by the open journal. Drag an asset from the shelf into the scene workspace to add it to the selected scene.

### Background Images and Handout Images

Each scene has separate **Background Images** and **Handout Images** collections. Add an image with the plus button in the relevant section, or drag a supported journal image from the Journal Assets shelf into that section. You can move an image tile between the two collections to change its role; its description settings move with it.

A background fills the stage behind actors and dialogue. A handout appears in front of the background as an overlay. A scene can contain several handouts, and the GM can open more than one during a presentation.

Use an image's description control to enter rich-text content. Its visibility control determines whether the description appears during the presentation. Background descriptions appear on the stage; handout descriptions appear over their image.

Each scene can have one automatic background. Mark a background with the bolt control to display it whenever its scene is activated. Marking a different background automatically replaces the previous automatic selection.

### Actors

Drag Actor documents from Foundry's sidebar into the editor workspace. They are added to the scene's **Stage Actors** collection together with their name and image. Use an actor's name control to decide whether its nameplate should appear on stage.

The scene's actor collection defines which characters are available to the Director. It does not mean every actor appears as soon as the scene is selected; the GM chooses who appears using the actor carousel on the Canvas.

### Audio

Add audio by dragging a Playlist Sound from Foundry into the editor workspace, or by selecting **Add Audio** and choosing a file. Playlist entries are shown as a group. Use an entry's play control to preview it for the GM, and its remove control to take it out of the scene.

The bolt control marks an audio entry for automatic playback when its scene is activated. A scene can have one automatic audio selection. For a playlist, the selection applies to the playlist as a group.

## Open and Prepare the Narrative Canvas

Select **Token Controls → Open Narrative Canvas (Theatre of the Mind)** to open the stage for the GM. Director Controls appear on the Canvas, and the status indicator shows whether the presentation is **PREPARING** or **LIVE**.

In **PREPARING** mode, the GM can select a scene, choose images and actors, and arrange the stage without showing the visual presentation to players. Selecting a scene changes which assets are available in the Director Controls. It does not automatically clear the current background or close handout overlays.

If the scene has an automatic background, that background is displayed when the scene is selected. If it has automatic audio, the selected audio entry starts as well. If no background is marked automatic, the existing background remains until the GM selects another one or resets it.

When no scene is active, selecting a journal in the Journal Viewer can provide actors and images referenced by that journal. This journal-based source does not provide scene backgrounds or audio tracks.

## Use the Director Controls

### Scene List and Journal Viewer

The left sidebar contains the scene list and the Journal Viewer. Search the scene list to find a scene by name, then select it to make its assets available to the Director. **Journal Only** filters the scene list to the selected journal. **Auto-activate first scene** determines whether the first visible scene is selected when a journal change filters out the current scene.

The Journal Viewer lets the GM browse folders, journals and journal pages. Its contents are limited by the configured Journal Viewer Root Folder. Use the page navigation controls to browse a journal, then use an image's overlay control to show it on the stage. This displays the journal image as a handout without adding it to a scene.

The scene list, Journal Viewer and their sections can be collapsed independently. Drag their resize handles to adjust the left sidebar and its sections.

### Backgrounds and Handouts

The right-hand **Media & Audio** panel lists backgrounds and handouts assigned to the active scene. Select a background tile to display it. The file-picker control can also select a background that is not part of the scene, but this does not add the image to the scene's collection.

Select a handout tile to show it over the stage. Selecting an already open handout brings it forward. The GM can drag a handout to reposition it, including partly beyond the edge of the stage, and use its resize handle to change its size. Its close button removes it from the current presentation. **Close All Handouts** closes all open handout overlays.

Use an image's caption control in the Director panel to show or hide its saved description. The image description belongs to the scene; opening or closing the overlay changes the current presentation.

The image tiles wrap into additional rows when the panel has enough width. Drag the panel handle to resize it, or click the handle to collapse or restore the panel.

### Actors and the Visual Novel Overlay

Actors assigned to the active scene appear in the carousel along the bottom of the Director view. Select an actor card to add the actor to the stage or remove it. The actor carousel is a GM control; players see the actors on stage, not the carousel.

Use an actor's speech-bubble control to mark that actor as the active speaker. Select it again to remove the highlight. If the selected speaker is not already on stage, the module adds that actor. The active speaker is highlighted while other staged actors are dimmed. Use the name control to show or hide the actor's nameplate. The remove control, or a right-click on the actor card, removes that actor from the stage.

The active speaker highlight is independent of dialogue. It identifies a staged actor; by itself, it does not display a line of dialogue.

### Dialogue

The Canvas can render a dialogue panel containing a speaker name, optional portrait and text. However, the current release's visible Director templates do not provide the speaker, portrait and text input controls referenced by the dialogue handler. There is therefore no complete, standard click-through workflow for creating dialogue from the shipped user interface. The rendered panel should not be confused with a functioning dialogue editor.

### Audio Controls

The **Scene Audio** section lists tracks assigned to the active scene. Playlist entries can be expanded to show their tracks and playback states. Use the play/pause and stop buttons to control tracks or playlists. The **Now Playing** line identifies the active track or playlist track, and the master-volume slider adjusts the overall scene-audio volume controlled by the Director.

Standalone audio tracks started by the GM are now synchronized to player clients. Playback, pause and resume, stop, master volume, and mute state are mirrored for connected players. When a player joins while a standalone track is already playing, the module sends that active track to the new client.

Playlist playback uses Foundry's own synchronization. The Director presents playlist-level controls as well as per-track controls when a playlist is expanded. Standalone tracks that also exist in a Foundry playlist are kept distinct in the Director list rather than being grouped under that playlist.

**Mute Audio** silences active and future scene audio until unmuted; it does not stop ordinary standalone tracks. **Stop All Audio** stops scene tracks and playlists. These controls are separate: mute changes whether audio is heard, while stop ends playback.

### Canvas Toolbar

The toolbar provides controls for publishing or hiding the presentation, reopening player views, muting audio, stopping audio, closing all handouts, resetting the background and turning off the Canvas.

**Reset Background** clears the selected presentation background. If a Default Background Image is configured, that fallback image may appear instead. **Hide from Players** and **Turn Off Canvas** are different actions: hiding closes player views while leaving the GM's Canvas open; turning the Canvas off closes it for all clients.

### Resize the Director Layout

Drag the resize handles to adjust the left and right sidebars. Click a handle to collapse or restore its panel. Section headers can collapse their contents, and dragging a section boundary changes its height along with the adjacent section.

The sidebars default to 350 px on the left and 175 px on the right. Their content retains a minimum width while resizing; dragging a panel below 50 px collapses it. Panel widths and section or list heights are saved locally for the current user and restored on that user's next visit.

## Publish and End a Presentation

When the GM selects **Publish to Players**, the status changes to **LIVE** and players can open the Player Canvas. While it is live, changes to the visual presentation are synchronized to players whose Canvas is open.

Select **Hide from Players** to close player views and return to preparation. The GM's Canvas remains open, so the GM can continue setting up before publishing again. If a player has closed their own view, **Reopen Narrative Canvas for players** reopens it only for clients that dismissed it; players who still have the Canvas open are unaffected.

Select **Turn Off Canvas** to close the presentation for all clients. If the GM disconnects, the module ends the presentation.

## What Players See

Players see the presentation stage without the Director panels. Depending on what the GM has selected, it can show a background, staged actors and nameplates, handout overlays, visible image descriptions, and dialogue content. Players cannot change those presentation elements.

Players also hear standalone tracks started from the Director's scene-audio controls. The module mirrors their playback and volume state to player clients, including clients that join while a track is already playing. Playlist audio continues to use Foundry's native Playlist synchronization.

Each player can close the Canvas with the X button in its upper-right corner. This closes the view only on that player's client; the GM's publication remains live, and other players are unaffected. The player can reopen the view from Token Controls while the GM is still publishing it. The GM can also reopen views for players who dismissed them.

The visual Canvas is not visible to players in **PREPARING** mode. Publishing it is an explicit GM action.

## Example: Preparing a Tavern Scene

Create a scene named **The Lantern Room** in the Scene Configurator. Add a tavern background and mark it as the automatic background. Drag the relevant Actor documents into **Stage Actors**, then add a Foundry Playlist for the room's ambience and optionally mark it for automatic playback.

Open the Narrative Canvas and select **The Lantern Room**. The automatic background and audio selection are applied. Use the actor carousel to add the characters who should appear, set the current speaker and adjust nameplates. When ready, select **Publish to Players**.

Players see the tavern background and selected characters, with the current speaker highlighted. They do not see the scene editor, actor carousel or Director panels. Playlist audio follows Foundry's Playlist behavior; standalone tracks started by the GM are synchronized to player clients by Narrative Canvas.

## Example: Revealing a Journal Clue

Open the relevant Journal Entry sheet, then open the Scene Configurator. It docks beside the journal. Create a scene while docked and drag a journal image from **Journal Assets** into **Handout Images**. You can also drag referenced actors into the scene so they are available during the presentation.

Open the Narrative Canvas, select the scene and choose the handout image in the right-hand panel. Reposition or resize the overlay as needed, then publish the Canvas. Players see the image as a foreground handout and cannot move or resize it.

For a one-time reveal, browse to the journal in the Director's Journal Viewer and show an image directly from its page. This displays the image without adding it to a scene.

## Troubleshooting

**Players cannot open the Canvas.** Confirm that the GM has opened the Canvas and selected **Publish to Players**. The player control is unavailable while the Canvas is unpublished.

**A player closed their view.** The player can reopen the Canvas from Token Controls while it remains published. The GM can also select **Reopen Narrative Canvas for players**.

**An image is not available in the Director panel.** Confirm that it was added to the active scene's Background Images or Handout Images collection. Selecting a file with the Director's file picker changes the current background but does not add it to the scene.

**An image description is not shown.** Confirm that a description has been saved and its visibility control is enabled.

**A scene is missing from the editor.** When the Configurator is docked to a journal, it shows scenes linked to that journal. Close the journal to return to the full scene list.

**A journal asset is missing.** The Journal Assets shelf contains actors and images referenced by the active journal. Confirm that the correct Journal Entry is open and that it references the asset.

**A standalone track is not audible to players.** Confirm that it was started from the Director's Scene Audio controls and that players' audio is enabled. Playlist tracks are synchronized by Foundry; standalone tracks are synchronized by Narrative Canvas.

**Changes are not reaching players.** Confirm that the Canvas is published and active. **Hide from Players** closes player views but leaves the GM's Canvas open; **Turn Off Canvas** closes the Canvas for all clients.

## Data and Localization

Scene definitions and their assets are stored in the world's Narrative Canvas settings. The GM's active presentation state is saved so that selected scenes, backgrounds, handout overlays and staged actors can be restored. Journal Viewer selections and Director layout settings are saved locally for each user. Removing an image or audio entry from a scene does not delete its source file.

Narrative Canvas includes English and German translations. Foundry's language setting determines which translation is displayed.
```~~~~# Narrative Canvas

Narrative Canvas adds a Theatre of the Mind presentation stage to Foundry Virtual Tabletop. Game Masters can prepare reusable narrative scenes and present them independently of the active Foundry scene. A presentation can include backgrounds, handout images, actors and audio.

This guide explains installation and configuration, how to prepare scenes, and how to use the Director Controls during a game. It also describes what players see when the Canvas is published.

## Requirements

Narrative Canvas requires Foundry Virtual Tabletop 14 or a later version within the module's supported version range. It does not require a particular game system.

## Installation

### Install through Foundry

In Foundry Setup, open **Add-on Modules** and select **Install Module**. Search for **Narrative Canvas**, or select **Manifest URL** and enter:

`https://github.com/acd-jake/narrative-canvas/releases/latest/download/module.json`

After installation, open your world, go to **Manage Modules**, enable **Narrative Canvas**, and reload the world if Foundry prompts you to do so.

### Install from GitHub

Download `module.zip` from the latest [GitHub release](https://github.com/acd-jake/narrative-canvas/releases) and extract it into Foundry's `Data/modules` directory. The resulting `narrative-canvas` folder must contain `module.json` at its root. Then enable the module in **Manage Modules** and reload your world.

## Configure the Module

Open **Game Settings → Configure Settings → Module Settings → Narrative Canvas** to review the available settings.

**Activation Permission Role** selects the minimum Foundry role used by the module's activation permission check. The Scene Configurator is available to GMs, and player access to the Canvas still depends on the GM publishing it.

**Canvas Background Color** sets the color visible behind the presentation when no background image covers the stage. Its default is black. **Default Background Image** is an optional fallback image used when no presentation background is selected.

**Visual Novel Actor Image Height** controls how large staged actor images appear relative to the stage; its default is 30% of the stage height. **Active Speaker Highlight Color** sets the highlight used for the current speaker; the default is gold.

**Journal Viewer Root Folder** limits which journals appear in the Director's Journal Viewer to a selected folder and its subfolders. This setting is local to each user.

**Enable Toast Notifications** controls whether players receive a notification when their Canvas view opens or closes. Notifications are enabled by default. **Fade Duration** sets the duration of visual transitions in milliseconds. Its default is 500 ms; set it to `0` to disable fades.

The Scene Configurator's **Tile Size** slider is not part of the global settings menu. It changes the asset tile size for the current user only. Director panel sizes and layout are also saved locally per user.

## How Narrative Canvas Works

Narrative Canvas has three main parts. The **Scene Configurator** is where the GM creates reusable scenes and assigns their assets. The **Narrative Canvas** is the presentation stage, with **Director Controls** for choosing and presenting those assets. The **Player Canvas** is a passive view of the published presentation.

The GM can open the Canvas in **Preparation** mode before showing it to players. Selecting **Publish to Players** makes the visual presentation available to them. Changes to the presentation are synchronized while it is published. Audio playback is synchronized separately, so starting audio from the Director Controls can be heard by players even when the visual Canvas is not yet published.

Players do not receive the Scene Configurator or Director Controls. They can view the presentation and close the Canvas on their own client, but they cannot change its contents.

## Prepare Scenes in the Scene Configurator

Select **Token Controls → Open Narrative Scene Configurator** to open the editor. Its scene list is on the left; the selected scene's assets and settings appear in the workspace. Create scenes with the plus button, rename one by editing its title, or remove it with its delete control. Removing an asset from a scene does not delete the source file.

### Free and Journal-Linked Scenes

The Configurator can float independently or dock beside a Journal Entry sheet. If no journal is open when the Configurator is opened, it appears as a floating window and shows all scenes. Scenes created in this mode are not linked to a journal.

To create scenes for a particular journal, open its Journal Entry sheet before opening the Configurator. The Configurator docks beside the journal and filters the scene list to scenes linked to it. Scenes created while docked are linked to that journal. When the journal closes, the Configurator returns to its previous floating position and restores its previous scene selection. If several journal sheets are open, activate the one you want the Configurator to follow.

When docked, the editor also shows a **Journal Assets** shelf with actors and images referenced by the open journal. Drag an asset from the shelf into the scene workspace to add it to the selected scene.

### Background Images and Handout Images

Each scene has separate **Background Images** and **Handout Images** collections. Add an image with the plus button in the relevant section, or drag a supported journal image from the Journal Assets shelf into that section. You can move an image tile between the two collections to change its role; its description settings move with it.

A background fills the stage behind actors and dialogue. A handout appears in front of the background as an overlay. A scene can contain several handouts, and the GM can open more than one during a presentation.

Use an image's description control to enter rich-text content. Its visibility control determines whether the description appears during the presentation. Background descriptions appear on the stage; handout descriptions appear over their image.

Each scene can have one automatic background. Mark a background with the bolt control to display it whenever its scene is activated. Marking a different background automatically replaces the previous automatic selection.

### Actors

Drag Actor documents from Foundry's sidebar into the editor workspace. They are added to the scene's **Stage Actors** collection together with their name and image. Use an actor's name control to decide whether its nameplate should appear on stage.

The scene's actor collection defines which characters are available to the Director. It does not mean every actor appears as soon as the scene is selected; the GM chooses who appears using the actor carousel on the Canvas.

### Audio

Add audio by dragging a Playlist Sound from Foundry into the editor workspace, or by selecting **Add Audio** and choosing a file. Playlist entries are shown as a group. Use an entry's play control to preview it for the GM, and its remove control to take it out of the scene.

The bolt control marks an audio entry for automatic playback when its scene is activated. A scene can have one automatic audio selection. For a playlist, the selection applies to the playlist as a group.

## Open and Prepare the Narrative Canvas

Select **Token Controls → Open Narrative Canvas (Theatre of the Mind)** to open the stage for the GM. Director Controls appear on the Canvas, and the status indicator shows whether the presentation is **PREPARING** or **LIVE**.

In **PREPARING** mode, the GM can select a scene, choose images and actors, and arrange the stage without showing the visual presentation to players. Selecting a scene changes which assets are available in the Director Controls. It does not automatically clear the current background or close handout overlays.

If the scene has an automatic background, that background is displayed when the scene is selected. If it has automatic audio, the selected audio entry starts as well. If no background is marked automatic, the existing background remains until the GM selects another one or resets it.

When no scene is active, selecting a journal in the Journal Viewer can provide actors and images referenced by that journal. This journal-based source does not provide scene backgrounds or audio tracks.

## Use the Director Controls

### Scene List and Journal Viewer

The left sidebar contains the scene list and the Journal Viewer. Search the scene list to find a scene by name, then select it to make its assets available to the Director. **Journal Only** filters the scene list to the selected journal. **Auto-activate first scene** determines whether the first visible scene is selected when a journal change filters out the current scene.

The Journal Viewer lets the GM browse folders, journals and journal pages. Its contents are limited by the configured Journal Viewer Root Folder. Use the page navigation controls to browse a journal, then use an image's overlay control to show it on the stage. This displays the journal image as a handout without adding it to a scene.

The scene list, Journal Viewer and their sections can be collapsed independently. Drag their resize handles to adjust the left sidebar and its sections.

### Backgrounds and Handouts

The right-hand **Media & Audio** panel lists backgrounds and handouts assigned to the active scene. Select a background tile to display it. The file-picker control can also select a background that is not part of the scene, but this does not add the image to the scene's collection.

Select a handout tile to show it over the stage. Selecting an already open handout brings it forward. The GM can drag a handout to reposition it, including partly beyond the edge of the stage, and use its resize handle to change its size. Its close button removes it from the current presentation. **Close All Handouts** closes all open handout overlays.

Use an image's caption control in the Director panel to show or hide its saved description. The image description belongs to the scene; opening or closing the overlay changes the current presentation.

The image tiles wrap into additional rows when the panel has enough width. Drag the panel handle to resize it, or click the handle to collapse or restore the panel.

### Actors and the Visual Novel Overlay

Actors assigned to the active scene appear in the carousel along the bottom of the Director view. Select an actor card to add the actor to the stage or remove it. The actor carousel is a GM control; players see the actors on stage, not the carousel.

Use an actor's speech-bubble control to mark that actor as the active speaker. Select it again to remove the highlight. If the selected speaker is not already on stage, the module adds that actor. The active speaker is highlighted while other staged actors are dimmed. Use the name control to show or hide the actor's nameplate. The remove control, or a right-click on the actor card, removes that actor from the stage.

The active speaker highlight is independent of dialogue. It identifies a staged actor; by itself, it does not display a line of dialogue.

### Dialogue

The Canvas can render a dialogue panel containing a speaker name, optional portrait and text. However, the current release's visible Director templates do not provide the speaker, portrait and text input controls referenced by the dialogue handler. There is therefore no complete, standard click-through workflow for creating dialogue from the shipped user interface. The rendered panel should not be confused with a functioning dialogue editor.

### Audio Controls

The **Scene Audio** section lists tracks assigned to the active scene. Playlist entries can be expanded to show their tracks and playback states. Use the play/pause and stop buttons to control tracks or playlists. The **Now Playing** line identifies the active track or playlist track, and the master-volume slider adjusts the overall scene-audio volume controlled by the Director.

Standalone audio tracks started by the GM are now synchronized to player clients. Playback, pause and resume, stop, master volume, and mute state are mirrored for connected players. When a player joins while a standalone track is already playing, the module sends that active track to the new client.

Playlist playback uses Foundry's own synchronization. The Director presents playlist-level controls as well as per-track controls when a playlist is expanded. Standalone tracks that also exist in a Foundry playlist are kept distinct in the Director list rather than being grouped under that playlist.

**Mute Audio** silences active and future scene audio until unmuted; it does not stop ordinary standalone tracks. **Stop All Audio** stops scene tracks and playlists. These controls are separate: mute changes whether audio is heard, while stop ends playback.

### Canvas Toolbar

The toolbar provides controls for publishing or hiding the presentation, reopening player views, muting audio, stopping audio, closing all handouts, resetting the background and turning off the Canvas.

**Reset Background** clears the selected presentation background. If a Default Background Image is configured, that fallback image may appear instead. **Hide from Players** and **Turn Off Canvas** are different actions: hiding closes player views while leaving the GM's Canvas open; turning the Canvas off closes it for all clients.

### Resize the Director Layout

Drag the resize handles to adjust the left and right sidebars. Click a handle to collapse or restore its panel. Section headers can collapse their contents, and dragging a section boundary changes its height along with the adjacent section.

The sidebars default to 350 px on the left and 175 px on the right. Their content retains a minimum width while resizing; dragging a panel below 50 px collapses it. Panel widths and section or list heights are saved locally for the current user and restored on that user's next visit.

## Publish and End a Presentation

When the GM selects **Publish to Players**, the status changes to **LIVE** and players can open the Player Canvas. While it is live, changes to the visual presentation are synchronized to players whose Canvas is open.

Select **Hide from Players** to close player views and return to preparation. The GM's Canvas remains open, so the GM can continue setting up before publishing again. If a player has closed their own view, **Reopen Narrative Canvas for players** reopens it only for clients that dismissed it; players who still have the Canvas open are unaffected.

Select **Turn Off Canvas** to close the presentation for all clients. If the GM disconnects, the module ends the presentation.

## What Players See

Players see the presentation stage without the Director panels. Depending on what the GM has selected, it can show a background, staged actors and nameplates, handout overlays, visible image descriptions, and dialogue content. Players cannot change those presentation elements.

Players also hear standalone tracks started from the Director's scene-audio controls. The module mirrors their playback and volume state to player clients, including clients that join while a track is already playing. Playlist audio continues to use Foundry's native Playlist synchronization.

Each player can close the Canvas with the X button in its upper-right corner. This closes the view only on that player's client; the GM's publication remains live, and other players are unaffected. The player can reopen the view from Token Controls while the GM is still publishing it. The GM can also reopen views for players who dismissed them.

The visual Canvas is not visible to players in **PREPARING** mode. Publishing it is an explicit GM action.

## Example: Preparing a Tavern Scene

Create a scene named **The Lantern Room** in the Scene Configurator. Add a tavern background and mark it as the automatic background. Drag the relevant Actor documents into **Stage Actors**, then add a Foundry Playlist for the room's ambience and optionally mark it for automatic playback.

Open the Narrative Canvas and select **The Lantern Room**. The automatic background and audio selection are applied. Use the actor carousel to add the characters who should appear, set the current speaker and adjust nameplates. When ready, select **Publish to Players**.

Players see the tavern background and selected characters, with the current speaker highlighted. They do not see the scene editor, actor carousel or Director panels. Playlist audio follows Foundry's Playlist behavior; standalone tracks started by the GM are synchronized to player clients by Narrative Canvas.

## Example: Revealing a Journal Clue

Open the relevant Journal Entry sheet, then open the Scene Configurator. It docks beside the journal. Create a scene while docked and drag a journal image from **Journal Assets** into **Handout Images**. You can also drag referenced actors into the scene so they are available during the presentation.

Open the Narrative Canvas, select the scene and choose the handout image in the right-hand panel. Reposition or resize the overlay as needed, then publish the Canvas. Players see the image as a foreground handout and cannot move or resize it.

For a one-time reveal, browse to the journal in the Director's Journal Viewer and show an image directly from its page. This displays the image without adding it to a scene.

## Troubleshooting

**Players cannot open the Canvas.** Confirm that the GM has opened the Canvas and selected **Publish to Players**. The player control is unavailable while the Canvas is unpublished.

**A player closed their view.** The player can reopen the Canvas from Token Controls while it remains published. The GM can also select **Reopen Narrative Canvas for players**.

**An image is not available in the Director panel.** Confirm that it was added to the active scene's Background Images or Handout Images collection. Selecting a file with the Director's file picker changes the current background but does not add it to the scene.

**An image description is not shown.** Confirm that a description has been saved and its visibility control is enabled.

**A scene is missing from the editor.** When the Configurator is docked to a journal, it shows scenes linked to that journal. Close the journal to return to the full scene list.

**A journal asset is missing.** The Journal Assets shelf contains actors and images referenced by the active journal. Confirm that the correct Journal Entry is open and that it references the asset.

**A standalone track is not audible to players.** Confirm that it was started from the Director's Scene Audio controls and that players' audio is enabled. Playlist tracks are synchronized by Foundry; standalone tracks are synchronized by Narrative Canvas.

**Changes are not reaching players.** Confirm that the Canvas is published and active. **Hide from Players** closes player views but leaves the GM's Canvas open; **Turn Off Canvas** closes the Canvas for all clients.

## Data and Localization

Scene definitions and their assets are stored in the world's Narrative Canvas settings. The GM's active presentation state is saved so that selected scenes, backgrounds, handout overlays and staged actors can be restored. Journal Viewer selections and Director layout settings are saved locally for each user. Removing an image or audio entry from a scene does not delete its source file.

Narrative Canvas includes English and German translations. Foundry's language setting determines which translation is displayed.