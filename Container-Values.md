![GuideImg](https://i.imgur.com/k4LhCDp.png)

|   |     | Description |
|---|---|-------------|
| 1 | ContainerID | This must be set to a unique value and is also what the container is going to be called in the program | 
| 2 | Display Name | This is normally not set to anything            |
| 3 | Description | This is normally not set to anything             |
| 4 | Content | Content is the list of all the items/armor/loot tables, that is given to an enemy with this container |
| 5 | referenceID | Basically what item the content contains, can be multiple types so I added a category dropdown to make it a little easier to navigate  |
| 6 | reference | Leave this as it is, the program will automatically set it for you |
| 7 | quantity | The number of the selected referenceID that is given, this should almost always be 1|
| 8 | CustomValues | Custom values are normally only used for weapons to specify where they are stored on the enemy, like their back or hip. Some mods also use this for other purposes |
| 9 | Id and Value | When a custom value is selected then you can change the information inside. |
| 10 | StoredSlot | Luckily for you I made a dropdown for the stored slot, just select one from the dropdown and click save. If the content already has a custom value with the id "Holder" then remove that custom value by clicking the remove button  |
| 11 | Save | Again remember to click Save when you make any changes! |
| 12 | Load Container | Press this to load up a container file into the program, very useful if you want to make small changes to an already existing container |
| 13 | Generate Json | Click here when everything is saved, it will then generate a json in your save location with the container json. Remember to click refresh assets when back in the wave creator for it to show up! |