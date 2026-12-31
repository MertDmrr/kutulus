# KUTULUŞ

**English** | [Türkçe](README.tr.md)

A 3D third-person action game made with Unity 6. You play TİN, a small robot that refuses to be scrapped. Bring down five control towers in six minutes, stop the giant robot TUNGA and clear the area.

### [▶ Play in your browser](https://mertdmrr.github.io/kutulus/)

Best on a desktop browser with a mouse and keyboard. The first load takes a while because the build is about 180 MB.

![Fighting on a bridge over the lava river](Gorseller/lav_koprusu.jpg)

| Gameplay | A tower collapsing |
|---|---|
| ![Mission start](Gorseller/oynanis.jpg) | ![Tower destruction, frame by frame](Gorseller/kule_yikimi.jpg) |

## Features

- **Enemies:** 19 robots of two types. Ranged robots take cover and fire bursts; melee robots charge and are stunned when they miss. They patrol, notice the player by sight and sound, and return to patrol when they lose track.
- **Boss fight:** TUNGA rises after the last tower falls. It slams up close, charges from a distance and has a weak point on its chest.
- **Destruction:** towers, walls and crates break into real pieces where they are hit.
- **Open area:** one scene of about 200 x 200 m, split by a lava river with five bridges.
- **Presentation:** opening and ending cinematics, Turkish voice-over, music that changes with the action, minimap and objective list.
- **Performance:** three quality levels, plus scene resolution that adapts to the frame rate.

## Controls

| Key | Action |
|---|---|
| W A S D, Shift, Space | Move, run, jump |
| Mouse, left / right button | Camera, shoot / aim |
| E | Shockwave, or silent takedown from behind |
| C | Slide |
| M, P | Map, pause |

## Tech

Unity 6 (6000.2.11f1), C#, URP, NavMesh, Input System, WebGL and Windows builds. Destructible objects were fractured in Blender (Cell Fracture).

This repository contains the playable web build. The Unity project is not public yet.

## Who did what

Final project for the 3D Game Development Studio course at Istanbul Beykent University, December 2026.

- **Mert Demir:** game design, character drawings (Illustrator), scene layout, direction, playtesting and iteration.
- **AI assistance:** C# code, shaders, 3D models, textures, UI art, sound and music were produced with Claude, using MCP for Unity and Blender.

![Characters from drawing to final model](Gorseller/karakterler.jpg)

## Credits

- Voice: Piper TTS (tr_TR-fahrettin-medium, CC0) with a robot effect, run with sherpa-onnx (Apache 2.0)
- Fonts: Orbitron and Rajdhani (SIL Open Font License)
