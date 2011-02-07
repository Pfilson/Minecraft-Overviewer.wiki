This is a page to list ideas for changes we want to make to Overviewer, but may be very large or may break backwards compatibility with old map caches. With the new Minecraft save file format on the horizon, now may be a good time to start writing some of these changes.

(Discussion spawned from [Issue #242](https://github.com/brownan/Minecraft-Overviewer/issues/issue/242/))

## render multiple map types (day/night/spawn/...) at once
I'm thinking we have each type write out different chunk names in the cache ("night.###.png" and "day.###.png"), sorta like how cavemode used to do. Then we can just change bits of `chunk.py` and `quadtree.py` to handle these new names, and move the google map generation code out of `quadtree.py` so it only runs once. Overviewer is already nice and object-oriented, so this shouldn't be too complicated. It might need a config file though. -- agrif

## Get `python setup.py install` working
This would involve putting all the free-floating python files into a python package, and moving the front-end code out of `gmap.py` and into its own script (like `overviewer.py` or something). This is a minor feature, but a large code rearrangement, so this might not get done anyway. -- agrif