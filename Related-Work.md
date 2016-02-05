<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [MAGIC](#magic)
- [Quill](#quill)
- [Gestalt](#gestalt)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Summary

|   Year | Paper   | Input         | ML Algorithm |
| :----: | :---:   | :---:         | :---:        |
|   2001 | Quill   | pen strokes   | Specialized  |
|   2010 | MAGIC   | accelerometer | DTW          |
|   2010 | Gestalt | texts, pen    | General      |

## Exemplar

= [Paper link](http://dx.doi.org/10.1145/1240624.1240646)

![Exemplar](https://cloud.githubusercontent.com/assets/405058/12861928/dc628c4c-cc1b-11e5-9cdd-ecdb508aa075.png)

## MAGIC

- [Author's webpage](http://danielashbrook.com/magic-a-motion-gesture-design-tool/)

![MAGIC User Interface](http://danielashbrook.com/wp-content/uploads/2013/05/tab-creation.png)

## Quill

- [Paper link](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.24.2009&rep=rep1&type=pdf)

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

## Gestalt

- [Gestalt MSR page](http://research.microsoft.com/apps/pubs/default.aspx?id=141330)
- [Kayur Dushyant Patel's thesis](http://kayur.org/papers/thesis.pdf) has more
related interesting information.
- [UIST video](http://uist.acm.org/archive/videos/2010/p37-patel.mp4) is more
visual (has an example of how to us Gestalt).

![Gestalt User Interface](https://dl.dropboxusercontent.com/u/4388609/gestalt.png)
