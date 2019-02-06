## Week 4

### 1/30/19 (5 hours)

Started Unity project.  Created Github repo for it.  Looked into standard techniques for hair rendering in Unity and
Unreal.

Unity has no standard hair shader, but there is a free asset on the store created by Unity.  Unreal's tutorial pages showed
how to use blueprints and existing shaders to render hair.  I downloaded Unity's asset to begin with (The Blacksmith
hair shader).

Began looking at shader code.

Deleted repo and recreated.  Structured project so external asset files are in a separate folder (not the default behavior unfortunately).  Read asset readme -- explains the code on a high level.

Brushed up on some computer graphics concepts.  Gouraud, Phong, BRDF shading; and wrapped diffuse lighting.

### 1/31/19 (4 hours)

Started to create shader.  Started with boilerplate surface shader; not pretty.  
![blacksmith vs standard](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/blacksmith-vs-standard.PNG)  
Blacksmith shader vs standard

Switched to a basic transparent shader on tutorials.  Drawback is that it's not a surface shader so can't use Unity's built-in PBS lighting.  Not sure if that will be a problem or not.  
![transparent vs standard](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/transparent-vs-standard.PNG)  
Transparent vs standard

Fixed transparency for standard shader.  Realized that it's better not to use standard shader, because specular highlights will have to be computed using Kajiya-Kay anyway.  The standard shader doesn't offer anything that we can use, from what I understand.  
![transparent vs standard](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/standard-with-transparency.PNG)  
Note the (exaggerated) specular reflections - we don't want Unity to handle this using some default lighting model.

Implemented alpha cutoff and hair coloring for basic (non standard type) shader.
![alpha cutoff and hair color](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/basic-with-alpha-cutoff.PNG)  
Note the lack of specular highlights - this is where Kajiya-Kay comes in.

Looked into modern hair rendering techniques for video games; HairWorks for Witcher 3 in particular.

## Week 5

### 2/5/19 (1.5 hours)

Imported ICT asset that Kalle put together for me.  Created a new scene with the assets (didn't realize there was one already included until after).  Unpacked one of the hair meshes, and assigned the basic hair shader to every hair material.  Unlike the blacksmith shader, each hair ribbon has a material/shader that needs to be assigned to it.  Will ask Kalle if that's the intent.

![Curly hair with basic shader](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/ICT_basic.PNG)  
Curly hair with basic shader

## Total hours: 10.5