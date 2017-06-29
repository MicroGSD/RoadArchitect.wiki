TODO: Move http://microgsd.com/Support/RoadArchitectManual.aspx to this Documentation wiki page.

# Quick overview
_Road Architect's primary game objects_
- **Road Architect System** (RoadArchitectSystem.cs) - this script component is treated as the master GameObject for organization purposes. Located at the root level of the hierarchy.
- **Road Object** (GSDRoad.cs) - this script component is attached to each road created. Contains 42+ options including road width, lane count and terrain options. Located as a child of a Road Architect System GameObject.
- **Road Node** (GSDSplineN.cs) - this script component is attached to each road node on a road. Contains 100+ options and is the primary place in which bridges, edge objects and more are created. Located as a child of a Spline GameObject, which is a child of a Road GameObject.
- **Intersection Object** (GSDRoadIntersection.cs) - this script component is attached to each intersection object. Contains dozens of intersection options. Located as a child of the "Intersections" GameObject, which is a child of a Road Architect System GameObject.
- **Splatmap Creator** (GSDTerrain.cs) - this script component is attached to each terrain in the scene. Contains 8 options for creating and exporting splat maps. Located on each Terrain GameObject.

# Quick start
## Tutorial videos
- [Road Architect: Overview](http://youtu.be/AUwud3XklJ8)]
- [Road Architect: What can you create in 2 minutes and 30 seconds?](http://youtu.be/DZWYfgDNSoo)]
- [Road Architect Tutorial #1: Road Creation](http://youtu.be/IR4lwbnuPVQ)]
- [Road Architect Tutorial #2: Bridges](http://youtu.be/Dq4c2Q0wlAs)]
- [Road Architect Tutorial #3: Intersections](http://youtu.be/05Pg7U1FHyg)]
- [Road Architect Tutorial #4: Extrusion & Edge Objects](http://youtu.be/jQT15NlWIV4)]
- [Road Architect Tutorial #5: Splatmap Creation](http://youtu.be/qy71HXR4VBg)]
- [Tutorial playlist](http://www.youtube.com/playlist?list=PLr4BO0oWm3C85qgyakKca4pGSAgZyS3nl)]
