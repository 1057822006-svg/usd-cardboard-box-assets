# Free USD Cardboard Box Assets for Robotics Simulation

This is a small v0.1 asset pack containing 3 USD/USDC cardboard box assets intended for robotics simulation workflows, especially NVIDIA Isaac Sim / Omniverse-style scene building.

I am a 3D artist, not a robotics software engineer. I am releasing these assets for free and mainly looking for technical feedback from robotics engineers, simulation engineers, and people working with robotic manipulation, warehouse robotics, pick-and-place simulation, and synthetic scene generation.

## What is included

- 3 cardboard box assets in USD/USDC format
- Baked textures from real-world capture
- Preview images for each box
- A simple drop test GIF preview
- Basic physics / collision setup
- Semantic labeling for cardboard box use cases

## Production process

These assets were created from real cardboard boxes using a turntable photogrammetry workflow.

Production steps:

- Real cardboard box capture
- Canon 6D photo source
- Turntable-based photogrammetry workflow
- Mesh cleanup in Blender
- Low-poly optimization / mesh reduction
- Normal map and texture baking
- USD/USDC export
- Collision setup
- Basic rigid-body physics setup
- Drop test preview

## Asset list

### Box 01 — `Box_01_16x11x24_Low`

Approximate physical size: 15.4 x 11.1 x 24.0 cm  
Format: USDC  
Notes: Low-poly optimized cardboard box asset with texture and collision setup.

### Box 04 — `Box__04_53X43X50CM_LOW`

Approximate physical size: 52.9 x 43.1 x 50.1 cm  
Format: USDC  
Notes: Larger cardboard box asset for warehouse / parcel simulation scenes.

### Box 05 — `Collected_BOX_5.30X17X22_HIGH`

Approximate physical size: 30 x 17 x 22 cm  
Format: USDC  
Notes: This is the most detailed test asset in the pack. It uses a more semantic/material-aware setup, where the cardboard body and tape area can use different friction behavior instead of being treated as one uniform surface.

## Intended use cases

- Isaac Sim scene assets
- Robotic manipulation testing
- Pick-and-place simulation
- Warehouse robotics simulation
- Parcel handling scenes
- Synthetic data scene construction
- Contact/collision behavior experiments

## What I would like feedback on

I would especially appreciate feedback on the following points:

1. Are the collision meshes suitable for Isaac Sim workflows?
2. Are the scale, origin, hierarchy, and unit settings reasonable?
3. Are the physics settings useful for pick-and-place or warehouse simulation?
4. For Box 05, is it useful to separate cardboard and tape surface behavior with different friction settings?
5. Is the mesh density appropriate, or should the assets be simplified further?
6. Are the baked textures useful for robotics simulation, or are they too detailed/heavy?
7. What metadata or structure would make these assets closer to production-ready simulation assets?
8. Would you prefer additional formats such as `.usd`, `.usdz`, `.fbx`, URDF reference scenes, or an Isaac Sim demo scene?

## Current status

This is a v0.1 test release. I do not want to claim that these assets are already industrial-standard. The goal is to learn what robotics engineers actually need from 3D simulation assets and improve the package based on feedback.

## Known limitations

- The assets have not yet been validated by a professional robotics simulation engineer.
- The package is currently focused on USD/USDC assets and does not include a full Isaac Sim demo scene.
- Mass, inertia, friction, and collision settings may need adjustment depending on the target simulation use case.

## License

Recommended license: CC BY 4.0.

You may use and modify the assets, but please attribute the creator if you redistribute them. If you need a different license for commercial or research use, please contact the creator.
