1. Import the item model into the Meshes folder and its material into the Materials folder.
2. Create new prefab in the Prefabs folder, using the mesh and the material.
3. Import the icon into the Icons folder.
4. Convert the icon into a 2d sprite.
    1. Select it in the folder and in the Inspector, in the field "Type", choose '2D Sprite'.
    2. Save the project and in the pop-up window choose 'Allow'.
5. Open the prefab to edit it. 
6. Choose the item in the Hierarchy and in the Inspector add a new Collider component.
    - If the item has the a physical collider, a new collider must be a little bigger.
7. In the Inspector, choose created collider component and check the "Is trigger" checkbox.
8. Add "Collectable.cs" script to items components.
9. Click on the item in the Hierarchy with the right button and choose -> Create -> UI -> Image.
    - A new canvas will be created, and the new Image will be its child. We don't actually need this canvas.
    - Move Image object upper in the Heirarchy to inherit the item object itself.
    - Remove the canvas.
9. Choose the image object in the Hierarchy, than open the Icons folder and drag'n'drop the icon sprite to the image field in the Inspector.
10. Open the transform component of the image item. Set all the coordinates and rotations to 0, every scale to 1. Set the size to 50x50.
11. Choose the item object and drag'n'drop the image object from the Hierarchy to the Collectable components field Image, in the items inspector.
12. Here you go! Add the prefab to the game, than run it. When the hero is near the new item (when they trigger the collider) an 'F' button appear on the screen. Press it, and the item should disapear. Open the inventory with an 'I' button and the items icon should be there.
