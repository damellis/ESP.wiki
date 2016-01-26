<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [[MAGIC: A Motion Gesture Design Tool](http://danielashbrook.com/magic-a-motion-gesture-design-tool/)](#magic-a-motion-gesture-design-toolhttpdanielashbrookcommagic-a-motion-gesture-design-tool)
- [Quill: A Gesture Design Tool for Pen-based User Interfaces](#quill-a-gesture-design-tool-for-pen-based-user-interfaces)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Summary

|   Year | Paper | Sensor        | ML Algorithm |
| :----: | :---: | :---:         | :---:        |
|   2001 | Quill | pen stroke    | Specialized  |
|   2010 | MAGIC | accelerometer | DTW          |

## [MAGIC: A Motion Gesture Design Tool](http://danielashbrook.com/magic-a-motion-gesture-design-tool/)

![MAGIC User Interface](http://danielashbrook.com/wp-content/uploads/2013/05/tab-creation.png)

## Quill: A Gesture Design Tool for Pen-based User Interfaces

![quill User Interface](https://dl.dropboxusercontent.com/u/4388609/quill%20UI.png)

`quill` supports gesture creation by example, and offers automated advice on
improving the gestures.

Lesson Learned:
- some users did not realize that two similar gesture classes might conflict
  with each other
- users didn’t understand how the gesture recognizer worked
- and finding and fixing problems with recognition was very difficult

To help alleviate these issues:
- `quill` includes feedback on the quality of gestures and used language to
  communicate issues

However, "many participants did not understand the suggestions," going on to
posit that perhaps they "can be made more accessible. . . by using more
diagrams."
