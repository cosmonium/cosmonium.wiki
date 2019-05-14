When launching Cosmonium without a script or additional parameters, it will by default place the observer in front of the fully illuminated side of the Earth and put the autopilot in follow mode.

## Screen overview

![Main screen](https://github.com/cosmonium/cosmonium/wiki/screenshots/earth.png)

On the top left corner are informations about the currently selected body, or nothing if no body is selected.

On the top right corner is the current FPS.

On the bottom left corner are informations about the observer speed and the current action.

On the bottom right are informations about the current time, time acceleration, current FoV (zoom), and the state of the autopilot.

## Basic navigation

### Orbiting a body

When you start up Cosmonium, you find yourself facing the fully illuminated side of the Earth in **follow** mode, that means you fill keep a fixed position relative to the center of the earth. You can use **shift-arrow** keys or press and drag the right button of the mouse to orbit around the Earth.

### Camera movements

Using the arrows you can roll (**left**/**right**), pitch (**up**/**down**) or yaw (**control-left**/**control-right**), or click and drag the left button of the mouse to orient the camera. If the selected object goes out of view, you can always press **c** to center on it again.

### Observer movements

You can navigate in space without worrying about the physics, by default your position is set to follow the selected body, the lower right corner of the HUD indicates 'Follow Earth'. If you press **y** you will now follow a **synchronous** orbit around the Earth, meaning that you will always stay above the same point of the surface, unless you manually move. You can press **f** to enter **follow** mode again.

If you press **escape** you will cancel the autopilot navigation and stay at the same place in space, you will see the Earth slowly drifts away.

You can right click on the Earth and in the context menu either select the Moon, listed under *Orbiting bodies*, or select the Sun, listed under *Orbits*

You then can press **g** to go to the selected body and see the space fly around you.

## Displaying information

### Information

If you don't want to see the HUD, you can press **v** to remove it. Press it gain to restore the HUD. When a body is selected, you can press **F1** or use the context menu to open the **Info Window**.

You can toggle the display of the name of the bodies around you, e.g. press **p** for the name of the planets, **b** for the name of the stars, **m** for the moons, ...

### Orbits

By pressing **o** you can display (or hide) the orbits of the visible bodies around you, the class of the body is used to color the orbit. The selected body will always have a red orbit.

### Constellations

The various constellation asterisms can be displayed using **/**, the name using **=** and their boundaries using **control-b**

## Change the rendering

Several bodies can have different kind of **surfaces** rendered, e.g. a topographic map, an artistic impression of an unknown surface, ... you can use the context menu to change the surface rendered. If there is no surface entry in the menu, it means the body has only one surface.

In space, a reflective body is pitch black if not directly illuminated by a source of light, to be able to look at the not illuminated side of a body, you can increase the artificial **ambient luminosity** using **{**/**}**

Some bodies have **clouds** in their atmosphere, occluding part or whole surface, you can hide the clouds by pressing **i**.

## More information

The list of all the commands can be found in the [[Control]] page.