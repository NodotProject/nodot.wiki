# Godot 3D Character Creation Workflow

I'm not a game developer or an artist of any kind and I wanted to make a 3D video game character for Godot.
My goal was to use whatever software I can get my hands on to create a 3D character from scratch complete with animations and add it to a simple demo.
I'm extremely lazy so I wanted the entire workflow to be easy and require as little effort as possible to do it again for other characters too.

I fumbled around with all kinds of solutions for months and finally, I have a workflow that I'd like to share.

### Rules

- We won't be using any fancy software like Blender or 3DS Max.
- We're not going to be stealing anything.
- We're only going to use free software and assets.
- We won't be writing any code.

### Gotchas

- You won't be able to do any face rigging or lip syncing.
- You are limited to Mixamos animations.

### Requirements

- [Godot 4.1 beta 2](https://godotengine.org/)
- [MakeHuman](http://www.makehumancommunity.org/content/downloads.html)
- [fbx-combine-anim](https://github.com/matthewcpp/fbx-combine-anim/issues/1)
- An adobe account for [Mixamo](https://www.mixamo.com/)

### Optional Requirements

- Chrome has a [Mixamo Batcher Extension](https://chrome.google.com/webstore/detail/mixamo-batcher/akhmggjacmenkfgbnlclhmnkmamogepd) that makes it easier to batch download animations. Make sure in your batch project settings that you select "In place" and "With Skin".

## Workflow

### Creating a Character

1. Open MakeHuman and create a human.
2. Export it as an FBX file.

### Rigging the Character

1. Open Mixamo and upload the character.
2. Follow the on-screen instructions to Rig the character.
3. Select the animations you want and download them as FBX files making sure you always choose "With Skin". I usually select "In Place" as well but we can correct that later if required.

### Combining FBX Files into 1

1. Download [fbx-combine-anim](https://github.com/matthewcpp/fbx-combine-anim/files/11804741/fbx-anim-combine.zip).
2. Extract it.
3. Create a folder called "models" next to the executable and put all your FBX files in there.
4. Create a file called run.bat next to the executable and put the following in it:

```
"fbx-anim-combine.exe" "models" "models/combined.fbx"
pause
```

5. Run the batch file and it will combine all the FBX files into 1. (If you get an error, make sure the FBX files actually contain the mesh and not just the skeleton/animations.)
6. Copy the models/combined.fbx file to your Godot project.

### Importing the Character into Godot

1. Double click the combined.fbx file in Godot to open import settings.
2. Click the AnimationPlayer.
3. Under "Import Tracks", change "Position" to "Never".
4. Select each animation and set the loop mode appropriately.
5. Click Reimport.

You will now have a character in a single file with all animations correctly names and usable in Godot.

### Adding Subsequent Animations

Let's say you missed an animation or you want to add more animations later.

1. Open up the import window again in Godot and make a note of the first animation name in the list.
2. Go back to the "models" folder next to fbx-anim-combine and delete all fbx files.
3. Move your "combined.fbx" model from your godot project back to the "models" folder and rename it to the first animation name from step 1.
4. Download your animations from mixamo and add them to the folder.
5. Run the batch file again and it will combine all the FBX files.
6. Copy the models/combined.fbx file to your Godot project.

You should now see all your old animations and the additional animations from Mixamo.

# Done!

# Notes...

- Some character assets such as those from synty do not work well with mixamo/godot. To work around this, export the fbx to an obj in blender and then rig and upload in mixamo. The texture files will still work but you may have to upscale the model.