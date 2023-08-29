Tetra3D renders through Ebiten, meaning that if you want to render your objects to the screen, you will do so by drawing a Camera's ColorTexture image to an Ebiten Game's screen image. In doing so, you will want to ensure that you call `Camera.RenderNodes()` or `Camera.Render()` in the proper place.

### Ebiten's game flow

For now, this document serves to notate how Ebiten's game flow works. Here's an example of Ebiten's normal game flow:

Ebiten, by default, runs at 60FPS. The framework's update loop is defined by two functions - `Game.Update()`, and `Game.Draw(*ebiten.Image)`. These functions are called once per Tick, and once per Frame, respectively. A Tick is a unit of measurement indicating how often the game updates logically, while a frame is a unit of measurement indicating how often the game refreshes the screen. This distinction is important - by default, Ebiten updates logic at 60TPS (standing for "Ticks Per Second"), and with vsync on, renders at the monitor's refresh rate (i.e. 59.97 / 60 / 120 / 144 FPS [or "Frames Per Second"], etc).

Ebiten will call the Game's `Update()` and `Draw()` functions independently. This is done so that it could, for example, call `Update()` at 60TPS to ensure the game keeps running smoothly even if the CPU load causes rendering to lag behind.

If you were to print out a command indicating the function being called, rather than a flow that interleaves `Update()` and `Draw()` calls evenly like this:

_(Note that in the below set of examples, "Frame" is used here to indicate a specific moment in time where both `Update()` and `Draw()` are called at least once each.)_

```
Frame Start
Update()
Draw()
Frame End
Frame Start
Update()
Draw()
Frame End
...
```

You might end up with an output like this if the game is rendering at a higher FPS than its maximum TPS (and so it calls `Draw()` multiple times because it has enough time left over to do so):

```
Frame Start
Update()
Draw()
Draw() < An extra draw call >
Draw() < Another extra draw call >
Frame End
Frame Start
Update()
Draw()
Draw() < An extra draw call >
Frame End
...
```

Or you could end up with an output like this if the game takes longer than necessary to run `Game.Update()`, at the point where FPS starts to suffer (Ebiten would in this case call `Game.Update()` multiple times to maintain TPS):

```
Frame Start
Update()
Update() < An extra update call >
Draw()
Frame End
Frame Start
Update()
Update() < An extra update call >
Update() < Another extra update call >
Draw()
Frame End
...
```

This is because Ebiten can call `Draw()` multiple times either at the maximum or minimum framerates possible (if the `FPSModeVsyncOffMaximum` or the minimum variant is used), or if the ticks-per-second is set to 60 (by default) while the FPS is set to VSync (defaulting to the monitor's refresh rate with VSync on).

It's important to remember this because this can impact how fast your game runs - you may want to put your camera rendering code in `Game.Draw()` to ensure it doesn't drag down the refresh rate if the game slows down. You may want to put that code in `Game.Update()` to ensure the game doesn't waste time rendering the scene when nothing changes (because the tick rate is 60 FPS while the game renders at a higher framerate, for example). It's something to consider, and the best place for you may not be the best place for everybody, though it seems like putting it in `Game.Draw()` is the best place currently.

___

[Frame-time discussion on Ebiten Github](https://github.com/hajimehoshi/ebiten/discussions/2061)