# Percepta

**Beginner 1st Place, BuildingBloCS Hackathon (June 2025)** · Team b25

Percepta is a clip-on camera for glasses that helps blind and visually impaired people notice hazards around them. A small image classifier looks at what's in front of the wearer, and a companion web app reads out a spoken warning ("There is a slippery hole near you") and maps hazards for the community.

This repo holds the hazard classifier (TensorFlow/Keras) and the companion web app prototype (Next.js).

## Model

An 11-class CNN that labels a 300×300 image as one of: `chair`, `door`, `fence`, `garbage_bin`, `no_hazard`, `obstacle`, `plant`, `pothole`, `slippery_hole`, `stairs`, `table`.

- **Architecture:** 4 Conv2D → MaxPool → BatchNorm blocks (32/64/128/256 filters), then Dropout(0.5), Dense(256) and a softmax head. About 17.2M parameters, most of them in the first dense layer.
- **Training:** Adam (lr 1e-4), sparse categorical cross-entropy, 8 epochs, batch size 32, on 4,088 training images.
- **Result:** **67.7% test accuracy** on 410 held-out images (training accuracy reached 99%).

| | Accuracy |
|---|---:|
| Train (epoch 8) | 99.0% |
| Test | 67.7% |

### Known limitations

- **Overfitting:** the gap between 99% train and ~65% test accuracy shows the model memorises the training set. Data augmentation, a pretrained backbone (e.g. MobileNetV2, which would also suit an on-device camera) and early stopping are the obvious next steps.
- **Class imbalance:** `slippery_hole` is about 38% of the training images, while `plant` is about 2%. No class weights were used.
- **Validation set:** the test set doubles as the validation set during training, so the test score is not fully independent.

## Web app

A Next.js 15 PWA prototype in [`website/buildingblocs`](website/buildingblocs/README.md):

- Landing page with a 3D model of the device (React Three Fiber)
- Demo page that speaks a hazard warning with ElevenLabs text-to-speech, falling back to the browser's speech synthesis
- Community hazard map with sample markers (Leaflet)

The demo shows a sample warning. The classifier is not wired into the web app yet.

## Repo structure

```
.
├── model.ipynb          # data loading, training, evaluation, single-image prediction
├── main.py              # diagnostics: class distribution and prediction spread for a saved model
├── requirements.txt
├── data/README.md       # dataset layout and class counts (images not in the repo)
└── website/buildingblocs/  # Next.js companion app
```

## Running it

### Model

Requires Python 3.11.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
```

1. Put the images in `data/dataset/train/<class>/` and `data/dataset/test/<class>/` (see [data/README.md](data/README.md)).
2. Run all cells in `model.ipynb`. Training saves the model as `model.keras`.
3. Optionally, run `python main.py` to check class balance and what the saved model predicts.

### Web app

Requires Node.js 18+.

```bash
cd website/buildingblocs
npm install
npm run dev
```

Then open http://localhost:3000. For ElevenLabs voices, set `ELEVENLABS_API_KEY` in `website/buildingblocs/.env.local`. Without it, the demo uses the browser's built-in speech.

## Team

Built in a weekend for BuildingBloCS 2025 by Kendrick, Wei Chong, Tony and Mahek.

[Presentation slides](https://www.canva.com/design/DAGqDvkS5Ug/ophANXsuXAyyJmTvbrgi4g/edit?utm_content=DAGqDvkS5Ug&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## License

MIT, see [LICENSE](LICENSE).
