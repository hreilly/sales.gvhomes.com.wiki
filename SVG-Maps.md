## Minimizing the Madness: SVG Maps
SVG maps are an awesome resource that allows devs to edit elements without having to re-export every time there's a minor change. This is very relevant here, because lot statuses change regularly. However, our complex tract maps export to several hundred unnamed layers if they aren't processed beforehand. The following method takes a little more prep time but saves a lot of hassle down the line. 

When all is said and done, you'll end up with two AI files, one JPG, and one SVG.

I promise, this isn't madness.

<hr>

### The First Map File

1. Use the included template or create a 1600x900px canvas.
1. Set background, logo, and key colors in a way that is consistent with the site style. Life will be a lot easier if you use sitewide colors for the key.
1. Copy in the map you'd like to use. Make sure it has lot numbers.
1. Use a clipping mask and isolate the portion of the map you'd like to display. Rotate the map and any text as necessary.
1. In isolation mode, select all of the lots (including their numbers) that need to be interactive. The goal will be to create a new group that only has the layers we need. Once they are all selected, group them, copy them, exit isolation mode, and paste them on top of the canvas. Select the group, then align it to the original. I usually use direct selection to select a corner lot from the original, then highlight it as the key element and align the new group.
1. Save your AI file as "number.ai", where the number variable is the tract number.

### Creating the Background

1. Send your new group of lots and numbers to the back. At this point, you may need to clear some styling from the original map. If the lots have heavy outlines, turn them off. Everything else should be okay.
1. Export your cleaned up vector file to a 300dpi JPG named "number_background.jpg"; check the "Use Artboards" box. Note, your new group of lots won't be showing up at all right now. Reprocess the JPG with an image optimizer (I prefer RIOT) and size it down to 1600x900px with a quality around 98%.

### Combining Your Work

1. In your AI file, delete everything except the new group of lots you created. Place the new JPG background you created (do yourself a favor and embed it). Send it to the back. If all the other steps have been executed properly, you should have a nice JPG background with your group of vector lots and numbers lined up perfectly on top.
1. Strip out styling on the lots except for background color (some have outlines or an inner glow). Add a 1px border to all lots. You can use the colors in the included example files as a key.
1. Outline all the text on the lot number and make sure they all have the same fill color. There's no reason to have different number colors for different lot statuses. You may also need to make some number placement adjustments, just to keep things clean and lined up.
1. Select the lots and ungroup them. Now they are ungrouped but all on the same layer. Target this layer and from the layers panel menu, select "Release to Layers (Sequence)". Every lot and number should now be on it's own layer.
1. Now the longest but simplest step: rename every lot layer to the actual lot number. So "Layer214" becomes "Lot32". There's no need to rename the numbers, as you won't be doing anything with them in the future.
1. Save this file as "number_composite.ai". 

### Refining the SVG

1. From this new AI file, export your work to an SVG. Be sure to check "Use Artboards" in the export dialogue. This will export a file named "number_composite-01.svg". In the SVG dialogue, select "Styling: Internal CSS", "Font: Convert To Outlines", "Images: Embed", "Object IDs: Layer Names", "Decimal: 2", and check the "Responsive" box.
1. Open the SVG with an IDE. This next part can get a little tricky and go wrong if not executed properly. Look for the CSS at the top of the file. Default SVG classes typically look like cls-1, cls-2, etc., and won't contain much information other than fill and stroke color. Identify the colors being used. Use CTRL+F to locate all instances of the class name being used for a particular color.
1. Use a "Find and Replace" command to rename a nondescript class like "cls-1" to something like "map-light-grey". You'll be able to see the execution of this in the included SVG example file. It's very important that you replace all instances of "cls-#" with the new name. Otherwise, you'll be getting rid of a class that elements are dependent on. If something goes wrong, you can always start over be re-exporting your composite map to an SVG.
1. For the sake of aesthetics, remove any text between the title tags so it doesn't show on hover.
1. To test your code edits, copy and paste your SVG code to the "Map SVG" field on the tract page. By not uploading an SVG file directly, we don't have any outdated files hanging out in the media library. Using pure code means we keep everything 100% up-to-date. Bring it live! If everything works, save over the original SVG code.

### Editing the SVG

1. Open your "number_composite.svg" file. Don't edit the code that is already in Wordpress. To make sure revisions stay consistent, always update and save over the original SVG file.
1. After all that initial work, it's now incredibly simple to change the color of a particular lot. This is where your naming process comes in handy. Simply use CTRL+F to look for the lot you want to change. Let's say "Lot34" was available but now it's sold. You use CTRL+F to navigate to "Lot34" in the file. It currently has the "map-green" class. Change this to "map-light-grey".
1. Test the new edits in Wordpress. If everything is working properly, save your updated code over the original SVG file.