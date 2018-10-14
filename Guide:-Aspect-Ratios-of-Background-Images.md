## Terminology
AR ... Aspect Ratio 
```
AR0.75      AR = 0.75   = 3/4      like with a resolution of 1024 x  768
AR0.5625    AR = 0.5625 = 9/16     like with a resolution of 1920 x 1080
```

## Facts
According to http://gs.statcounter.com/screen-resolution-stats/desktop/worldwide
AR0.5625 is the prevalent AR as of 2018-10.

## How the game engine handles background images
* The game engine expects all images to have AR0.75 , nonregarding the actual AR of the game window.
* Images with a different AR than 0.75 can be used though.
* Images with a different AR are vertically elongated or crunched to make them AR0.75 .
* If the game window has a lower AR than 0.75, the image is cut at the top and bottom equally.

### Example 1
An image of AR0.75 is used for the loading screen.

If the game window is of AR0.75, the image is fully displayed.

![](https://i.imgur.com/9pzGxSc.jpg)

If the  game window is of AR < AR0.75, the image is cut at the top and the bottom.

![](https://i.imgur.com/9P55bS9.jpg)

### Example 2
An image of AR0.5625 is used for the loading screen.

![](https://i.imgur.com/Hnkk1Qg.jpg)

If the game window is of AR0.75, the image is vertically elongated to AR0.75 and thus displayed vertically distorted.

![](https://i.imgur.com/H1Axd9K.jpg) 

If the  game window is of AR < AR0.75, the image is vertically elongated to AR0.75 and then cut at the top and the bottom, thus displayed vertically distorted and cut.

![](https://i.imgur.com/YudZV72.jpg)