# Minigame Loader

The **Minigame Loader** is initialized by the **Jam** and **Arcade** menus. It receives a curated list of minigames and a specific game mode to execute.

> [!IMPORTANT]
> To ensure a smooth transition into gameplay, all minigames are fully loaded into memory at the start. This may cause a brief freeze (a few seconds).

### Optimization Tips:
To minimize initial loading times, creators should optimize their assets:
* **Audio:** Trim songs and loops so they do not exceed **7 seconds**.
* **Visuals:** Avoid using image resolutions higher than necessary for the 16:9 target display.

---

# NotificationCenter

An Autoload service used to manage and display UI notifications across the application.

## Methods

### `notify(text: String)`
Triggers a notification overlay displaying the provided string.

---

# SoundController

An Autoload responsible for managing global audio states, transitions, and sound effects within the Gamutoware core.

## Methods

### `play_menu()`
Starts playback of the main menu background music.

### `play_game()`
Starts playback of the active gameplay background music.

### `mute_game()` / `unmute_game()`
Toggles the volume of the gameplay music without stopping the track.

### `play_sfx(name: String)`
Plays a specific sound effect from the global library. 
**Standard effects include:**
* `"click"`
* `"damage"`
* `"throw"`
* `"win"`
# GlobalCamera

The **GlobalCamera** is the primary viewport controller for Gamutoware. It provides built-in systems for smooth scene transitions and dynamic screen-shake effects.

## Methods

### `animate_transition()`
Triggers the visual transition animation. 
* **Signal:** Emits the `transition_time` signal at the exact moment the scene swap should occur. 
* **Usage:** This is primarily utilized by the `Global` Autoload to sync logic with visual fades or wipes.

### `add_trauma(amount: float = 0.5)`
Increases the "trauma" level to create a camera shake effect. 
* **Logic:** Implementation is based on the [Kidscancode Screen Shake](https://kidscancode.org/godot_recipes/3.x/2d/screen_shake/) method, where trauma is typically squared or cubed to calculate the current offset.
* **Parameter:** The `amount` (ranging from 0.0 to 1.0) is added to the current trauma level.

---

## Signal Reference

| Signal | Description |
| :--- | :--- |
| `transition_time` | Emitted during `animate_transition()` when the screen is fully obscured, signaling that it is safe to swap scenes. |