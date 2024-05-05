# Testing

## Early testing

### Player Movement 
* In the early stages of the game, we tested 2 different style of player moments. The first version was a standard movement, similar to the old Pokémon games. This version did not use the new unity player input, it was created using standard C# coding. 

* The second version we tested uses the new unity player input system that has a much better flow within the movements. The second version also allows diagonal movement, which give the game a more feel. This version of movement is selected by the team to be the main version, but different styles can be implemented in the future

### Dialogue system
* Early version of the dialogue system was build only using C# Script with no added extensions. This version contains an event system that able to add special effects such as screen shaking once triggered. Although it was cool to have those, making custom dialogues for each NPC and Interactable objects seems to rigid and confusing. There was also a lot of bugs since this method was Originally designed for a 3D, but trying to implemented in a 2D game is quite challenging.

* After the first version was unsuccessful. We used a new Unity extension called " INK " to created the current version of the dialogue system. With INK, Make custom dialogues with options are much faster and easier than the first version. Since its an external software, we are able to create different dialogue files like writing in Microsoft words. Once they are done, we can simply drag and drop each dialogue to its designated game object. One down fall of this system so far  is that the dialogue manager code uses a singleton method of create the functions. This mean having any special effects will be more challenging to implement since there is no event system.

_Written by Alan