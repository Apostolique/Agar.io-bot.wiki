* Figure out a math formula the can rank clusters based on their value, their distance as well as their angle relative to a safe angle range.
* Instead of using the main array that contains all the blobs (Virus, opponents, food, etc), create a an intermediate array that can be preserved between each server updates, then compute the difference between the main array and the intermediate array. This will make it possible to know the direction that blobs are moving in, as well as know where they were headed to before exiting the map. Using that new array instead should make the overall algorithm more stable as enemies won't just disappear off the borders and make the food finding / escaping wacky when they suddenly get in vision.
* Find a way to fade out enemies when they are far enough. Instead of making them either considered or not considered, they should gradually fade out until their aren't part of the algorithm anymore.
* Add an efficient splitting algorithm that handles enemies around.
* Adjust the escaping algorithm to work even when split in multiple parts. This can be done by generating enemy angles for each separate blobs, then merging the data into one.
* Handle viruses separately from enemies. The angle for viruses is a bit more complicated than normal enemies as it needs to be computed from their edge to our edge instead of their edge to our center.
* Add code to send viruses towards enemies.
* Strategical virus splitting needs to be added as a defense mechanism.
* Emergency splitting needs to be done when it is impossible to escape.
* The wall and corner code needs to be adjusted. A wall is only meaningful in relation to the enemies that are in the area. By itself, a wall is not an enemy.