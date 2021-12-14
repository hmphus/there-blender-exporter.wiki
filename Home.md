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

# Usage

There are many videos on YouTube for learning [how to use Blender](https://www.youtube.com/c/BlenderFoundation) and [how to design for There](https://www.youtube.com/playlist?list=PLx5tEe_GBaLiZw9lIj8oolVIMsqtfT8cR).

The following are highlights specific to designing with Blender for There.  It was written using [Blender 3.0.0](https://www.blender.org/download/releases/3-0/).

## Templates

As a starting point for designing, download the updated [There Builder Templates](https://www.hmph.us/there/downloads/templates/) which contain files in Blender's native format.

## Scene Graph

As with other tools, the scene graph should follow the structure described in the template for the target submission type.

Blender requires unique names for objects and will append numbers to duplicate names.  These will be ignored on export.  For example, "Hull.002" will be exported as "Hull".

[[/images/graph-1.png]]

Only `Empty` and `Mesh` objects will be exported.  To assist with designing, `Light` and `Camera` objects can be added without affecting the exported model.

`Empty > Plain Axes` is used for nodes that do not have a mesh, such as a seating location.

[[/images/empty-1.png]]

For the root object, the `Location` and `Rotation` are ignored while the `Scale` should remain as 1.

## Custom Properties

The root node contains the LOD distances in the `Custom Properties` section.

[[/images/properties-1.png]]

## Materials

Materials are configured using the `There BSDF` shader, which is bundled with this project and was designed to correspond to There's material system.

Although the default [Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html) shader can also be used, some configurations may be more complicated or miss features.

To view materials, be sure the `Viewport Shading` is set to `Material Preview` or `Rendered`.

[[/images/material-1.png]]

The following describes how the material inputs correspond to the settings in Previewer using the `There BSDF` shader.

Many settings can be set from the `Material Properties` panel, but the `Shader` tab is more comprehensive and provides the best experience.

### Color texture with Affected by Light enabled

The simplest configuration is using an `Image Texture` for the `Color` input.  This will be shaded using the world lighting.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-1.png)](/hmphus/there-blender-exporter/wiki/images/shader-1.png)

### Color texture with Affected by Light disabled

To give the appearance of an illuminated object, connect an `Image Texture` to the `Emission` input.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-2.png)](/hmphus/there-blender-exporter/wiki/images/shader-2.png)

### Color texture with Blended draw mode

To achieve a blended draw mode in There, the `Image Texture` that is connected to `Color` or `Emission` should also connected to the `Alpha` input.

In addition, select `Alpha Blend` as the `Blend Mode` in the `Settings` panel.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-3.png)](/hmphus/there-blender-exporter/wiki/images/shader-3.png)

### Color texture with ChromaKey draw mode

To achieve a chromakey draw mode in There, the `Image Texture` that is connected to `Color` or `Emission` should also connected to the `Alpha` input.

In addition, select `Alpha Clip` as the `Blend Mode` in the `Settings` panel.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-4.png)](/hmphus/there-blender-exporter/wiki/images/shader-4.png)

### Opacity texture (separate)

A separate `Image Texture` with the `Color` output connected to the `Alpha` input can be used as an opacity by selecting `Alpha Blend` as the `Blend Mode`.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-5.png)](/hmphus/there-blender-exporter/wiki/images/shader-5.png)

### Cutout texture (separate)

A separate `Image Texture` with the `Color` output connected to the `Alpha` input can be used as a cutout by selecting `Alpha Clip` as the `Blend Mode`.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-6.png)](/hmphus/there-blender-exporter/wiki/images/shader-6.png)

### Emission texture

A per-pixel emissive effect can be configured by connecting an additional `Image Texture` to the `Emission` input.

Note that this is a DX9 only feature.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-7.png)](/hmphus/there-blender-exporter/wiki/images/shader-7.png)

### Detail texture

An `Image Texture` connected to both the `Detail Color` and `Detail Alpha` inputs will overlay the `Color` image.  It should be configured with a `UV Map` set to a second UV channel (see the "Adding a second UV" section below).

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-8.png)](/hmphus/there-blender-exporter/wiki/images/shader-8.png)

### Lighting texture

An `Image Texture` connected to the `Lighting` input will apply baked lighting to the `Emission` image.  It should be configured with a `UV Map` set to a second UV channel (see the "Adding a second UV" section below).

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-9.png)](/hmphus/there-blender-exporter/wiki/images/shader-9.png)

### Normal texture

An `Image Texture` connected to the `Normal` input can be used to [fake bumps and dents](https://en.wikipedia.org/wiki/Normal_mapping) on the surface of an object without requiring additional vertices.

For proper viewing, the `Color Space` should be set to `Non-Color`.

Tools such as [GIMP](https://docs.gimp.org/2.10/en/gimp-filter-normal-map.html), [CrazyBump](http://www.crazybump.com/), and [AwesomeBump](https://github.com/kmkolasinski/AwesomeBump) can be used to create the normal images.

When using a normal image, the exporter will also include tangents and bitangents in the mesh.

Note that this is a DX9 only feature.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-10.png)](/hmphus/there-blender-exporter/wiki/images/shader-10.png)

### Gloss texture

An `Image Texture` connected to the `Gloss Color` and `Gloss Alpha` inputs will influence the shininess and/or reflectivity of a surface.

A low alpha value will produce specular highlights while a high alpha value will produce a reflection of the environment (specifically, the sky).

In addition to the image are the `Specular Power` (0-511), `Specular`, and `Environment` properties.

[Dan Samuel](http://synthetic-reality.com/history.htm) wrote some [useful information regarding glossy materials](https://www.there.com/blender/doc/blender_doc.html).  It was written for an older version of Blender (2017) and the COLLADA workflow, so the step-by-step does not apply.

Note that this is a DX9 only feature and currently does not render in Blender.

[![Image](/hmphus/there-blender-exporter/wiki/images/shader-11.png)](/hmphus/there-blender-exporter/wiki/images/shader-11.png)

### Two Sided attribute

Under the `Settings` section, check `Backface Culling` for single sided and uncheck for two sided.  This is opposite of the checkbox in Previewer.

[[/images/material-2.png]]

### Adding a second UV

A second UV can be added from the `UV Maps` section of the `Object Data Properties`.  This is only used for detail or lighting textures.

[[/images/material-3.png]]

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

The model can be exported using the menu `File > Export > There Model (.model)`.

In addition, an optional Previewer Settings file (.preview) can be saved with the material configuration.  Note that Previewer may require a refresh (F5) when loading this file to view the correct settings.

Any errors or warnings are displayed at the bottom of the window.  Use `Window > Toggle System Console` for additional details.

[[/images/export-1.png]]

## Limitations

* `Emission`, `Normal` and `Gloss` are [DirectX 9](https://en.wikipedia.org/wiki/DirectX#DirectX_9) (DX9) features only.
* `Gloss` is not currently visible in Blender.  Use Previewer to view.
* There seems to be a limitation to the number of mesh components in a model file.  As such, it is not possible to use `Normal` (which adds tangents and bitangents) along with vertex colors or a second UV.