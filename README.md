# PollinatorProjects

Low-cost, DIY tools for recording pollinators in the field, made during a remote residency at the **EU Science Hub JRC Makerspace** (Milan, Italy) in 2021.

There are three projects. Each has a step-by-step PDF tutorial in this repo.

| Project | What it does | Tutorial |
|---|---|---|
| Phone camera trap | Uses a phone as a webcam and grabs a photo whenever an insect moves on a flower | [PHONE CAMERA TRAP TUTORIAL.pdf](PHONE%20CAMERA%20TRAP%20TUTORIAL.pdf) |
| CO₂ knock-out pot | Briefly sedates a caught insect with CO₂ so it can be photographed and identified, then released | [BUILDING A CO2 KNOCK-OUT POT FOR INSECTS.pdf](BUILDING%20A%20CO2%20KNOCK-OUT%20POT%20FOR%20INSECTS.pdf) |
| AR with biological recording | Uses a tiny printed marker beside a pollinator to trigger augmented reality on a phone | [BASIC AUGMENTED REALITY WITH BIOLOGICAL RECORDING.pdf](BASIC%20AUGMENTED%20REALITY%20WITH%20BIOLOGICAL%20RECORDING.pdf) |

---

## 1. Phone camera trap

<img src="docs/camera-trap-setup.jpg" width="48%"> <img src="docs/camera-trap-capture.jpg" width="48%">

A phone on a tripod points at a flower and streams to a laptop as a webcam. A Processing sketch ([`phoneCameraTrap.pde`](phoneCameraTrap.pde)) compares each frame with the last and saves a frame when enough pixels change, so you get photos of visitors without standing over the plant. The motion-detection code is adapted from Daniel Shiffman's Coding Train example.

**You need:** a laptop with [Processing](https://processing.org/) and its Video library, a phone with a webcam app (the tutorial uses EpocCam on iPhone; Android phones, DSLRs or any webcam also work), and a tripod.

**Tuning:**
- Motion sensitivity is the `15` in `if (abs(lerpXstored-lerpX) > 15)` (around line 113); raise it to make the trap less sensitive.
- How many detections it takes before a frame is saved is set by `camCount % 2` a few lines below.
- The sketch selects the camera with `cameras[31]`. Run it once, look at the printed camera list, and change the index to match your phone.
- Tie the flower stem to a cane so wind doesn't trigger it.

## 2. CO₂ knock-out pot

<img src="docs/knockout-pot.jpg" width="30%">

*The first, rough prototype: it works, but it was put together quickly from what was to hand.*

Made from a bicycle CO₂ pump, the valve from an old inner tube and a small clear plastic pot. Released very slowly, the CO₂ knocks an insect out for about 30–60 seconds, long enough for close-up photos. Some groups (for example flies) are more fragile than others, and repeated doses on the same insect should be avoided. Full build steps and handling notes are in the PDF.

## 3. Augmented reality with biological recording

A small hand-drawn marker placed in the scene acts as an anchor for an AR overlay, built in Spark AR (`ARqueen/` and `basicTarget/` are the Spark AR projects, `ARqueen/qe2.mov` is a screen recording of it working).

> **Note:** Meta discontinued Spark AR in 2025, so this project is kept as documentation of the method rather than something you can still build as-is.

### Selfies with pollinators

<img src="docs/pollinator-selfie-finger.jpg" width="30%"> <img src="docs/pollinator-selfie-ar.jpg" width="62%">

Alongside the AR markers, the residency played with the idea of taking selfies *with* pollinators: drawing a face on a fingertip and letting an insect land on it, or using AR to drop a portrait into the frame beside a bug on a flower. A light-hearted way to get people looking closely at insects and photographing them well enough to identify.

*The David Bowie portrait in the AR test, and any other celebrity images in the project files (such as the Queen in `ARqueen/`), belong to their owners and are not covered by this repository's licence.*

---

## Repository contents

```
phoneCameraTrap.pde      Processing sketch for the camera trap
ARqueen/                 Spark AR project, 3D models, textures and demo video
basicTarget/             Minimal Spark AR marker-tracking project
*.pdf                    Step-by-step tutorials for each project
docs/                    Images used in this README
```

## Licence and credits

Code by Sam Rees is [MIT](LICENSE) licensed; tutorials and photos are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Some files are by other people and keep their own licences, credited in [CREDITS.md](CREDITS.md).

Made by Sam Rees during the Pollinator residency at the JRC Makerspace, EU Science Hub, 2021.
