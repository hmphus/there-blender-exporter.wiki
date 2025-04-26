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
* Check to enable `Import-Export: There Model format` and `Import-Export: There Skute format`

[[/images/install-1.png]]

# Usage

There are many videos on YouTube for learning [how to use Blender](https://www.youtube.com/c/BlenderFoundation) and [how to design for There](https://www.youtube.com/playlist?list=PLx5tEe_GBaLiZw9lIj8oolVIMsqtfT8cR).

The following are highlights specific to designing with Blender for There.  It was written using [Blender 3.1.0](https://www.blender.org/download/releases/3-1/).

:warning: It was discovered that vertex shading does not work correctly with later versions of Blender.

## Templates

As a starting point for designing, download the updated [There Builder Templates](https://www.hmph.us/there/downloads/templates/) which contain files in Blender's native format.

In addition, the [Developer Tool](https://www.hmph.us/there/developer/) can be used to download existing builder items in Blender format.  Find the item and click the `View` link to get the option to download.

[[/images/download-1.png]]

## Formats

Depending on the type of design, one of the following formats will be used:

* [[Model]] - The traditional format for builder items which includes decorations, vehicles, and props.
* [[Skute]] - A format for avatar assets which can be deformed by skeleton animations and spa controlled phenomorphs.