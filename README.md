# Smart Trial Nepal

Smart Trial Nepal is a fully offline, single-player 3D driving simulator for Android. The game runs on the phone with no internet connection, no accounts, and no online database.

This repository is a new Unity project. It is separate from the earlier web-based Trial Master Nepal project. Nothing from that web app is stored here.

Gameplay has not been built yet. This first commit only saves the empty Unity project so future work has a safe starting point on GitHub.

## Technology stack

| Item | Choice |
| --- | --- |
| Engine | Unity 6.3 LTS (`6000.3.29f1`) |
| Language | C# |
| Rendering | Universal Render Pipeline (URP) `17.3.0` |
| Platform | Android |
| Template | Universal 3D |
| Play style | Offline, single-player |
| Save data | JSON files and PlayerPrefs on the device |

URP is already assigned in this project:

- The active render pipeline is `Assets/Settings/PC_RPAsset.asset`.
- Lower quality levels use `Assets/Settings/Mobile_RPAsset.asset`, which is the pipeline intended for phones.
- The starting scene is `Assets/Scenes/SampleScene.unity`.

## Objectives

- Build a 3D driving simulator that works completely offline.
- Keep the project light enough to edit on a laptop with 8 GB of RAM.
- Save progress on the device with JSON and PlayerPrefs.
- Keep source files, Unity `.meta` files, `Packages`, and `ProjectSettings` in Git.
- Leave generated folders such as `Library`, `Temp`, `Logs`, and `UserSettings` off GitHub. Unity recreates those when the project is opened.

## What is in this repository

```
Assets/            Game scenes, settings, and future scripts (includes .meta files)
Packages/          Package list Unity uses to restore the project
ProjectSettings/   Unity version, graphics, input, and build settings
.gitignore         Tells Git which generated files to skip
README.md          This explanation
```

Unity also creates `Library`, `Logs`, `Temp`, and `UserSettings` on your computer. Those folders are ignored on purpose. They are large, change constantly, and are not needed to reopen the project.

## How to open the project

1. Install **Unity 6.3 LTS**, version `6000.3.29f1`, through Unity Hub.
2. In Unity Hub, choose **Add** and select this project folder.
3. Open the project and let Unity import packages. The first import can take several minutes and uses extra memory.
4. Open `Assets/Scenes/SampleScene.unity`.

On an 8 GB laptop, close other heavy programs before opening Unity. If the editor feels slow, use the Mobile quality level while testing.

## Local storage (planned)

The finished game will store data only on the device:

- **JSON files** for structured save data, such as progress that is easy to read and update.
- **PlayerPrefs** for small settings, such as volume or the last selected option.

No ASP.NET Core API, REST API, PostgreSQL database, or online login will be used.

## Future features

These are planned only. They are not implemented in this commit.

- A drivable 3D vehicle with offline physics
- A small practice environment for Android
- Touch controls suited to a phone
- Local save and load using JSON and PlayerPrefs
- Simple performance settings for lower-end Android devices

## Git notes

Git LFS is installed on this computer, but it is not required yet. The project files in this first commit are all small text and settings files. LFS can be added later if large models, audio, or video are introduced.

Do not commit passwords, tokens, or license keys. Build files such as `.apk` and `.aab` are ignored.
