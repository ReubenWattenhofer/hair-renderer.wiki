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

### 2/6/19 (4 hours)

Changed lighting in project to linear lighting per Kalle's request -- apparently how the textures are saved.  Added camera movement script from Blacksmith shader to new scene.  Implemented albedo, alpha, and brightness maps (basically modified the shader to work with the ICT data rather than for the Blacksmith).  Read about linear vs gamma lighting.  Finally feel that I understand it (spent a few days last summer reading about it but didn't quite get it).

![Basic shader with basic textures working](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/basic_with_albedo_alpha_brightness.PNG)  
Hair gets brighter towards the bottom due to brightness maps.  Also notice how the face looks less washed out compared to the previous screenshot.  This is because we are using linear rather than gamma lighting.

Read about normal maps and tangent space.  Still unsure how Unity chooses tangent for every vertex to achieve consistency, but it does.  Started to implement normal map reading/converting from tangent space to camera space.

## Week 6

### 2/12/19 (3 hours)

Worked on setting up infrastructure for shader.  Read about lighting.  Calculated light and view direction and tested with a basic lighting function to make sure they were working properly.  Read about Unity built-in shader variables and functions.

Added specular shift texture from the [SIGGRAPH slides](http://web.engr.oregonstate.edu/~mjb/cs519/Projects/Papers/HairRendering.pdf "SIGGRAPH slides") (This will probably be temporary).  Began implementing the KK shader from the slides.

### 2/13/19 (2 hours)

Finished converting the KK shader.  Added the "sparkle" noise texture from the SIGGRAPH slides.  No obvious difference in the secondary highlight where it applies, but I was testing with dark hair/highlights.

![KK with exaggerated highlights](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/kk_highlights_exaggerated.PNG)  
There are two specular highlights, colored yellow and red here for demonstration.

![KK with realistic highlights](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/kk_highlights_realistic_with_secondary_sparkle.PNG)  
Example with realistic highlights.  From what I can tell so far, one is supposed to be white while the other is a brighter version of the hair color.

### 2/14/19 (3 hours)

Cleaned code and put it back in the repo.  Looked over a few Unity shader examples.  Fixed some bugs in the lighting (a few vectors weren't in the same space).  Still have a pretty bad problem with the highlights.  I think it's because I'm not using the right tangent vector (using Unity's built-in tangent).  I'll take a look at the Blacksmith shader and see how they calculated their tangents.

![KK highlight bug](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/kk_highlights_wrong.PNG)  
Notice the strange cutoff in the highlights.  There shouldn't be a "focal point" either.

### 2/15/19 (2 hours)

Met with Dr. Dulimarta to discuss current state of project; he seems happy with the current progress.  Made a list of questions to ask Kalle.  Wrote a script to debug mesh tangents, but doesn't work yet.

Wasn't able to meet with Kalle today.

## Week 7

### 2/18/19 (2.5 hours)

Read about depth sorting algorithms.  Looked at Blacksmith shader code to see how they sort their hair.  Looked over a few hair rendering articles to get more ideas for the project.  It seems that after I get the lighting and sorting done, self-shadowing would be a good next step.  Very important for light hair.

### 2/19/19 (4.5 hours)

Continued to read about depth sorting algorithms, as well as looking at the Blacksmith shader.  It seems they sort the hair every frame based on the current view direction.

It seems that I will have to combine the meshes to render the hair in a properly sorted way.  This leads to some pretty big problems with the current shader.  Namely, I will only be able to use one texture/normal/etc map for the entire head.  This is how the Blacksmith shader does it, with separate hair patches on one texture.  The perk is that there should be some performance increases by using one material and shader.  Performance seems fine with current method (70fps, and it may be capped), but the conditions aren't very strenuous.

Looked into Unity meshes, including mesh filter, mesh renderer, and combining meshes programmatically.  Fixed my mesh debugger, and added support to visualize normals and binormals as well.  They all seem to be perfect, and it looks like I should be using the binormals in my shading calculations.

Discovered some bugs in my shader (tangents and normals were in camera space not world space).  Fixed the issue but the lighting error remains.  I will need to visualize the tangents/normals in the shader to figure out what's wrong.

### 2/20/19 (2.5 hours)

Recalled Dr. Dulimarta's suggestion to use normal matrix, and realized I should use it.  Used Unity's built-in normal matrix (UNITY_MATRIX_IT_MV).  Also realized the light direction was backwards and fixed it.  After this, the highlights were fixed.

Tweaked specular exponent values using Blacksmith shader values.  No noticeable effect, but it is important as distance increases I think.

Modified file structure slightly (created master directory so that the Unity package can be unpacked cleanly).

![KK highlights fixed](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/kk_specular_fixed2.PNG)  
Highlights fixed.  Beautiful.

### 2/22/19 (5 hours)

Started mesh sorter.  Talked with Kalle about project status.  He pointed out that I didn't have z buffering on, and alpha cutoff isn't working properly.  Turned z buffering on, but there are problems with complicated hair strands.  He also suggested looking into order-independent transparency rather than sorting the meshes.  It seems that Unity does not have this feature built-in (there are some in the asset store), so I would have to implement it myself.

Asked about next steps for the project.  Kalle was open to exploring more complicated hair models after I get the ribbon patch model working.  He also suggested making the shader as modular as possible to work with different hair models.

![KK zwrite on](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/kk_zwrite_on.PNG)  
Note how some of the hair curls are partially overwritten.  This may not become an issue with mesh sorting implemented.

## Week 8

Midterm week.  Busy with exams and class projects.

Talked with Dr. Dulimarta about clipping issues.  Some of the hair curls are visible when the rest of the strand isn't.  He advised checking for mesh collisions and removing intersecting parts of the hair.

## Week 9

Spring break.

## Week 10

### 3/12/19 (4 hours)

Completed basic hair sorter; it sorts in view space, back to front.  It seems to work; I disabled z buffer to make sure the ribbons are being rendered in the right order.  The real test will be with blonde hair, to make sure the transparency looks right.  A before/after especially.  Will also have to remember to add ability to disable each shader effect at will.

Added per-frame update.  Incredibly slow (2 fps).  Not sure it works; I moved around and saw some artifacts, but hard to tell what's causing it due to slow framerate.  The vertices are probably being copied by value rather than as references.  That, and the sorting is slow due the fact that I iterate over all 100k vertices every frame.  Haha.

### 3/13/19 (3 hours)

Looked at Blacksmith shader to see how they do runtime sorting.  Apparently they sort the indices rather than the vertices.  This would result in faster copy time I suppose (factor of 3?), though I'm not positive the memcopy is the issue.  Did some reading about Unity meshes and they are supposedly [very slow to update](https://answers.unity.com/questions/321428/adding-mesh-collider-in-run-time-slow.html) due to how the rendering/engine pipeline is set up.  But that article might not be related.

Calculated center of each submesh to use when doing distance-from-camera calculations.  Not as flexible as the original method, but very fast (no FPS drop).  FPS still drops to 2 when combined with vertex sorting.

Decided to implement sorting by indices.  Wrote code to find which indices from the merged mesh belong to each submesh.  Not working yet (doesn't find any indices).

### 3/14/19 (2 hours)

Worked on sorting by indices.  Compared vertices by (small) distance instead of exact values, which seemed to detect the submeshes.

Discovered that modifying an outside array and assigning the mesh indices (or vertices) to that array is much faster than directly modifying the mesh's attributes.  This is where the FPS drop occurs.  Neither sorting by vertices or indices is working yet however.

![Vertex sorting](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/vertex_sorting_static_indices.PNG)  
Vertex sorting travesty

![Vertex sorting](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/index_sorting_static_vertices.PNG)  
![Vertex sorting](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/index_sorting_static_vertices2.PNG)  
Index sorting catastrophe

### 3/15/19 (3 hours)

Talked with Dr. Dulimarta.  He recommended using the Depth Sorting algorithm per triangle, and explained it.  I implemented a crude version of it just to gauge speed.  Incredibly slow, though perhaps not implemented correctly.  Also, he was under the impression that the camera would not move during runtime, meaning it would only need to be run once anyway.  Will have to see what's wrong.

Added to the Readme, including a project description and setup guide.

## Week 11

### 3/19/19 (11 hours)

Fixed transparency bug (was reading alpha channel from alpha texture instead of rgb channel).  Added partial transparency with alpha multiplier slide.  Added ambient lighting; includes intensity (0 to 1) and ambient color.

Talked with Kalle about current project status.  He recommended per-triangle sorting using octrees or kd trees.  He also recommended looking into order-independent transparency (OIT) as an alternative, specifically a-buffer rendering.

Read about deep opacity maps and OIT.  Prepared for computer graphics class presentation (on this project).  Set up Unity with the hair renderer on my laptop, gave it a test run. 27-30 fps, not bad for integrated graphics card and i3 processor.  Read about Gouraud and Phong shading and Blinn halfway vector.  Reread Kajiya-Kay and Marschner model explanations.

Made short powerpoint for presentation.

### 3/20/19 (0.5 hours)

Presented current work for the computer graphics class (I'm not a student).  Talked about Kajiya-Kay model and Marschner, and demoed project.

## Week 12

### 3/28/19 (3 hours)

Worked on mesh sorting script.  Attempted to use Blacksmith shader's implementation.  Not working yet.

### 3/29/19 (4 hours)

Met with Dr. Dulimarta to talk about current progress.

Continued to work on mesh sorting script.  No luck.

Talked with Kalle about progress.  Agreed that it's better to move on to another technique for now, and deal with transparency later.  I said I'd start implementing deep opacity maps, and he recommended testing the overall shader performance afterward by subdividing the hair ribbons via Blender or Maya (I don't have a Maya license).

Emailed Dr. Dulimarta with planned schedule for the remainder of the semester.

## Week 13

Did not work on project.  Busy with AI machine learning project (due next week).

## Week 14

### 4/8/19 (5 hours)

Read about deep opacity maps.  Looked into creating runtime textures and multipass shaders in Unity.  Deep opacity maps requires three passes.  The first sets up the depth map, the second sets up the opacity layers, and the third is where the rendering actually occurs.

Asked Kalle for advice, and he recommended looking into command buffers.

### 4/9/19 (4 hours)

Read about rendering depth textures.  Discovered Unity can generate depth textures for each camera if the setting is enabled.

Continued to read about deep opacity maps and multipass shaders.

### 4/10/19 (7.5 hours)

Successfully read and used main camera depth texture.  Had to write custom depth shader to include culled fragment depth (we render culled fragments since hair is always visible).  The alternative would be to use double-sided ribbon patches in the hair model, which shouldn't (?) slow rendering time but doesn't really have any advantage beyond removing the extra cull depth pass.

Implemented command buffer, and figured out how to write to custom textures during runtime.

### 4/11/19 (5.5 hours)

Realized that the depth buffer needs to be from the light's perspective, not the camera.  Read about generating and using shadow maps in Unity.  Still haven't figured out how to deal with cascades elegantly (can be 1, 2 or 4 cascades written to the shadow map, and they aren't all equally sized).

Decided to attach a camera to the light and use the depth texture rendered by it.  The camera also provides the view and projection matrices we'll need to sample the deep opacity map.  But there's the additional rendering time to consider.  Not happy about it.  Also, the depth texture only sees the hair if there is an opaque material attached.  This also allows shadow casting, which is bad because there aren't any shadows under discarded transparent fragments.

Tried to figure out how to sample the light depth map, but no luck yet.

### 4/12/19 (0.5 hours)

Met with Dr. Dulimarta and talked about current progress.

## Week 14

### 4/15/19 (1 hour)

Worked on shader.  Skyped with Kalle about current status.  He suggested trying to finish hair sorting if I couldn't make any progress on deep opacity maps.

### 4/18/19 (7 hours)

Figured out how to transform from world to lightspace.  Debugged using a checkerboard texture and by coloring the fragments to indicate screenspace x/y, per Kalle's recommendations.

Created custom depth map using the depth camera's near and far planes, passed in as shader variables.  This was because I couldn't figure out how the Unity depth maps are being calculated -- the results were different even when I linearized the depth maps.

Got deep opacity map working.  not efficient (rendering to two render textures rather than one, for instance).  And there are some bugs.  For instance, any hair fragments behind the head should automatically have 0 opacity.  To do this, I will have to render a separate depth/shadow map for the head and use it to compare against.  Shouldn't be too hard.  Also, interpolating between the 3 opacity layers isn't smooth; will have to figure out what's going on there.

![No self shadowing](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/deep_opacity_disabled.PNG)  
No self shadowing

![Self shadowing](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/deep_opacity_demonstration.PNG)  
With self shadowing

![Self shadowing](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/deep_opacity_interpolation.PNG)  
Opacity values - whiter is higher opacity, therefore darker hair

![Self shadowing](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/deep_opacity_layers.PNG)  
Opacity layers, blue being lowest (darkest) layer

![Self shadowing](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/journal-files/deep_opacity_layer_interpolation_colored.PNG)  
Opacity layers with interpolation -- there should be a smooth transition, no abrupt color changes, unlike what is being seen here.

### 4/19/19 (0.5 hours)

Talked with Dr. Dulimarta about project status.  He asked why the deep opacity map has three layers instead of just interpolating between one layer.  The best answer I could think of is to increase accuracy of opacity for sparse "clumps" in the mesh.  This isn't something that most hair styles would have to worry about, though.

Dr. Dulimarta gave some recommendations for things to include in my final writeup, such as including a color histogram to show how the opacity map affects light transmission.

## Week 15

### 4/23/19 (3 hours)

Found and fixed some important bugs in Kajiya-Kay implementation.  Also fixed the interaction between ambient lighting and the opacity map.

Continued to work on the deep opacity map.

### 4/24/19 (3 hours)

Finished the deep opacity map implementation.  Added culled fragment depth and opacity calculation - I had previously been ignoring culled fragments in the opacity map, which creates pretty significant lighting issues.  I did need to add a separate pass to do so, however, due to some bugs in how culled fragments work in the z-buffer (this is my assumption since my depth values weren't always using the closest values when I combined culled and non-culled fragments in a single pass).

Also added a depth map for the head.  This let me use the head depth instead of the hair depth where applicable, resulting in more realistic opacity.

Added shader parameters to toggle the opacity map, as well as to display the opacity layers or opacity values.

### 4/25/19 (17 hours)

Got the transparency mostly working, though there are artifacts on the hair surface and I have no idea why.

Wrote the report (can be found [here](https://github.com/ReubenWattenhofer/hair-renderer/blob/master/Report.docx)).  Met with Dr. Dulimarta for the last time, and he asked me about the various features.  He also asked for me to discuss the limitations in more detail, and to include a profile report if it could be done without much hassle.

### 4/28/19 (3.5 hours)

Modified report per Dulimarta's requests.  Unity has a powerful profiling tool, which made it easy to get the information.

### 4/29/19 (2 hour)

Updated readme, and cleaned up code a bit more (organized the shaders).  Talked with Kalle about the project, and told him I planned to clean up the transparency artifacts at the very least, and to see if I could get rid of the head outline under the hair.

## Total hours: 127.0