# Introduction

In There, avatar assets are built using the skute format.

Unlike other builder items which are rather flexible in terms of configuration, avatar assets have specific requirements which allow accoutrement to fit together while being deformed by spa treatments and animations.

Note that it is best to have already used Blender to submit designs using the [[Model]] format.

# Specs

Several years ago, [Dan Samuel](http://synthetic-reality.com/history.htm) updated StyleMaker to allow the submission of custom hairstyles and hats.  This allowed developers to retexture existing skutes designed by There.

Since new skutes weren't expected to be developed at that time, specs weren't added to the [Developer Program](https://www.hmph.us/there/to/#/developers/developer_home.xml) website.

To avoid performance issues and/or crashes, specs have been created based on existing assets.

| Item | Textures | Resolution | Pixels | Transtone | Width | Height | Depth | LOD0 Vs/Ps/D | LOD1 Vs/Ps/D | LOD2 Vs/Ps/D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Women's Custom Hairstyle HiRes | 1 | 256 x 256 | 65,536 | No | 0.7 | 0.95 | 0.7 | 600/1100/15.0 | 450/800/100.0 | 250/450/1000.0 |
| Men's Custom Hairstyle HiRes   | 1 | 256 x 256 | 65,536 | No | 0.7 | 1.2  | 0.7 | 600/1100/15.0 | 450/800/100.0 | 250/450/1000.0 |

# Scene Graph

The skute templates includes all of the components required to create an exportable design.

When exporting, `Light` and `Camera` objects and any numeric name suffixes (e.g., "Hair.005") will be ignored.

[![Image](/hmphus/there-blender-exporter/wiki/images/skute-1.png)](/hmphus/there-blender-exporter/wiki/images/skute-1.png)

# Armature
# Vertex Groups
# Shape Keys
# Materials
# Export
# Limitations