## In Unity:
1. Tag the gameObject as "Grabbable".
2. Assign layer #9 (GrabbableLayer) to this gameObject.
3. Make sure the object has a Box Collider component. You can edit the bounds of the collider (i.e., make the bounds larger) to make it easier for the player to grab the object.
4. The object should also have a Mesh Collider with the Convex property checked.
5. The object should also have a Rigidbody (for physics).

<img width="329" alt="image" src="https://github.com/user-attachments/assets/429ff8bb-4518-4ff4-9525-b9f7b926c03b" />


## Grabbing the object in game:
1. Approach the object. When you are within bounds, you will see a debug message in the console that says "Something is grabbable". 
2. Now, you can grab the object by pressing "m" on your keyboard (as of Feb 12, 2025).
3. Release the item by pressing "m" again. 