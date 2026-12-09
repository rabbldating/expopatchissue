# expopatchissue

Reproduce:

1. `git clone https://github.com/rabbldating/expopatchissue`
1. `cd expopatchissue`
1. There is a `patch-package` patch for `expo-video` with the key change being:
   ```
   $ grep "newRef &&" patches/expo-video+58.0.14.patch 
   -        if (newRef && !newRef.isEqualNode(videoRef.current)) {
   +        if (newRef && newRef !== videoRef.current) {
   ```
1. `npm install`
1. `npx expo export --platform web --source-maps --clear`
1. The build still has the old code:
   ```
   $ grep "newRef.isEqualNode" node_modules/expo-video/build/VideoView.web.js
            if (newRef && !newRef.isEqualNode(videoRef.current)) {
   ```
1. It's hard to reproduce this particular issue but I know from `metro-symbolicate` output of my production website running with such a patch that users are still hitting the exception in the unpatched code (notice the stack is in the `build` sub-directory which explains the above `grep`):
   ```
   $ npx metro-symbolicate /opt/app/dist/_expo/static/js/web/entry*js.map < stack.txt
   stack: TypeError: invalid argument
   at ref (/node_modules/expo-video/build/VideoView.web.js:231:_jsx$argument_1.ref) [...]
   ```

Expected result: `patch-package` affects how the web version of an Expo package is built.

Actual result: `patch-package` affects `expo-video/src/VideoView.web.tsx` but not `expo-video/build/VideoView.web.js`

Is this something about the way Expo builds packages or am I using `patch-package` wrong?
