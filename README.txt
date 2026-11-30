RAGDOLL ARENA — GRINNER BUILD

Files:
- index.html
- models/Grinner.fbx
- textures/Grinner_Albedo.png

Run:
1. Keep the folder structure intact.
2. Serve this folder from a local web server (ES modules and FBX texture loading need HTTP/HTTPS; do not open index.html as file://).
3. Open the served page in Meta Quest Browser and enter VR.

Combat:
- Right controller trigger: fire pistol.
- Left controller trigger: blade strike.
- Fast hand swings/punches: deal damage.
- Hold grip near a limb and yank: tear the limb joint.
- Thumbstick click: respawn the target.

The target has 100 HP, pursues the player, and attacks at close range. It only goes down after its health reaches zero and automatically respawns after five seconds. The target is driven by custom Verlet physics/AI; it is not a full rigid-body physics simulation.

The Grinner model is included from the user-provided archive. Verify its permissions before publishing or redistributing the project.
