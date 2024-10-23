# Dialouges

The game follows a visual novel style in which the player is to read and discover the world through its dialogue and make choices. To implement this feature into our game we used a narrative scripting language program called Inky to bring dialogue, interactions and characters to life with words!

Originally, the story for the game was written using a screenwriting software called WriterSolo, but was later converted over to Inky entirely as the text formatting would be easier to handle and maintain within Inky. We learnt that Inky is very similar to Visual Studio Code with its scripting language and was easy to pick up along with the simple tutorials on how to use Inky.

When implementing the Inky text to ingame areas we would first add a script to the object we wanted to be interactable, put the saved dialogue into the games' Inky file of the script and include a marker if the character is within range to interact along with collision around the object if it is something the player would be walking into rather then over. Additionally we had to make our own DIalogue Manager for the text that would appear at the bottom and the choice buttons the player would be able to choose.

[Like to Inky and its guide](https://www.inklestudios.com/ink/)

_Written by Freya
