# video-colors.js functions

## Global Variable(s)

### intervalID

&nbsp;&nbsp;This is where the current setInterval()'s id is assigned when a setInterval() is run to constantly return a color

### debateableColors

&nbsp;&nbsp; `debateableColors` works closely with `determineDebateableColor()` to identify what I call "debateable colors"
&nbsp;&nbsp; So, some colors are really close as compared to others. Take the darker shades of green and blue, dark green and navy blue respectively. Now, as you move closer to the midpoint between these colors, you get more of a dark turquoise. This is a non-debeatable color example, turquoise is clearly that darker area in between.\
&nbsp;&nbsp; Now, take the darker shades of red and orange, maroon and brown respectively. These colors are so extremely close together on the color wheel that sometimes the distinction can blur. This is a prime example of a debateable color, and my mortal foe to a color-identifying app. The somewhat solution I arrived at is further explained in the docs for `determineDebateableColor()`.

### videoLayout

&nbsp;&nbsp;`videoLayout` fixes the difference in orientation on mobile compared to desktop. The idea is that the camera is in landscape mode on desktop (the platform Khroma was designed on). However, on mobile, the front camera is portrait. `videoLayout` is updated to reflect the orientation of the camera and is used by `adjustHomepageUtils()` to size the video element accordingly.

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

&nbsp;&nbsp;This is where the magic happens, the `<video>` element setup in `videoSetup()` gets a stream from the camera. First, the `<video>` element is assigned to `video`. Then, the number of cameras is counted. If the number of cameras is greater than one, it generally has a front and back camera. As such, if it does, `videoLayout` is assigned a value of "portrait" because the front camera will be used. Else, it'll be assigned "landscape" for the back camera. The constraints are declared separately for readability (more info on these can be found [here](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamConstraints)).\
&nbsp;&nbsp;Finally, [navigator.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) is called. If it's successful, the `stream` is assigned to `video`'s srcObject attribute and the video plays. Then, the correct color cross hairs is placed in and `intervalID` is assigned the id of the now called `setInterval()` which calls `colorStuff()`.

### stopInterval()

&nbsp;&nbsp;This is a pretty simple function, all it does is call [clearInterval()](https://developer.mozilla.org/en-US/docs/Web/API/clearInterval) using `intervalID` as the id of the interval. Then, it resets `intervalID` back to its original value of undefined.

## Color Functions

### determineDebateableColor()




