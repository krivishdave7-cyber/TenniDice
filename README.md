# PingPongSlicing

PingPongSlicing is a three-person 3D ping pong game built in Unity with C# and the Universal Render Pipeline (URP). The design uses a single ball with a 3D Rigidbody, one game manager and one score per round. The planned controls are A, D and Space, with a mouse fallback on the right side of the Game view.

This snapshot is the initial URP project. The available scene contains a Main Camera and a Directional Light. Gameplay and scoring are still to come.

## Open the project

1. Install Unity Hub and [Unity Editor 6000.7.1f1 (Unity 6.7 LTS)](https://unity.com/releases/editor/whats-new/6000.7.1f1). The exact revision is `d6f3d73be958` in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt). If Hub prompts for an upgrade, cancel and select the matching Editor.
2. After cloning or extracting the project, choose **Unity Hub → Projects → Add → Add project from disk**. Select the folder containing `Assets`, `Packages` and `ProjectSettings`.
3. Open the project and let Unity import assets and restore packages. If the template opens the New Scene dialog, dismiss it. In **Window → Package Management → Package Manager**, check **In Project** for Universal RP **17.7.0** and Input System **6.7.0**.
4. In the Project window, open **Assets → Scenes → MainGame** and double-click **SampleScene**. The saved file is [SampleScene.unity](Assets/Scenes/MainGame/SampleScene.unity).
5. Open **Window → General → Console** and press **Play**. Expect a camera background. A red `CS` error indicates a compilation problem. Double-click the first error to locate its source. Stop Play before editing the scene.

The PC and Mobile quality levels each select their own URP asset. An empty Graphics default is expected with these overrides. **Active Input Handling** is set to **Both**. The template actions map A/D to Move and Space to Jump. Game controls are not implemented yet.

## Before the first build

**The build scene list needs repair.** In this snapshot, `Assets/Scenes/MainGame/` is a folder. There is no `MainGame.unity` scene. [EditorBuildSettings.asset](ProjectSettings/EditorBuildSettings.asset) points to `Assets/Scenes/SampleScene.unity`, which is missing. The saved scene ID also differs from the existing scene’s `.meta` ID.

Krivish owns this scene. Coordinate the following steps once, then update this section with the final scene path.

1. Check for a newer team copy of `MainGame.unity` before creating anything. If one exists, use it with its original `.meta` file.
2. Otherwise open the existing SampleScene and use **File → Save As** to save `Assets/Scenes/MainGame.unity` one level above the current scene. Keep the original.
3. In **File → Build Profiles**, open the **Scene List** used by the target platform. Remove only the stale list entry. Drag in the intended scene, enable it and place it first at index 0.
4. Choose **File → Save Project**. Reopen the scene list and confirm that the first entry opens the intended scene. Keep the new scene, its `.meta` file and the updated scene list together.

## Working together

| Owner | Area |
| --- | --- |
| Krivish | GameManager, GameConfig, MainGame and ManagerTest |
| Amber | Attacker, physics and UI |
| Yiming | Cameras, motion and slicing |

- Coordinate scene edits with the owner to avoid simultaneous changes. Agree on public interface changes before editing another member’s files.
- Keep **Visible Meta Files** and **Force Text** enabled. Move or rename assets in Unity’s Project window so their `.meta` files stay paired and references survive across machines.
- Track `Assets/` with its `.meta` files, `Packages/` including both JSON files, and `ProjectSettings/`. The empty `.gitkeep` files preserve empty folders in Git. They can be removed once those folders contain tracked assets.
- The [Unity ignore rules](.gitignore) exclude local caches, IDE files, logs and build outputs. Save builds under `Builds/`. Check `git status --short` before sharing changes.
- Keep the team’s Editor version, package versions and render settings unchanged unless the team approves an update.
