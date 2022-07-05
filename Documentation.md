# UCF SST CitySim Dataset Format

## Trajectory Data
The UCF SST CitySim dataset contains vehicle trajectories captured using drone videos. The videos were captured at **30 frames per second**. Each row in the trajectory dataset represents a vehicle waypoint at a single frame in the video. Additionally, the dataset describes the rotation-aware vehicle bounding box in each row.

### Dataset Variables

Name | Description | Unit
-- | -- | --
frameId | Frame number   of the vehicle waypoint captured at 30 frames per second | -
carId | Vehicle   unique identifier that remains consistent for all vehicle waypoints across   the entire video | -
carCenterX | Pixel   x-coordinate of vehicle bounding box center point | Pixel
carCenterY | Pixel   y-coordinate of vehicle bounding box center point | Pixel
boundingBox1X | Pixel x-coordinate   of vehicle bounding box vertex 1 | Pixel
boundingBox1Y | Pixel   y-coordinate of vehicle bounding box vertex 1 | Pixel
boundingBox2X | Pixel   x-coordinate of vehicle bounding box vertex 2 | Pixel
boundingBox2Y | Pixel   y-coordinate of vehicle bounding box vertex 2 | Pixel
boundingBox3X | Pixel   x-coordinate of vehicle bounding box vertex 3 | Pixel
boundingBox3Y | Pixel   y-coordinate of vehicle bounding box vertex 3 | Pixel
boundingBox4X | Pixel   x-coordinate of vehicle bounding box vertex 4 | Pixel
boundingBox4Y | Pixel   y-coordinate of vehicle bounding box vertex 4 | Pixel
carCenterXft | X-coordinate   of vehicle bounding box center point in feet | Feet
carCenterYft | Y-coordinate   of vehicle bounding box center point in feet | Feet
boundingBox1Xft | X -coordinate   of vehicle bounding box vertex 1 in feet | Feet
boundingBox1Yft | Y -coordinate   of vehicle bounding box vertex 1 in feet | Feet
boundingBox2Xft | X -coordinate   of vehicle bounding box vertex 2 in feet | Feet
boundingBox2Yft | Y -coordinate   of vehicle bounding box vertex 2 in feet | Feet
boundingBox3Xft | X -coordinate   of vehicle bounding box vertex 3 in feet | Feet
boundingBox3Yft | Y -coordinate   of vehicle bounding box vertex 3 in feet | Feet
boundingBox4Xft | X-coordinate   of vehicle bounding box vertex 4 in feet | Feet
boundingBox4Yft | Y -coordinate   of vehicle bounding box vertex 4 in feet | Feet
carCenterLat* | Global latitude   of vehicle bounding box center point | Degrees
carCenterLon* | Global   longitude of vehicle bounding box center point | Degrees
boundingBox1Lat* | Global   latitude of vehicle bounding box vertex 1 | Degrees
boundingBox1Lon* | Global   longitude of vehicle bounding box vertex 1 | Degrees
boundingBox2Lat* | Global   latitude of vehicle bounding box vertex 1 | Degrees
boundingBox2Lon* | Global   longitude of vehicle bounding box vertex 1 | Degrees
boundingBox3Lat* | Global   latitude of vehicle bounding box vertex 1 | Degrees
boundingBox3Lon* | Global   longitude of vehicle bounding box vertex 1 | Degrees
boundingBox4Lat* | Global   latitude of vehicle bounding box vertex 1 | Degrees
boundingBox4Lon* | Global   longitude of vehicle bounding box vertex 1 | Degrees
speed | Vehicle   waypoint speed | Miles per   Hour
heading | Vehicle   waypoint heading | Degrees
laneId | Waypoint lane   number according to the supplementary lane map | -

*\*Only provided for US-based locations*

### Coordinate System
The pixel coordinate system is highlighted in Figure 1.

![image](https://user-images.githubusercontent.com/3506082/177387608-aa9fbeaf-72de-4711-a0b6-7eed1af54d58.png)

### Lane Data
A lane map png file is provided for each location to describe the lane numbers. An example can be seen in Figure 2.


## Base Map

## Signal Timing