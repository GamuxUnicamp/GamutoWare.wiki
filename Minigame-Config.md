Minigames in **Gamutoware** must include specific signals and variables to interact correctly with the minigame loader. This page explains the basics of minigame implementation.

## MicrogameAsset

<p align="center">
  <img width="610" height="674" alt="MicrogameAsset Inspector" src="https://github.com/user-attachments/assets/303543d4-c04a-4556-9de0-9e41821eadd2" />
</p>

### Cover
Link a **450 x 450 px** PNG image to serve as the game cover.
<p align="center">
  <img src="https://user-images.githubusercontent.com/63124011/230739098-b0439fab-1d53-4b6f-8ff2-32cdbefbbc7b.png">
</p>


### Title
Define the title of the game in both **Portuguese** and **English**.

### Credits
Set the creator's name and provide links to any third-party assets used.
<p align="center">
<img width="810" height="942" alt="image" src="https://github.com/user-attachments/assets/56449d15-ec18-46c3-9bee-73b8b6a8156e" />
</p>

### Start Message
Define the message that appears when the game starts. 
The minigame calls the `NotificationCenter` to display this explanation text. It is highly recommended that minigames use this text to provide a clear clue about what the player should do.
<p align="center">
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef5de0db-6fbf-4698-b2e2-88e755485255" />
</p>

### Main Scene
Link the `.tscn` file of the minigame's primary scene.

### Screen Dimensions
Minigames are loaded using the resolution defined by the `WIDTH` and `HEIGHT` constants and are then scaled up to fit the screen. You can change these values, but they **must maintain a 16:9 aspect ratio**.

---

## Victory Conditions

<p align="center">
    <img width="899" height="477" alt="Victory Conditions Code" src="https://github.com/user-attachments/assets/3cb63299-b93d-4c5b-97fe-1858c5a86455" />
</p>

The minigame loader constantly listens for **win** and **lose** signals within the minigame’s script to determine the outcome. 

* **Default State:** By default, the minigame state is set to **lost**. 
* **Updating State:** The functions `register_win()` and `register_lose()` can be called to change the current state of the minigame. 
* **Final Result:** When the minigame timer ends, the outcome is determined by the **last function called**. If neither function was ever called, the minigame will result in a loss.