There are several classes included in pdDialogue:
* pdDialogue: used for simple textboxes and has a handful of text utilities
* pdDialogueBox: used for full control over style and dialogue behaviour
* pdPortraitDialogueBox: the same as pdDialogueBox, but with a portrait
* pdDialogueSprite: used to draw a dialogue box as a sprite

If you want a simple introduction to these classes, then check out the [Quick Start wiki page](https://github.com/PizzaFuel/pdDialogue/wiki/Quick-Start:-Creating-Simple-Textboxes). There are more examples in the [Examples](https://github.com/PizzaFuel/pdDialogue/tree/main/Examples) folder.

# pdDialogue

## Main User Functions

These functions are the easiest way to use the library.

### pdDialogue.say(text, config)

This function will display a dialogue box with the given text. The dialogue box will be automatically closed when the text is finished. It has the following parameters:
* `text`: the text to display
* `config`: a table of configuration options (see below)

The function will return the `pdDialogue.DialogueBox`.

### pdDialogue.update()

This function updates and draws the current dialogue box created with `pdDialogue.say`. It should be called in `playdate.update`.

### pdDialogue.setup(config)

This function lets you set up a group of defaults that the `pdDialogue.say` dialogue box will use. It uses the same keys as the `pdDialogue.set` function (see below).

The function will return the previous values of the config.

### pdDialogue.set(key, value)

This function lets you set a single default value that the `pdDialogue.say` dialogue box will use. It uses the keys available in the pdDialogue.DialogueBox_KeyValueMap, which include the values `width`, `height`, `x`, `y`, `padding`, `font`, `fontFamily`, `nineSlice`, and `speed` as well as the functions `drawBackground`, `drawText`, `drawPrompt`, `onOpen`, `onPageComplete`, `onDialogueComplete`, and `onClose`.

The function will return the previous value of the key.

## Utility Functions

These functions are used internally by the library, but can be used by the user to pre-wrap text or to create custom dialogue boxes.

### pdDialogue.process(text, width, height, [font])  

Given a string of text, width, and height, this function will return an array of wrapped, paginated strings. It has the following parameters:
* `text`: the text to wrap and paginate
* `width`: the width in pixels to wrap the text to
* `height`: the height in pixels to paginate the text to
* `font`: the font to use when wrapping the text (optional)

### pdDialogue.wrap(lines, width, [font])  

Given an array of lines, this function will return an array of lines that are wrapped to the given width. It has the following parameters:
* `lines`: an array of lines to wrap
* `width`: the width to wrap the lines to
* `font`: the font to use when wrapping the lines (optional)

The function will return an array of strings.

### pdDialogue.window(text, startIndex, height, [font])  

Given an array of pre-wrapped strings, this function will return an array of lines that fit within the given height. It has the following parameters:
* `text`: an array of pre-wrapped strings
* `startIndex`: the index of the first line to include (can be a float)
* `height`: the height in pixels to fit the lines within
* `font`: the font to use calculating text height (optional)

The function will return a single string with newlines.

### pdDialogue.paginate(lines, height, [font])  

Given an array of pre-wrapped strings, this function will return an array of pages that fit within the given height. It has the following parameters:
* `text`: an array of pre-wrapped strings
* `height`: the height in pixels to fit the lines within
* `font`: the font to use calculating text height (optional)

### pdDialogue.getRows(height, [font])  

Given a height and font, this function will return the number of rows that can fit within the given height. It has the following parameters:
* `height`: the height in pixels to fit the lines within
* `font`: the font to use calculating text height (optional)

### pdDialogue.getRowsf(height, font)  

Like `pdDialogue.getRows`, but returns a float.

# pdDialogueBox

## Class Methods

### pdDialogueBox:init([text], width, height, [font])  

Create a new instance of `pdDialogueBox`. It has the following parameters:
* `text`: the text to display (optional, to leave out pass `nil`)
* `width`: the width of the text in pixels (excluding padding)
* `height`: the height of the text in pixels (excluding padding)
* `font`: the font to use when displaying the text (optional)

### pdDialogueBox:asSprite()  

Get the dialogue box instance as a sprite (`pdDialogueSprite`).

### pdDialogueBox:enable()  

Enable the dialogue box. This will allow it to be updated and drawn.

### pdDialogueBox:disable()  

Disable the dialogue box. This will prevent it from being updated and drawn.

### pdDialogueBox:draw(x, y)  

Draw the dialogue box at the given position. It has the following parameters:

### pdDialogueBox:update()  

Update the dialogue box. This should be called in `playdate.update`.

### pdDialogueBox:restartDialogue()  

Restart the dialogue box from the beginning.

### pdDialogueBox:finishDialogue()  

Skip dialogue to the end of the text.

### pdDialogueBox:restartLine()  

Restart the current line of dialogue.

### pdDialogueBox:finishLine()  

Skip to the end of the current line of dialogue.

### pdDialogueBox:previousPage()  

Move to the previous page (from `pdDialogue.paginate`) of the dialogue.

### pdDialogueBox:nextPage()  

Move to the next page (from `pdDialogue.paginate`) of the dialogue.

### pdDialogueBox:getInputHandlers()  

Return a set of input handlers that will control the dialogue box. It should be added to the input stack with `playdate.input.pushHandlers`. It has the same behavior as Breath of the Wild's dialogue box:
* `A`: speed up text if incomplete, else advance to the next page or line
* `B`: skip to the end of the current page, else advance to the next page *and* skip to end of that line

## Properties

### pdDialogueBox:setText(text)  
### pdDialogueBox:getText()  
### pdDialogueBox:setPages(pages)  
### pdDialogueBox:getPages()  
### pdDialogueBox:setWidth(width)  
### pdDialogueBox:getWidth()  
### pdDialogueBox:setHeight(height)  
### pdDialogueBox:getHeight()  
### pdDialogueBox:setPadding(padding)  
### pdDialogueBox:getPadding()  
### pdDialogueBox:setFont(font)  
### pdDialogueBox:getFont()  
### pdDialogueBox:setNineSlice(nineSlice)  
### pdDialogueBox:getNineSlice()  
### pdDialogueBox:setSpeed(speed)  
### pdDialogueBox:getSpeed()  

## Overriding Behavior

### pdDialogueBox:drawBackground(x, y)  
### pdDialogueBox:drawText(x, y, text)  
### pdDialogueBox:drawPrompt(x, y)  
### pdDialogueBox:onOpen()  
### pdDialogueBox:onPageComplete()  
### pdDialogueBox:onDialogueComplete()  
### pdDialogueBox:onClose()  

## Utility Functions

### pdDialogueBox.buttonPrompt(x, y)  
### pdDialogueBox.arrowPrompt(x, y, color)  

# pdPortraitDialogueBox

## Class Methods

### pdPortraitDialogueBox:init(name, drawable, [text], width, height, [font])  
### pdPortraitDialogueBox:draw(x, y)  

## Properties

### pdPortraitDialogueBox:setAlignment(alignment)  
### pdPortraitDialogueBox:getAlignment()  

## Utility Functions

### pdPortraitDialogueBox:drawBackground(x, y)  
### pdPortraitDialogueBox:drawPortrait(x, y)  

# pdDialogueSprite

### pdDialogueSprite:init(dialogue)  
### pdDialogueSprite:add()  
### pdDialogueSprite:update()  