# Dog park simulator

A 3D dog game that runs in the browser, built with [three.js](https://threejs.org). Play as Jaxx, a real scruffy mix, or pick one of ten breeds, name it, and take it to the park.

**Play:** https://dog-park-simulator.stanislavlabs.com

## The dogs

**Jaxx** is modelled on a real dog: silver mop, white toes, stub of a tail and a blue harness. His special trick is the head tilt.

The ten breeds: Golden retriever, Siberian husky, Pembroke corgi, standard poodle, Scottish terrier, Border collie, German shepherd, Goldendoodle, Saint Bernard and Old English sheepdog. Each has three coats, its own speed and herding skill, and a special trick.

## Things to do

- Fetch the ball
- Herd six sheep into the pen, against the clock
- Dig up six buried bones
- Clear the hurdles
- Swim the pond, or slide on it when it snows
- Meet the other ten dogs, and play as any of them

## Controls

| Key | Action |
|---|---|
| WASD or arrows | Walk (hold Shift to run) |
| Space | Jump |
| F | Throw the ball |
| B | Bark |
| T | Tricks |
| E | Use whatever is nearby |
| Drag / scroll | Look around / zoom |
| Click a dog | Pet it |

Phones and tablets get a joystick and buttons.

## How it works

Everything is in `index.html`, with no build step and no image or sound files.

- **Bodies:** each breed is a list of soft blobs along a skeleton, melted into one smooth mesh (surface nets) and skinned when the page loads.
- **Fur:** up to 22 instanced shell layers, with hairs and curls read from a small 3D noise texture.
- **Movement:** walk, trot and gallop are worked out from speed and leg length, with two-bone inverse kinematics placing each foot.
- **Sheep:** a flocking model that reacts to the dog's position and herding skill.
- **Sound:** synthesised with the Web Audio API.

three.js 0.180.0 loads from the jsDelivr CDN, so the game needs an internet connection. Progress is saved in the browser.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
