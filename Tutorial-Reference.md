A significant portion of the javascript is from a great tutorial by [**Marcin Mieszek**](https://www.youtube.com/channel/UC2JQCEMz9Lztu9sf4Crhdyw). In the video, he mimicks the iOS Stopwatch app. There are significant differences between this app and Apples, but the logic is of course similar.

# Differences
In the iOS app, laps are recorded and displayed, but for this app they are not useful. Also, the time is displayed in minutes:seconds:centiseconds, while this app will only use seconds.

This app needs to be able to create multiple stopwatches, each with a note section available and customizable start and loop time. Once the loop time is reached, the time will reset to 0.

On how Marcin Mieszek set up his app: all code is in App.js, making it hard to do multiple pages. This will be separated into multiple files.

# Similarities
Similar to the iOS app, stopwatch start, stop, reset, and resume are needed, so that logic is very similar.

Here are a few links to Marcin Mieszek's tutorial:
[Youtube](https://youtu.be/gWegskGYCtA)
[Github](https://github.com/ReactNativeAcademy/Stopwatch)