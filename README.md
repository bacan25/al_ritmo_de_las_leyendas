# Al Ritmo de las Leyendas

🏆 **Winner of Premio Huellas 2023** (Universidad de Medellín)

A 2D rhythm game made in Unity (C#) at university. I built the rhythm engine and coordinated the technical side of a team with design, art and audio.

## How it works

- **Charts from files.** `SongParser` reads standard rhythm-game `.chart` files (song name, the `[ExpertSingle]` track) and turns them into `SongAsset` ScriptableObjects with timed notes and directions.
- **Beat clock tied to the audio.** `RhythmEngine` derives the beat interval from the BPM and fires an `OnBeat` event against `AudioSource.time`, so gameplay follows the music instead of the frame rate.
- **Gameplay loop.** Notes travel to the hit zone, `PlayerInput` resolves hits, `NoteDestroyer` clears misses, and character and enemy animators react on the beat. `GameManager` and `LevelManager` handle the flow between menus and levels.

## Stack
Unity · C# · ScriptableObjects · event-driven gameplay

## Run it
Open the project in Unity Hub with **Unity 2022.3.8f1** and start from `Assets/Assets/Scenes/Inicio.unity`. Levels include desktop and Android builds (`Level_1`, `Level_1_Android+`, `Level_2_Android+`).

---
See also: [3D version](https://github.com/bacan25/AlRitmoDelasLeyendasNow3D) · More of my work: [github.com/bacan25](https://github.com/bacan25)
