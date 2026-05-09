<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/27267e71-635d-4e72-9f99-0c933a3178f2" />
</p>

In Gamutoware, minigames are stored in packs and can be refined through filters. Minigame packs function as collections of minigames that can be selected and played in groups. Filters function as collections of minigames that will be taken out of a selection of multiple minigame packs. For example, consider the following packs and filters:

```
const minigame_packs = {
	"class_of_2025" : preload("res://principal/recursos/data/packs/class_of_2025.tres"),
	...
	"godotware": preload("res://principal/recursos/data/packs/godotware.tres"),
	"moraguma":  preload("res://principal/recursos/data/packs/moraguma.tres")
}
const filters = {
	"no_gore": preload("res://principal/recursos/data/filters/no_gore.tres"),
	"no_luck": preload("res://principal/recursos/data/filters/no_luck.tres")
}
```

The buttons in the Jam and Arcade menus are generated through code by referencing the data in principal/recursos/data/Minigames.gd. Once the player makes their selection of minigame packs and filters, a resulting minigame list is created and sent to the minigame loader. As such, to implement a new minigame, the only file that has to be modified is Minigames.gd.

However, some information other than the minigame path must be provided for it to interact properly with all elements of the game. This will be covered in the next section.