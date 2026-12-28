# Describe Around Me

A free, open source web page that uses a phone camera to say what is around you, for blind and low-vision people. In Hindi it is called **आस-पास** (Aas-Paas). There is no app to install and no account. The camera picture is processed on the phone and is not uploaded.

**Open it:** https://sbatra65-blip.github.io/describe-around-me/

## Safety: please read first

This is an experimental aid, not a safety device. **It does not replace a white cane, a guide dog or a sighted helper.**

- It does **not** warn about open pits, drains, wires, glass or water.
- It can miss stairs, steps, people and vehicles. Distances are rough.
- Silence does not mean the way is clear.
- Do not use it to decide when to cross a road.
- It has been tested on photos and videos, and not yet with blind users.

## What it says

- Stairs, and whether they go up or down when it can tell: "Stairs down, 2 metres."
- People and vehicles, and whether they are coming closer: "Person coming, 4 metres."
- Objects on the floor and steps down: "Object on floor, 1 metre."
- Indian vehicles such as auto, car, bus and truck, or "Vehicle" when it is not sure
- Things at home: sofa, table, chair, bed, drawers, shelf, switchboard and more
- Doors and rooms, while walking indoors: "Door ahead, 3 metres." "Kitchen ahead." It knows kitchen, bathroom, bedroom and living room, from the things in them.
- Fruits and vegetables, when you stand still and hold one up or face a stall: "Bitter gourd." It cannot tell whether food is fresh or safe to eat.

Sentences are short, and only one is spoken at a time. A more urgent warning can interrupt.

## How to use it

1. Open the link in Safari (iPhone) or Chrome (Android). Use Wi-Fi the first time, because it downloads about 85 MB of models.
2. Tap the large button, then allow the camera and motion access.
3. Hold the phone upright at chest height, camera facing forward.
4. Walk with your cane. It speaks every few steps, and when you stop or turn. Tap for more detail. Swipe down to pause.

### If the phone gets hot

Turn on **Cool mode**. While you walk and nothing is near, it checks less often and uses a smaller depth picture for every second look. When something is near or coming, it checks at full rate. Some warnings can come later. The big button also turns dark to save power. With Cool mode on or off, the app says so when the phone has become much slower, which usually means that it is hot.

### When the phone hangs on your chest

Choose the camera before you start:

- **Back camera, screen towards you.** The button cannot be reached, so stand still and knock twice on the phone for a description. This needs motion access.
- **Front camera, screen facing out.** The whole screen becomes the button. Touch anywhere for a description, swipe down to pause, and hold for one second to get the other buttons back. The front camera is usually worse in low light, and distances are less certain until "Set distance" is done.

It speaks English and Hindi, and can use your own screen reader instead of its own voice.

## How it works

One HTML file, `index.html`, with no build step. It uses TensorFlow.js for fast detection while walking, and ONNX Runtime Web for everything else.

| File | What it does | Details |
|---|---|---|
| `stairs.onnx` | Finds stairs | [STAIRS.md](STAIRS.md) |
| `vehicles.onnx` | Names Indian vehicles | [VEHICLES.md](VEHICLES.md) |
| `objects.onnx`, `home.onnx` | Name things in homes and shops | [OBJECTS.md](OBJECTS.md) |
| `produce.onnx` | Names fruits and vegetables | [PRODUCE.md](PRODUCE.md) |

Distances and objects on the floor come from a depth model, Depth Anything V2 Small, which is loaded from Hugging Face.

To run your own copy, fork this repository and turn on GitHub Pages, or serve the folder from any `https` web server.

## Help wanted

- Blind and low-vision testers, together with a sighted helper.
- Photos of open pits, drains, broken paving, lifts, escalators and cash counters. Please avoid people's faces and number plates.
- Reports of wrong or missed warnings: open an issue with the exact words it spoke and a photo of the place.

## Licence

The code and the models trained for this project are under the [Apache License 2.0](LICENSE): free to use, change and share, with no warranty.

Third-party parts keep their own licences: D-FINE-S (`objects.onnx`), Depth Anything V2 Small, TensorFlow.js and COCO-SSD are Apache-2.0, and ONNX Runtime Web is MIT. Training photos are credited in the model files above.
