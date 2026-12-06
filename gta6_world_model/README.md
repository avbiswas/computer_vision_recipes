# GTA 6 world model

An action-conditioned diffusion transformer that learns to drive in GTA 6 from ~47 minutes of my own gameplay.
You steer with a controller, and the model generates the next frames.

The code lives in its own repo: **[avbiswas/diffusion-world-models](https://github.com/avbiswas/diffusion-world-models)**.

- Weights: [huggingface.co/avbiswas/diffusion-world-models](https://huggingface.co/avbiswas/diffusion-world-models)
- Data: [huggingface.co/datasets/avbiswas/gta-6-driving-84K](https://huggingface.co/datasets/avbiswas/gta-6-driving-84K)
- Video: [youtu.be/dw0XFQ4SPc8](https://youtu.be/dw0XFQ4SPc8)
- Page: [vision.neuralavb.com/gta6-world-model](https://vision.neuralavb.com/gta6-world-model/)

`web/` holds the page. Its videos and images (`web/media/`, `card.png`) are git-ignored and served from R2.
