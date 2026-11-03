# Jake Sinclair Render

## General Concept

A "bar table" made mainly of wood with some metal fittings and a glass tabletop.

## Design

I looked around online for inspiration on different types of bar tables and settled on a style I liked, reference sketch below.

![Sketch of a square topped table with curved feet.](Images/Sketch.png "Sketch")

The tabletop would be a square, supported by a single central column atop 4 curved feet. I decided I wanted it to have a glass top and a metal band surrounding the wooden part of the tabletop as well as an intricate design portion on the pillar to column to make it more visually appealling.

During the design process I used some generic wood textures in order to get a better feel for the model whilst I design its geometry but had not yet finalised the materials, these can be seen in any early version images.

## Methodology

### Geometry

I started by 'blocking out' the general shape of the table with primitives and then began to incrementally refine each part of the model.

I used a generic bevelled cylinder for the feet and then a bezier curve which I tuned to give the shape that I wanted, alongside an array modifier this gave me the 4 feet that I wanted.

I added a wooden ball to the bottom of the column, this design motif is often seen in wooden furnishings in old homes and thus I thought including it would fit the design, alongside the mahogany colour scheme.

To create the design on the column I added a torus and joined the meshes, then I cut out vertices and used "Bridge edge loops" to attach the cross section of the torus with the cut out section on the column. This gave a good starting point but I wasn't fully satisfied with the result to manually adjusted some vertices and redid some areas of the topology to avoid pinching/seams.

Stylised the model with curved edges and bevels to give it a more natural look as, I also didn't want too many hard edges as this table would be well worn and thus sharp edges would be worn down over time.

To add to this 'wear and tare' motif I used a boolean modifier and some primitive shapes to cut out portions of the feet to form knicks where people might have scuffed chairs against them and the end of one of the feet is worn from people resting their feet on it.

The tabletop features a lip around the edge that allows the glass pane to be inset into the surface, this mimics a real table as this would stop spilled drinks from flowing off the table onto the floor.

### Materials

I used procedural node-based materials for all parts of this model.

#### Wood Grain

I used a combination of Gabor and Perlin noise to create the wood grain effect with "knots" in its surface, these also created the roughness and normal maps. I took inspiration for the colouring from mahogany wood (see reference image below) as this carries the aesthetic I wanted to achieve in my design.
![Image of mahogany wood grain](/Images/Mahogany.png)

For the metal texture I wanted to achieve a look similar to the oxidisation seen on metals such as aluminium which would be a reasonable material for the fittings of this table to be made from. This type of oxidation forms differently to iron or steel rust and gives an interesting pattern, see reference image below. I recreated this using Perlin noise for the colouration but Voronoi for the bump map and I am happy with the result.
![Image of oxidised aluminium](/Images/AluminiumOxidation.png)

For the glass I chose to create a frosted glass look in the end as I found this was more visually appealing/interesting than transparent glass. In order to add a layer of complexity I wanted to make the glass seemed smudged or dirty, I achieved this by adding Perlin a perlin noise map to the roughness value of the material.

### Final Render

#### Scene Design

For the final scene I added a floor and wall to provide a backdrop for my model, both materials were created using a procedural brick texture, the floor was kept as even, regular bricks in a green colour, similar to a particular design motif seen in the Art Deco movement. For the wall I wanted to invoke the look of wooden panels so I changed the parameters of the brick texture to give variation in their length and changed them to a brown colour.

#### Render Setup

For the lighting I chose to have a large, bright top light to illuminate the model as it would be in a real room setting whilst also angling it to show off the glass texture well. I also included a lower light to give clarity to the lower half of the model and show off the detailed portions and the wear on the feet.

#### Render Settings

I set up Blender to recognise my computer's AMD graphics card and used Cycles in GPU Compute mode.
The textures were all baked by this point in order to transfer them to Unreal for the next portion of the coursework but this would not change their appearance.
