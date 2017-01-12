# Image

### Properties
- z_order = 5;

### Methods
- setPosition(coordX, coordY)
- setScale(newScale)
- setAlpha(newAlpha)
- setZorder(newZorder)
- setDarkness(newDarkness)
- setVisibility(newVisibility)
- setRotation(newRotation)
- setHeight(newHeight)
- setWidth(newWidth)
- getScale()
- getDarkness()


#Background

### Methods
- fadein(time)
- fadeout(time)
- changeDarkness(newDarkness, time)


#Item

### Properties
- interactive = true;

### Methods
- fadein(time)
- fadeout(time)
- changeDarkness(newDarkness, time)
- changeScale(newScale, time)
- move(newX, newY, time)
- disable()
- enable()


#SpriteSheet

### Methods
- setPosition(coordX, coordY)
- setScale(newScale)
- setAlpha(newAlpha)
- getAlpha()
- setFrame(frame)
- setNumSprites(numSpritesPerLine, numberOfSprites)
- setAnimationDelay(animationDelay)
- setLoop(loopValue)
- beginAnimation()
- stopAnimation()


# Triangle

### Properties
- z_order = 5;

### Methods
- setRotation(newRotation)
- setPosition(coordX, coordY)
- setZorder(newZorder)
- setVisibility(newVisibility)
- getBasePosition()


# Text

### Methods
- setPosition(coordX, coordY)
- setAlpha(newAlpha)
- fadein(time)
- fadeout(time)


# Scene

### Methods
- setMusic(musicDirectory)
- playSceneMusic()
- addBackground(newBackground)
- addItem(newItem)
- addSpriteSheet(newSpritesheet)
- changeBackground(backgroundIndex)
- setFade(fadeValue)