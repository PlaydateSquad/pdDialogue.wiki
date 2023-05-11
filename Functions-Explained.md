There are several classes included in pdDialogue:
* pdDialogue: used for simple textboxes and has a handful of text utilities
* pdDialogueBox: used for full control over style and dialogue behaviour
* pdPortraitDialogueBox: the same as pdDialogueBox, but with a portrait
* pdDialogueSprite: used to draw a dialogue box as a sprite

If you want a simple introduction to these classes, then check out the [Quick Start wiki page](https://github.com/PizzaFuel/pdDialogue/wiki/Quick-Start:-Creating-Simple-Textboxes). There are more examples in the [Examples](https://github.com/PizzaFuel/pdDialogue/tree/main/Examples) folder.

# pdDialogue

function pdDialogue.wrap(lines, width, font)  
function pdDialogue.window(text, startIndex, height, font)  
function pdDialogue.paginate(lines, height, font)  
function pdDialogue.process(text, width, height, font)  
function pdDialogue.getRows(height, font)  
function pdDialogue.getRowsf(height, font)  

# pdDialogueBox

function pdDialogueBox.buttonPrompt(x, y)  
function pdDialogueBox.arrowPrompt(x, y, color)  
function pdDialogueBox:init(text, width, height, font)  
function pdDialogueBox:asSprite()  
function pdDialogueBox:getInputHandlers()  
function pdDialogueBox:enable()  
function pdDialogueBox:disable()  
function pdDialogueBox:setText(text)  
function pdDialogueBox:getText()  
function pdDialogueBox:setPages(pages)  
function pdDialogueBox:getPages()  
function pdDialogueBox:setWidth(width)  
function pdDialogueBox:getWidth()  
function pdDialogueBox:setHeight(height)  
function pdDialogueBox:getHeight()  
function pdDialogueBox:setPadding(padding)  
function pdDialogueBox:getPadding()  
function pdDialogueBox:setFont(font)  
function pdDialogueBox:getFont()  
function pdDialogueBox:setNineSlice(nineSlice)  
function pdDialogueBox:getNineSlice()  
function pdDialogueBox:setSpeed(speed)  
function pdDialogueBox:getSpeed()  
function pdDialogueBox:restartDialogue()  
function pdDialogueBox:finishDialogue()  
function pdDialogueBox:restartLine()  
function pdDialogueBox:finishLine()  
function pdDialogueBox:previousPage()  
function pdDialogueBox:nextPage()  
function pdDialogueBox:drawBackground(x, y)  
function pdDialogueBox:drawText(x, y, text)  
function pdDialogueBox:drawPrompt(x, y)  
function pdDialogueBox:draw(x, y)  
function pdDialogueBox:onOpen()  
function pdDialogueBox:onPageComplete()  
function pdDialogueBox:onDialogueComplete()  
function pdDialogueBox:onClose()  
function pdDialogueBox:update()  

# pdPortraitDialogueBox

function pdPortraitDialogueBox:init(name, drawable, text, width, height, font)  
function pdPortraitDialogueBox:setAlignment(alignment)  
function pdPortraitDialogueBox:getAlignment()  
function pdPortraitDialogueBox:draw(x, y)  
function pdPortraitDialogueBox:drawBackground(x, y)  
function pdPortraitDialogueBox:drawPortrait(x, y)  

# pdDialogueSprite

function pdDialogueSprite:init(dialogue)  
function pdDialogueSprite:add()  
function pdDialogueSprite:update()  