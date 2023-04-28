It's always best to start by using the simple and static pdDialogue class. This class allows you to display dialogue boxes without any trouble.

Here's an example on how to say Hello World using pdDialogue:


```
import "CoreLibs/object"
import "CoreLibs/graphics"
import "pdDialogue"

pdDialogue.say("Hello, World!") 

function playdate.update()
    playdate.graphics.clear(playdate.graphics.kColorWhite)
    pdDialogue.update()
end
```
