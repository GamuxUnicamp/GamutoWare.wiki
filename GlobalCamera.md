The main camera of Gamutoware. Provides methods for animating scene transitions and creating a camera shake effect

## Methods

### animate_transition()
Animates the scene transition. Emits the signal _transition/_time_ in the moment the transition should happen. Used by the Global autoload.

### add_trauma(amount = 0.5: float)
Adds trauma to the camera shake effect, created using a method similar to the one described [here](https://kidscancode.org/godot_recipes/3.x/2d/screen_shake/).