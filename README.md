# Percepta

**Beginner 1st Place at the BuildingBloCS Hackathon (June 2025)**, built by Team b25.

Percepta is a small camera that clips onto a pair of glasses. It looks at the path ahead, spots things a person could trip over or bump into, and says a short warning out loud. It is made for people who are blind or have low vision.

<p align="center">
  <img src="docs/images/app-alert.jpg" alt="Phone notification from Percepta: There is a hazard detected in front of you. Please be careful as there is a garbage bin near you." width="260">
  <br>
  <em>Concept mockup of the alert a user would get.</em>
</p>

> **ELI5:** Imagine a friend sitting on your glasses who keeps an eye on the ground for you. When they see stairs or a puddle, they tap your shoulder and say "careful, there are stairs ahead". Percepta tries to be that friend.

## Contents

- [How it works](#how-it-works)
- [The model](#the-model)
- [How well it works](#how-well-it-works)
- [What could be better](#what-could-be-better)
- [The web app](#the-web-app)
- [What's in this repo](#whats-in-this-repo)
- [Run it yourself](#run-it-yourself)
- [Team](#team)

## How it works

```mermaid
flowchart LR
    A["Camera on glasses<br/>takes a picture"] --> B["Model looks at it<br/>and picks a label"]
    B --> C{"Is it a hazard?"}
    C -- "No" --> A
    C -- "Yes" --> D["Phone says a warning<br/>out loud"]
    D --> E["Hazard is pinned<br/>on a shared map"]
```

1. **See:** the camera takes a picture of what is in front of the wearer every few seconds.
2. **Think:** a machine learning model (a program that learned from examples) looks at the picture and decides what is in it.
3. **Speak:** if it finds a hazard, the phone app reads out a warning, for example "There is a slippery hole near you."
4. **Share:** each hazard can be pinned on a map, so other users get warned before they reach the same spot.

## The model

The model sorts each picture into one of **11 groups**. Ten are things to watch out for, and one means "all clear":

| Things to watch out for | | All clear |
|---|---|---|
| stairs, pothole, slippery hole (puddles, spills) | obstacle, fence, door | no hazard |
| chair, table, garbage bin | plant | |

<p align="center">
  <img src="docs/images/sample-images.jpg" alt="Ten sample training pictures: a bench, a broken drain, wet tiles, indoor stairs, a puddle, a pothole and more." width="700">
  <br>
  <em>A few of the pictures the model learned from.</em>
</p>

### How the model "sees"

The model is a **convolutional neural network (CNN)**, a type of model built for pictures.

> **ELI5:** A CNN looks at a picture the way you'd do a jigsaw. First it notices tiny bits, like edges and corners. Then it puts those together into bigger shapes, like a step or a round hole. At the end it says which group the whole picture looks most like.

```mermaid
flowchart TD
    A["Picture<br/>300 x 300 pixels"] --> B["Block 1: spot edges<br/>32 filters"]
    B --> C["Block 2: spot simple shapes<br/>64 filters"]
    C --> D["Block 3: spot parts of objects<br/>128 filters"]
    D --> E["Block 4: spot whole objects<br/>256 filters"]
    E --> F["Flatten + Dropout 50%"]
    F --> G["Dense layer<br/>256 neurons"]
    G --> H["11 scores, one per group"]
    H --> I["Pick the highest score"]
```

Each block does three things:

- **Convolution:** slides small filters over the picture to find patterns.
- **Max pooling:** shrinks the picture, so the next block sees a wider area at once.
- **Batch normalisation:** keeps the numbers in a steady range, which makes training smoother.

**Dropout** switches off half the connections at random during training, so the model can't lean too hard on any one clue.

| Setting | Value |
|---|---|
| Framework | TensorFlow / Keras |
| Size | about 17.2 million parameters (most are in the dense layer) |
| Training pictures | 4,088 |
| Test pictures | 410 (never used for training) |
| Optimiser | Adam, learning rate 0.0001 |
| Training rounds (epochs) | 8 |

## How well it works

**On pictures it had never seen, the model got 67.7% right.** That's about 2 out of every 3 pictures across 11 groups. Guessing at random would get about 9% right.

| | Accuracy |
|---|---:|
| Training pictures (last round) | 99.0% |
| Test pictures | **67.7%** |

<p align="center">
  <img src="docs/images/accuracy.png" alt="Accuracy chart: training accuracy climbs to about 99%, validation accuracy levels off around 62 to 64%." width="420">
  <img src="docs/images/loss.png" alt="Loss chart: training loss drops close to zero while validation loss stays near 2." width="420">
</p>

> **ELI5:** The red line is how the model does on the pictures it studied. The blue line is how it does on a surprise quiz. It nearly aced its homework but did a lot worse on the quiz. That gap means it partly memorised the pictures instead of learning what stairs or potholes really look like.

## What could be better

We built this in one weekend, so there's plenty to improve:

- **It memorises too much (overfitting).** Showing it more varied pictures would help, such as flipped, rotated or brighter copies of the same images (data augmentation). So would stopping training once quiz scores stop improving (early stopping).
- **Start from a model that already knows pictures.** A pretrained model such as MobileNetV2 has already learned edges and shapes from millions of photos. It's also small enough to run on a clip-on camera.
- **The groups are uneven.** "Slippery hole" has about 1,960 training pictures, while "plant" has about 115, so the model sees some hazards far more often than others. Giving rare groups more weight (class weights) would help. [data/README.md](data/README.md) has the full counts.
- **The quiz did two jobs.** The test pictures were also used to check progress during training, so the 67.7% is a little optimistic. A separate validation set would give a fairer score.

## The web app

The companion app is a Next.js prototype in [`website/buildingblocs`](website/buildingblocs/README.md). It has:

- **A landing page** with a 3D model of the clip-on camera you can spin around (React Three Fiber).
- **A demo page** that shows a sample hazard warning and reads it out loud. It uses ElevenLabs voices if an API key is set, and the browser's built-in voice if not.
- **A hazard map** with sample hazards pinned around the user (Leaflet).

```mermaid
flowchart LR
    U["User taps<br/>'Test Notification'"] --> P["Demo page"]
    P --> API["Text-to-speech route"]
    API -- "Key set" --> EL["ElevenLabs voice"]
    API -- "No key or error" --> BR["Browser's built-in voice"]
    EL --> S["Warning is spoken"]
    BR --> S
```

The demo reads out a sample warning. The model isn't connected to the web app yet.

## What's in this repo

```
.
├── model.ipynb               # loads the pictures, trains the model, tests it
├── main.py                   # checks a saved model: group balance and what it predicts
├── requirements.txt          # Python packages
├── data/README.md            # how the dataset is laid out (pictures not included)
├── docs/images/              # pictures used in this README
└── website/buildingblocs/    # the Next.js companion app
```

## Run it yourself

### The model

You need **Python 3.11**.

```bash
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
```

1. Put the pictures in `data/dataset/train/<group>/` and `data/dataset/test/<group>/`. [data/README.md](data/README.md) explains the layout.
2. Open `model.ipynb` and run all cells. Training saves the model as `model.keras`.
3. Optionally, run `python main.py` to see how balanced the groups are and what the saved model predicts.

### The web app

You need **Node.js 18 or newer**.

```bash
cd website/buildingblocs
npm install
npm run dev
```

Then open http://localhost:3000.

For the ElevenLabs voice, add your key to `website/buildingblocs/.env.local`:

```
ELEVENLABS_API_KEY=your_key_here
```

Without a key, the demo uses the browser's built-in voice.

## Team

Built for BuildingBloCS 2025 by **Kendrick, Wei Chong, Tony and Mahek**.

[Presentation slides](https://www.canva.com/design/DAGqDvkS5Ug/ophANXsuXAyyJmTvbrgi4g/edit?utm_content=DAGqDvkS5Ug&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## License

MIT. See [LICENSE](LICENSE).
