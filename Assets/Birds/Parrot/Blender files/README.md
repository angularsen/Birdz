Blender import/re-export for Parrot .fbx files
---
* Start new scene, delete camera and lighting
* Import say Parrot@FlyIdle.fbx
* Delete all the loose "Nub" bones at the root
* Change the animation as you want
* In `Outliner` window, expand `NParrot` and select `Pose` and `Parrot_A01` together (right-click and shift+right-click)
* Go to export FBX window (hit `space`, type `export fbx`)
* In `Export FBX` section
  * 
  *  `Main` tab: FBX 7.4 binary, deselect scale button to the right of `Scale` value, Forward -Z Forward, Up: Y Up. Select all tabs on what to export (Empty, Camera, Lamp, Armat, Mesh, Other)
  * `Animation` tab: Check `Baked Animation`, uncheck all others