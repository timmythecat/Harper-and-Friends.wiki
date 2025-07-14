## Adding a New gryphon body def

Although I provide my own gryphon body type that can be used with all the the other modded code (`QuadrupedAnimalWithWingsAndBeak`), you can make your own gryphon body def too, just make sure if you want to use the other content you will need to add patches or your own versions of those XML files.

This is the check for the body type. It works as a list and you can use an adding operation to include your own
```
<modExtensions>
  <li Class="HarperAndFriends.Hawk_AllowedBody">
    <allowedBody>
      <li>QuadrupedAnimalWithWingsAndBeak</li>
    </allowedBody>
  </li>
</modExtensions>
```
Current files that use this:
* WorkGivers.xml
* Thoughts_Situation_Social.xml

## List of custom gryphon part defs
* Hawkimport_Heart
* Hawkimport_Lung
* Hawkimport_Kidney
* Hawkimport_Wing
* Hawkimport_Talon
* Hawkimport_Leg
* Hawkimport_Spine