## Analysis Cursor

![Analysis Cursor](https://i.imgur.com/6eqoMFn.png)

Each grey cross `x` stands for one recorded “replay frame”. Usually osu! tries to record around ~60FPS, so you will see a cross around every ~17ms.  

Certain frames are interesting and are therefore highlighted (enlarged + color):

* Orange: left click (z)
* Green: right click (x)
* Cyan: both clicks at the same time

Technically speaking we don’t know the true positions of the cursor between two recorded frames, that’s why Rewind tries to predict them via interpolation to give a smooth feeling.

## 