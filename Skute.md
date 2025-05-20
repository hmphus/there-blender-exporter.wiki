# Introduction

In There, avatar assets are built using the skute format.

Unlike other builder items which are rather flexible in terms of configuration, avatar assets have specific requirements which allow accoutrement to fit together while being deformed by spa treatments and animations.

> [!TIP]
> It is best to have already used Blender to submit designs using the [[Model]] format.

# Specs

Several years ago, [Dan Samuel](http://synthetic-reality.com/history.htm) updated StyleMaker to allow the submission of custom hairstyles and hats.  This allowed developers to retexture existing skutes designed by There.

Since new skutes weren't expected to be developed at that time, specs weren't added to the [Developer Program](https://www.hmph.us/there/to/#/developers/developer_home.xml) website.

To avoid performance issues and/or crashes, specs have been created based on existing assets.

| Item | Resolution | Pixels | Transtone | Category | Width | Height | Depth | LOD0 Vs/Ps/D | LOD1 Vs/Ps/D | LOD2 Vs/Ps/D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Women's Custom Hairstyle HiRes | 256 x 256 | 65,536 | No | Hairstyle | 0.7 | 0.95 | 0.7 | 600/1100/15.0 | 450/800/100.0 | 250/450/1000.0 |
| Women's Custom Glasses | 64 x 64 | 4,096 | No | Glasses | 0.7 | 0.95 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Women's Custom Glasses HiRes | 256 x 256 | 65,536 | No | Glasses | 0.7 | 0.95 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Women's Custom Earrings | 64 x 64 | 4,096 | No | Earrings | 0.7 | 0.95 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Women's Custom Earrings HiRes | 256 x 256 | 65,536 | No | Earrings | 0.7 | 0.95 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Men's Custom Hairstyle HiRes | 256 x 256 | 65,536 | No | Hairstyle | 0.7 | 1.2 | 0.7 | 600/1100/15.0 | 450/800/100.0 | 250/450/1000.0 |
| Men's Custom Glasses | 64 x 64 | 4,096 | No | Glasses | 0.7 | 1.2 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Men's Custom Glasses HiRes | 256 x 256 | 65,536 | No | Glasses | 0.7 | 1.2 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Men's Custom Earrings | 64 x 64 | 4,096 | No | Earrings | 0.7 | 1.2 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |
| Men's Custom Earrings HiRes | 256 x 256 | 65,536 | No | Earrings | 0.7 | 1.2 | 0.7 | 450/800/15.0 | 250/500/100.0 | 200/300/1000.0 |

> [!WARNING]
> Glasses and earrings cannot be submitted to There at this time.

# Scene Graph

The skute templates includes all of the components required to create an exportable design.

When exporting, `Light` and `Camera` objects and any numeric name suffixes (e.g., "Hair.005") will be ignored.

Currently, each level of detail can contain only one `Mesh` object.

[[/images/skute-1.png]]

# Armature

The `Armature` object provides the skeleton layout that is used by the There avatar and is named either "Female" or "Male" so the exporter can identify the gender.

It is important not to change the layout or the `Rest Position` since that will be used by the exporter.

The `Pose Position` can be used to get an idea how the result will look in-world.

[[/images/skute-2.png]]

Each `Mesh` object needs to contain an `Armature` modifier.  This is linked to the "Female" or "Male" `Armature` object and bound to `Vertex Groups`.

[[/images/skute-3.png]]

# Vertex Groups

A `Vertex Group` can be added for each required bone.  See the `Armature` object for a list of names.  For a simple short hairstyle or hat, only "Head" is used.

`Weight Paint` can be used to assign and weight the vertices to each bone.  Each vertex must be weighted to either 1 or 2 bones.

> [!NOTE]
> Glasses and earrings must be fully weighted to the "Head" bone.

[[/images/skute-4.png]]

# Shape Keys

`Shape Keys` are created to allow spa treatments.  Testing and tweaking these typically takes the most time, especially when combined together.

| Item | Shape Keys | Levels |
| --- | --- | --- |
| Custom Hairstyle | Round, Square, Tall, Wedge, Pyramid, EyesApart | LOD0, LOD1 |
| Custom Glasses | Round, Square, Tall, Wedge, Pyramid, EyesApart, NoseBridgeLarger | LOD0, LOD1 |
| Custom Earrings | Round, Square, Tall, Wedge, Pyramid, EarsWider, EyesApart | LOD0, LOD1 |

There are also optional `Shape Keys` that can be added as needed.
| Shape Keys |
| --- |
| Cheeks, ChinLower, ChinForward, ChinThinner, ChinWider,<br>EarsWider, EyebrowsCloser, EyebrowThicker, EyebrowThinner,<br>EyesApart, EyesBigger, EyesCloser, EyesSmaller, EyeTilt,<br>JawSquare, LipsThicker, LipsThinner, MouthSmaller, Muzzle,<br>NoseBridgeLarger, NoseBridgeSmaller, NoseBulbSmaller, NoseHook, NoseLonger, NoseWider |

[[/images/skute-5.png]]

# Materials

Skutes are always rendered single-sided, lit by the environment, opaque, and without any vertex coloring.

As such, a simple `Diffuse BSDF` shader can be used.  `There BSDF` can also be used although most of the configuration will be ignored.

## Textured Materials

The `Color` input is configured with an `Image Texture`.  Textured materials are required for export and submission.

| Item | Textured Material |
| --- | --- |
| Custom Hairstyle | Hair |
| Custom Glasses | Glasses |
| Custom Earrings | Earrings |

> [!WARNING]
> Glasses and earrings cannot be submitted to There at this time.

## Feature Colors

The `Color` input is configured with a static color.  Feature colors are optional.

| Feature Color | Color |
| --- | --- |
| HairScrunchy | #000000 |
| Eyebrow | Configurable by Eyebrow Color products |
| EyeShadow | Configurable by Skin Color setting |
| Mascara | Configurable by Skin Color setting |
| UpperLip | Configurable by Lip Color products |
| LowerLip | Configurable by Lip Color products |
| Teeth | #EDEBE2 |
| Tongue | #D5857A |
| InnerMouth | #BC7147 |
| FleshBlushing | Configurable by Skin Color setting and modified by 'blush emote |
| FleshShadedBlushing | Configurable by Skin Color setting and modified by 'blush emote |
| Flesh | Configurable by Skin Color setting |
| FleshShaded | Configurable by Skin Color setting |

# Panels

## Statistics

From the `Viewport Overlays` panel, statistics can be enabled to assist with keeping the skute within the render budget.

> [!NOTE]
> The statistics will only display when in `Object Mode`.

[[/images/stats-2.png]]

## Helper

The helper panel can be used to quickly switch between LODs and `Shape Keys`.

[[/images/helper-1.png]]

# Export

The skute is exported by using the menu `File > Export > There Skute (.skute)`.

In addition, an optional StyleMaker Settings file (.style) can be saved with the material configuration.

Any errors or warnings are displayed at the bottom of the window.  Use `Window > Toggle System Console` for additional details.

[[/images/export-2.png]]

# Known Issues

## StyleMaker
* The HairScrunchy material is rendered with the wrong color.  It will be black once submitted.
* Previewer's LOD visualization tools ("View LOD" and "Go to LOD") are missing in StyleMaker.
* There is currently no way to view the phenomorphs (spa treatments).