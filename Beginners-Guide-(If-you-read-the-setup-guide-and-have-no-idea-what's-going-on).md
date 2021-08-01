# Beginner's Guide
Bulb works similarly to Gm's native particle system, but with bulb renderers as the particle system and occluders and lights being the individual particles. Each part is an individual constructor you store to a variable

## Creating a renderer
You can create a renderer like so:  
  
`myreallycoolrenderer = new BulbRenderer(c_black, BULB_MODE.HARD_BM_ADD, true)`
  
The three variables you supply to the renderer are:
- The color of "darkness"
- The blendmode. If these scare you and you have no idea what they mean just put BULB_MODE.HARD_BM_ADD
- Whether to smooth out the resulting image. If you don't know what to do here you can probably just put true.

## Using a renderer
The renderer has two main methods you want to use: Update() and Draw(). The update method is basically the renderer's "step event" and should be called every frame. The draw method will draw the renderer to the screen, and should be in the draw event. All of the methods are case sensitive, so make sure you capitalize them correctly because GM won't help you.

## Adding Lights
You can add a light like this:  
  
`myreallycoollight = new BulbLight(myreallycoolrenderer, spr_light, 1, x, y)`
  
The variables you supply to the light are:
- the renderer variable you created earlier
- the sprite index
- the image index
- the x position
- the y position
  
Bulb lights also have all the normal variables you'd expect in a normal object, such as image_xscale, image_alpha, etc. You can edit these using dot notation.

## Adding an Occluder
Occluders are objects that block light. They come in two flavors: dynamic and static. Dynamic occluders can be moved and rotated after creation while static occluders cannot. Occluders are created with:  
  
`myreallycooloccluder = new BulbStaticOccluder(myreallycoolrenderer)`
  
You can add sides to the occluder with its AddSide() method and also edit all of its default object variables.

## Further Help
[Full Bulb documentation](https://github.com/JujuAdams/Bulb/wiki/GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)  
[Juju's Discord Server](https://discord.com/invite/8krYCqr)