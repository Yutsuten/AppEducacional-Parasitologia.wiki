- **Image**

z_order = 5;

setPosition(coordX, coordY)
setScale(newScale)
setAlpha(newAlpha)
setZorder(newZorder)
setDarkness(newDarkness)
setVisibility(newVisibility)
setRotation(newRotation)
setHeight(newHeight)
setWidth(newWidth)

getScale()
getDarkness()

- **Background**

fadein(time)
fadeout(time)
changeDarkness(newDarkness, time)

- **Item**

interactive = true;

fadein(time)
fadeout(time)
changeDarkness(newDarkness, time)
changeScale(newScale, time)
move(newX, newY, time)
disable()
enable()

- **SpriteSheet**

setPosition(coordX, coordY)
setScale(newScale)
setAlpha(newAlpha)
getAlpha()
setFrame(frame)
setNumSprites(numSpritesPerLine, numberOfSprites)
setAnimationDelay(animationDelay)
setLoop(loopValue)
beginAnimation()
stopAnimation()

- **Triangle**

z_order = 5;

setRotation(newRotation)
setPosition(coordX, coordY)
setZorder(newZorder)
setVisibility(newVisibility)
getBasePosition()

- **Text**

setPosition(coordX, coordY)
setAlpha(newAlpha)
fadein(time)
fadeout(time)

- **Scene**

setMusic(musicDirectory)
playSceneMusic()
addBackground(newBackground)
addItem(newItem)
addSpriteSheet(newSpritesheet)
changeBackground(backgroundIndex)
setFade(fadeValue)