# Designed with Devs in Mind

This site is designed to require zero interaction with code on a regular basis. By using a network of ACF relationships and queries, all display relationships should be handled automatically when provided with the necessary information.

## General

* Large images and SVG maps should be kept in a 16:9 ratio for proper sizing.
* Background thumbnails for Plans and Tracts should be 500x500px. See the included PSD template for background color, mask, and opacity settings.
* Community and Tract logos should have a width of 500px.

## To add a new Sales Center:

Eventually, there will be more sales centers, or one will need to be removed, which would follow the same process. To minimize screen clutter and avoid potential issues from day-to-day edits, two post types that only serve a relational purpose have been hidden from the admin menu. They require no updates and pull information directly from other post types.

### To reveal these hidden post types:
1. Go to CPT UI and select “Edit Post Types”
1. Select “Maps” and switch “Show in Menu” to True
1. Repeat this step for “Available Plans”
1. You can now add an entry for the new sales office to each of these post types.
1. Keep naming consistent – these values will be important for the relationship fields that query these posts.
1. Once you’ve added the relevant information to each of these post types, return to the CPT UI settings and switch “Show in Menu” back to False.

## Master Slider “Happiness Walls”

### Adding images to an existing slider:
* Size images to 1600x900px with a black background (if necessary). 
* Run them through an optimizer with a target range of 85-95% quality and a medium chroma subsampling since they will generally be displayed on televisions.
* Individual slides should be set to 6s and have their titles removed from the “Misc” tab so they don’t show on mouse hover.

### Setting up a new slider:
* Set slider width and height to 1600x900, turn off automatic cropping, and select “Full-screen” from the slider sizing method dropdown.
* Select transition: fade and set the speed to 20.
* Activate autoplay, random order, and “start slider when it appears”, then choose the “load slides in sequence” preloading method
* Add an overlay using a button layer with text and background set to rgba(0,0,0,0) and 100vw x 100vh sizing. This eliminates the need to link on every single slide and instead will resolve all click interactions back to the community page. While you may lose some interaction on larger screens with this method, it is the most straightforward (may be a candidate for improvement).
* This is one of the few places you’ll set an actual link. Since these are all individually customized, use the community link that you wish to return to.

## Adding a New Floorplan
Getting floorplans to show up in all relevant locations takes two steps:
1. When you are adding the floorplan, select the relevant parent communities in the "Available at:" filter. This will ensure that it shows up in each applicable "Plans" overview page filter.
1. To manage availability at each individual tract, you need to select the plan from the "Available Plans:" filter on each unique tract page.
This makes it easy to have plans show up in a community even if they aren't currently available in a specific tract and vice versa.

## Adding a New Tract/Editing an Existing Tract
* Maps follow a simple logic flow of SVG > JPG > echo string. If no SVG data is available, you can add a JPG image of the map instead. Otherwise, the template will echo an N/A string.
* Tracts can be added without any map data. Be sure to at least add a link to the interactive map if it is available.
* Available floorplans are displayed in the order they are added to the relationship array.

## Minimizing the Madness: SVG Maps
SVG maps are an awesome resource that allows devs to edit elements without having to re-export every time there's a minor change. This is very relevant here, because lot statuses change regularly. However, our complex tract maps export to several hundred unnamed layers if they aren't processed beforehand. The following method takes a little more prep time but saves a lot of hassle down the line.
1. Use the included template or create a 1600x900px canvas.
1. Set background, logo, and key colors in a way that is consistent with the site style. Life will be a lot easier if you use sitewide colors for the key.
1. Copy in the map you'd like to use. Make sure it has lot numbers.
1. Use a clipping mask and isolate the portion of the map you'd like to display. Rotate the map and any text as necessary.
1. In isolation mode, select all of the lots (including their numbers) that need to be interactive. The goal will be to create a new group that only has the layers we need. Once they are all selected, group them, copy them, exit isolation mode, and paste them on top of the canvas. Select the group, then align it to the original. I usually use direct selection to select a corner lot from the original, then highlight it as the key element and align the new group.
1. Save your AI file as number.ai, where the number variable is the tract number. When all is said and done, you'll end up with two AI files, one JPG, and one SVG.
1. Send your new group of lots and numbers to the back. At this point, you may need to clear some styling from the original map. If the lots have heavy outlines, turn them off. Everything else should be okay.
1. Export your cleaned up vector file to a 300dpi JPG named number_background.jpg. Note, your new group of lots won't be showing up at all right now. Reprocess the JPG with an image optimizer (I prefer RIOT) and size it down to 1600x900px with a quality around 98%.
1. In your AI file, delete everything except the new group of lots you created. Place the new JPG background you created (do yourself a favor and embed it). Send it to the back. If all the other steps have been executed properly, you should have a nice JPG background with a group of vector lots and number lined up perfectly on top.
1. Strip out styling on the lots except for background color (some have outlines or an inner glow). Add a 1px border to all lots. You can use the colors in the included example files as a key.
1. Outline all the text on the lot number and make sure they all have the same fill color. There's no reason to update the lot number color when its status changes. You may also need to make some placement adjustments, just to keep things clean and lined up.
1. Select the lots and ungroup them. Now they are ungrouped but all on the same layer. Target this layer and from the layers panel menu, select "Release to Layers (Sequence)". Every lot and number should now be on it's own layer.
1. Now the longest but simplest step: rename every lot layer to the actual lot number. So "Layer214" becomes "Lot32". There's no need to rename the numbers, you won't be doing anything with them in the future.
1. Save this file as number_composite.ai. 