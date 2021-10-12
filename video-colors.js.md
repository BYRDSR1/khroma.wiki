# video-colors.js functions

## Global Variable(s)

### intervalID

&nbsp;&nbsp;This is where the current setInterval()'s id is assigned when a setInterval() is run to constantly return a color

### debateableColors

&nbsp;&nbsp; `debateableColors` works closely with `determineDebateableColor()` to identify what I call "debateable colors"
&nbsp;&nbsp; So, some colors are really close as compared to others. Take the darker shades of green and blue, dark green and navy blue respectively. Now, as you move closer to the midpoint between these colors, you get more of a dark turquoise. This is a non-debeatable color example, turquoise is clearly that darker area in between.\
&nbsp;&nbsp; Now, take the darker shades of red and orange, maroon and brown respectively. These colors are so extremely close together on the color wheel that sometimes the distinction can blur. This is a prime example of a debateable color, and my mortal foe to a color-identifying app. The somewhat solution I arrived at is further explained in the docs for `determineDebateableColor()`.

## Video Functions

### videoSetup()

&nbsp;&nbsp; Running `videoSetup()` prepares a `<video>` tag for `videoFeed()` to assign a stream to.

&nbsp;&nbsp; First, the statement `if(navigator.mediaDevices && navigator.mediaDevices.getUserMedia)` checks if the client has a media devices in general. If they do, then a couple variables are created:
- `wrapper` (the container the `<video>` tag will be stored in
- `video` (the `<video>` element itself)
&nbsp;&nbsp; `video`'s id, height, and width are defined as well as a couple other atrributes. Finally, `video` is appended to `wrapper`.

### errBack()

&nbsp;&nbsp; `errBack()` is the error-handling function for the entire video setup and feed process.

&nbsp;&nbsp; This function occurs whenever any of the async functions like `videoSetup()` or `videoFeed()` catch an error. First, it appends an HTML string that tells the user that the app needs access to their camera to work. Next, it appends a frowny face to where the color name usually is.

### videoFeed()

&nbsp;&nbsp;This is where the magic happens, the `<video>` element setup in `videoSetup()` gets a stream from the camera.


## Color Functions

