# Background

[There](https://www.there.com/)'s builder kit currently comes with exporters for [Gmax](https://en.wikipedia.org/wiki/Gmax) 1.2 and [3ds Max](https://en.wikipedia.org/wiki/Autodesk_3ds_Max) 5, 8, 9, and 2009.

Gmax was [discontinued by Autodesk](https://knowledge.autodesk.com/support/3ds-max/troubleshooting/caas/sfdcarticles/sfdcarticles/How-to-authorize-the-discontinued-Autodesk-GMax-program-to-open-legacy-files.html) back in 2005.  Although [TurboSquid](https://www.turbosquid.com/) continued to provide the download and registration codes for many years, [TurboSquid removed the download and registration page](https://support.turbosquid.com/hc/en-us/articles/230095687-I-haven-t-received-a-Gmax-registration-code) in July of 2021 at the request of [Autodesk](https://www.autodesk.com/).

Although Previewer does support importing [COLLADA](https://www.khronos.org/collada/) files, developers have struggled to get satisfactory results.

The goal of this project is to provide an alternative exporter for [Blender](https://www.blender.org/), which is a free and open source 3D creation tool with active development and support.

# Installation

To install the exporter...

* [Download the latest release](https://github.com/hmphus/there-blender-exporter/releases/latest)
* From Blender, select the menu `Edit > Preferences...`
* Click the `Install...` button
* Select the downloaded archive and click `Install Add-on`
* Check to enable `Import-Export: There Model format`

[[/images/install-1.png]]

# Design

There are many videos on YouTube for learning [how to use Blender](https://www.youtube.com/c/BlenderFoundation) and [how to design for There](https://www.youtube.com/playlist?list=PLx5tEe_GBaLiZw9lIj8oolVIMsqtfT8cR).

The following are highlights specific to designing with Blender for There.  It was written using Blender 2.93.5.

## Templates

As a starting point for designing, download the updated [There Builder Templates](https://www.hmph.us/there/downloads/templates/) which contain files in Blender's native format.

## Scene Graph

As with other tools, the scene graph should follow the structure described in the template for the target submission type.

Blender requires unique names for objects and will append numbers to duplicate names.  These will be ignored on export.  For example, "Hull.002" will be exported as "Hull".

[[/images/graph-1.png]]

Only `Empty` and `Mesh` objects will be exported.  To assist with designing, `Light` and `Camera` objects can be added without affecting the exported model.

`Empty > Plain Axes` is used for nodes that do not have a mesh, such as a seating location.

[[/images/empty-1.png]]

For the root object, the `Location` and `Rotation` are ignored while the `Scale` should remain as 1.000.

## Custom Properties

The root node contains the LOD distances in the `Custom Properties` section.

[[/images/properties-1.png]]

## Materials

Materials are configured using the default [Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html) shader.

To view materials, be sure `Material Preview` is selected `Viewport Shading`.  `Rendered` can also be used if a light has been added.

[[/images/material-1.png]]

The following describes how the material inputs correspond to the settings in Previewer.

[[/images/material-2.png]]

### Color texture with Affected by Light enabled

* Click on the `Base Color` dot and add an `Image Texture`
* Click `Open` and select the image to use
* Either leave `Emission` as a black color or add an image if an emission texture will be used in Previewer
* If this texture has alpha, see the information below about configuring a draw mode.

### Color texture with Affected by Light disabled

* Set the `Base Color` to black
* Click on the `Emission` dot and add an `Image Texture`
* Click `Open` and select the image to use
* If this texture has alpha, see the information below about configuring a draw mode.

### Opacity texture (separate)

* Click on the `Alpha` dot and add an `Image Texture`
* Click `Open` and select the image to use (see note below about using the color channel of an image)
* Under the `Settings` section, select `Alpha Blend` as the `Blend Mode`

### Cutout texture (separate)

* Click on the `Alpha` dot and add an `Image Texture`
* Click `Open` and select the image to use (see note below about using the color channel of an image)
* Under the `Settings` section, select `Alpha Clip` as the `Blend Mode`

### Detail texture

A detail texture requires a [Mix Shader](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/mix.html) configured with two shaders and two UVs (see note below about adding a second UV).  This can be configured using the [Shader Editor](https://docs.blender.org/manual/en/latest/editors/shader_editor.html).

[[/images/material-5.png]]

### Two Sided attribute

* Under the `Settings` section, check `Backface Culling` for single sided and uncheck for two sided (opposite of the checkbox in Previewer)

### Using the color channel of an image

When a separate `Image Texture` is added for the `Alpha` input, the shader will be set to use the alpha channel of the image.  To use the color channels instead, the connection will need to be adjusted.

* Select the `Shading` tab
* Drag from the `Color` dot to the `Alpha` dot

[[/images/material-3.png]]

### Configuring a draw mode

If a draw mode will be used, the `Alpha` input should be configured to use the same texture as either the `Base Color` or `Emission` inputs (depending on if the material is affected by light).

Under the `Settings` section, select the correct `Blend Mode`.  Use `Alpha Blend` for blended or `Alpha Clip` for chromakey.

When also saving a .preview file, the draw mode will be set appropriately.  The setting should be adjusted in Previewer if a different draw mode is desired (filter or additive).

[[/images/material-6.png]]

### Adding a second UV

A second UV can be added from the `UV Maps` section of the `Object Data Properties`.  This is only used for detail or lighting textures.

[[/images/material-4.png]]

### Limitations

The exporter currently doesn't support Lighting, Gloss, and Normal textures.

## Smoothing

Gmax and 3ds Max use Smoothing Groups to define different regions of smoothness.

Blender uses a different approach.  With `Auto Smooth` enabled in the `Normals` section, faces can be shaded smoothly.

[[/images/normals-2.png]]

`Edit Mode` can be used to adjust the smooth regions by selecting edges and using the menus `Edge > Mark Sharp` or `Edge > Clear Sharp`.  The sharp edges will appear light blue.

[[/images/normals-3.png]]

The `Normals` visualization tool in `Viewport Overlays` can assist with adjusting the shading.

[[/images/normals-1.png]]

[Blender's documentation](https://docs.blender.org/manual/en/2.80/modeling/meshes/editing/normals.html) contains more information about this subject, as there are many methods for shading an object.

## Export

`Statistics` is a useful item to enable prior to exporting to help understand how the asset compares to the budget of a submission type.

[[/images/export-1.png]]

The model can be exported using the menu `File > Export > There Model (.model)`.

In addition, an optional Previewer Settings file (.preview) can be saved with the material configuration.  Note that Previewer may require a refresh (F5) when loading this file to view the correct settings.

Any errors or warnings are displayed at the bottom of the window.  Use `Window > Toggle System Console` for additional details.

[[/images/export-2.png]]