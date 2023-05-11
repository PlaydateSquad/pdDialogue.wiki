There are several classes included in pdDialogue:
* pdDialogue: used for simple textboxes and has a handful of text utilities
* pdDialogueBox: used for full control over style and dialogue behaviour
* pdPortraitDialogueBox: the same as pdDialogueBox, but with a portrait
* pdDialogueSprite: used to draw a dialogue box as a sprite

If you want a simple introduction to these classes, then check out the [Quick Start wiki page](https://github.com/PizzaFuel/pdDialogue/wiki/Quick-Start:-Creating-Simple-Textboxes). There are more examples in the [Examples](https://github.com/PizzaFuel/pdDialogue/tree/main/Examples) folder.

# pdDialogue

## Main User Functions

These functions are the easiest way to use the library.

### function pdDialogue.say(text, config)

This function will display a dialogue box with the given text. The dialogue box will be automatically closed when the text is finished. It has the following parameters:
* `text`: the text to display
* `config`: a table of configuration options (see below)

The function will return the `pdDialogue.DialogueBox`.

### function pdDialogue.update()

This function updates and draws the current dialogue box created with `pdDialogue.say`. It should be called in `playdate.update`.

### function pdDialogue.setup(config)

This function lets you set up a group of defaults that the `pdDialogue.say` dialogue box will use. It uses the same keys as the `pdDialogue.set` function (see below).

The function will return the previous values of the config.

### function pdDialogue.set(key, value)

This function lets you set a single default value that the `pdDialogue.say` dialogue box will use. It uses the keys available in the pdDialogue.DialogueBox_KeyValueMap, which include the values `width`, `height`, `x`, `y`, `padding`, `font`, `fontFamily`, `nineSlice`, and `speed` as well as the functions `drawBackground`, `drawText`, `drawPrompt`, `onOpen`, `onPageComplete`, `onDialogueComplete`, and `onClose`.

The function will return the previous value of the key.

## Utility Functions

These functions are used internally by the library, but can be used by the user to pre-wrap text or to create custom dialogue boxes.

### function pdDialogue.process(text, width, height, [font])  

Given a string of text, width, and height, this function will return an array of wrapped, paginated strings. It has the following parameters:
* `text`: the text to wrap and paginate
* `width`: the width in pixels to wrap the text to
* `height`: the height in pixels to paginate the text to
* `font`: the font to use when wrapping the text (optional)

### function pdDialogue.wrap(lines, width, [font])  

Given an array of lines, this function will return an array of lines that are wrapped to the given width. It has the following parameters:
* `lines`: an array of lines to wrap
* `width`: the width to wrap the lines to
* `font`: the font to use when wrapping the lines (optional)

The function will return an array of strings.

### function pdDialogue.window(text, startIndex, height, [font])  

Given an array of pre-wrapped strings, this function will return an array of lines that fit within the given height. It has the following parameters:
* `text`: an array of pre-wrapped strings
* `startIndex`: the index of the first line to include (can be a float)
* `height`: the height in pixels to fit the lines within
* `font`: the font to use calculating text height (optional)

The function will return a single string with newlines.

### function pdDialogue.paginate(lines, height, [font])  

Given an array of pre-wrapped strings, this function will return an array of pages that fit within the given height. It has the following parameters:
* `text`: an array of pre-wrapped strings
* `height`: the height in pixels to fit the lines within
* `font`: the font to use calculating text height (optional)

### function pdDialogue.getRows(height, font)  
### function pdDialogue.getRowsf(height, font)  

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