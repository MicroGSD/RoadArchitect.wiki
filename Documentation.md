TODO: Move http://microgsd.com/Support/RoadArchitectManual.aspx to this Documentation wiki page.

# Quick overview
_Road Architect's primary game objects_



- **Road Architect System** - this script component is treated as the master GameObject for organization purposes. Located at the root level of the hierarchy. (RoadArchitectSystem.cs)
- **Road Object** - this script component is attached to each road created. Contains 42+ options including road width, lane count and terrain options. Located as a child of a Road Architect System GameObject. (GSDRoad.cs)
- **Road Node** - this script component is attached to each road node on a road. Contains 100+ options and is the primary place in which bridges, edge objects and more are created. Located as a child of a Spline GameObject, which is a child of a Road GameObject. (GSDSplineN.cs)
- **Intersection Object** - this script component is attached to each intersection object. Contains dozens of intersection options. Located as a child of the "Intersections" GameObject, which is a child of a Road Architect System GameObject. (GSDRoadIntersection.cs)
- **Splatmap Creator** - this script component is attached to each terrain in the scene. Contains 8 options for creating and exporting splat maps. Located on each Terrain GameObject. (GSDTerrain.cs)

# Quick start
## Tutorial videos
- [Road Architect: Overview](http://youtu.be/AUwud3XklJ8)
- [Road Architect: What can you create in 2 minutes and 30 seconds?](http://youtu.be/DZWYfgDNSoo)
- [Road Architect Tutorial #1: Road Creation](http://youtu.be/IR4lwbnuPVQ)
- [Road Architect Tutorial #2: Bridges](http://youtu.be/Dq4c2Q0wlAs)
- [Road Architect Tutorial #3: Intersections](http://youtu.be/05Pg7U1FHyg)
- [Road Architect Tutorial #4: Extrusion & Edge Objects](http://youtu.be/jQT15NlWIV4)
- [Road Architect Tutorial #5: Splatmap Creation](http://youtu.be/qy71HXR4VBg)
- [Tutorial playlist](http://www.youtube.com/playlist?list=PLr4BO0oWm3C85qgyakKca4pGSAgZyS3nl)

## Building a road
1. Create a Road Architect System GameObject via the Road Architect file menu.
2. Select the newly created Road Architect System GameObject and click "Add road" to add a road (located in the Road Architect System's inspector window).
3. While a road object is selected:
   * **Ctrl+Left-Click** Add road nodes on the terrain while holding ctrl and left-clicking on the terrain location.
   * **Shift+Left-Click** Insertion mode: Insert road nodes on the terrain while holding shift and left-clicking on the terrain location.

## Building an intersection
Drag a node on top of another node. Can be from the same road or different roads. 

To create a 3-way intersection, utilize an end node (a road's first or last node) to create the intersection. 

_Note: You can't create an intersection out of consecutive nodes of the same road._

## Using the Wizard
1. Select the node in which you wish to add an extruded, repeated object or singular object.
1. Switch back to the node where you want the bridge to start. Click "Open Wizard" (the blue button). This will open the creation wizard.
1. Select "Extrusion Objects" or "Edge Objects" from the the creation wizard drop-down.
1. Experiment with the drop-down and its options to explore all of the included assets

## Building a bridge
1. Select the road node where the bridge is to start. 
   * ![](http://microgsd.com/images/man/QuickStartBridge1a.jpg)
1. At the top of the node's inspector window, check "Bridge start". 
   * ![](http://microgsd.com/images/man/QuickStartBridge1b.jpg)
1. Select the road node where the bridge is to end.
   * ![](http://microgsd.com/images/man/QuickStartBridge2a.jpg)
1. At the top of the node's inspector window, check "Bridge end".
   * ![](http://microgsd.com/images/man/QuickStartBridge2c.jpg)
1. Select the bridge start node.
   * ![](http://microgsd.com/images/man/QuickStartBridge1a.jpg)
1. Click "Open Wizard" (the blue button) in the inspector panel. This will open the creation wizard.
   * ![](http://microgsd.com/images/man/QuickStartBridge3a.jpg)
1. Make sure "Completed Bridges" is selected in the creation wizard drop-down.
   * ![](http://microgsd.com/images/man/QuickStartBridge4a.jpg)
1. Single-click on which bridge type to add. Adjust the bridge start and end nodes' heights for desired effect.

# Tips
* Look at the example scenes to see entire road layouts with bridges and more.
* Nodes are the only GameObject to add bridges, railings, signs and similar items. In other words: To add any non-road item you must do so from a Node.
* To add nodes, you must have a road selected. Ctrl-left-click to add a node to the end of the road. Shift-left-click to insert a node anywhere along the spline.
* Creating a custom extrusion and edge objects is performed by clicking the "Create a custom extrusion object" and "Create a custom edge object" in a Node's inspector window.
* Confused? Watch the tutorial videos.

# Road Architect Objects
## Road Architect System GameObject
![](http://microgsd.com/images/man/RoadArchitectSystem.png)
- **Add road** - Adds a road to the system. After clicking this button, the new road will automatically be selected as the active GameObject.
- **Multithreading** - Enables or disables multithreading during road generation.
- **Save mesh assets** - Enables or disables saving of meshes as unity assets.
- **Update all roads** - Updates all roads in the scene. This may take a while depending on the number of roads in the scene.
- **View next intersection** - Changes the sceneview to the next valid intersection. Hotkey "K" works while the Road Architect System GameObject is selected.
- **View next bridge** - Changes the sceneview to the next valid bridge. Hotkey "L" works while the Road Architect System GameObject is selected.

## Road GameObject
### Road options
![](http://microgsd.com/images/man/RoadObject1.png)
- **Gizmos** - Enable or disable most gizmos for this road. Disable mesh collider gizmos via the unity menu if necessary or desired.
- **Lanes** - Select the number of lanes for this road.
- **Lane width** - Modify the width per lane, in meters.
- **Road width** - Displays the road width without considering shoulders, in meters.
- **Shoulders enabled** - Enables or disables shoulders.
- **Shoulders width** - Modify the width of shoulders, in meters.
- **Road definition** - The meter spacing between mesh triangles on the road and shoulder.
- **Use default materials** - When enabled will use default materials for the road system, allowing certain aspects of generation to automatically determine the correct materials to utilize.
- **Max grade enforced** - When enabled enforces a maximum grade on a per node basis.
- **Max road grade** - The maximum road grade allowed on a per node basis.
- **Multithreading** - When enabled allows for multi-threaded road generation.
- **Save mesh assets** - When enabled saves all generated meshes as .asset files.
- ![](http://microgsd.com/images/man/refresh2.png) = Reset to default value.

### Terrain options
![](http://microgsd.com/images/man/RoadObject2.png)
- **Terrain subtraction** - This value, in meters, will be subtracted from the terrain match height to prevent z-fighting.
- **Spline magnitude limit** - Limits the magnitude of the spline nodes. Lower limit is better for typical roads with node - **separation of around 100 to 300 meters. Higher limits will allow for less tension when using very spread out nodes.
- **Height Modification** - Enables or disables height matching for the terrain.
- **Active detail removal** - Enables or disables active detail removal. Memory intensive on large terrains with large amounts of details. Recommended to not use this option and instead remove details and trees via splat maps with other addons.
- **Active tree removal** - Enables or disables active tree removal. Memory intensive on large terrains with large amounts of trees. Recommended to not use this option and instead remove details and trees via splat maps with other addons.
- **Heights match width** - The distance to the left and right of the road in which terrain heights will be matched to the road.
- **Details clear width** - The distance between the road and detail, width wise, in which details will be removed.
- **Details clear height** - The distance between the road and detail, height wise, in which details will be removed.
- **Tree clear width** - The distance between the road and tree, width wise, in which trees will be removed.
- **Tree clear height** - The distance between the road and tree, height wise, in which trees will be removed.
- **Store terrain history separate from scene** - If enabled, stores the terrain history immediately on disk after use, saving memory while in editor.
Terrain history size** - Shows the size, in kilobytes, of the terrain history in memory or on disk.
- ![](http://microgsd.com/images/man/refresh2.png) = Reset to default value.