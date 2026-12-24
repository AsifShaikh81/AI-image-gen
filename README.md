## Features
- Tools -select, brush , pan ,erase
- Ai editing options - bg remover , ai refreshment(not working)
- Ai filters -  toonify, ghibli , cyberpunk , oil painting
- Ai image expansion - 1:1, 16:9, 4:3, 3:2. 21:9. 9:16, 4:5, 2:3

## Why One Model?

I started this project with **FLUX.1-Kontext-dev** because it was available on a free tier. While building, I found it had no support for image expansion. I considered adding separate models for individual features (for example, rembg for background removal), but chaining several models would have made the app slower and more complex to maintain.

So I consolidated everything onto a single model, **Nano Banana 2**, served through fal.ai. One model now handles:

- AI editing and background removal
- Style filters (Toonify, Ghibli, Cyberpunk, Oil Painting)
- Image expansion across 8 aspect ratios

**Trade-off:** relying on one model keeps the architecture simple and the integration consistent, but it means every feature shares the same latency profile and provider. In my testing, edits took about 14 seconds on average (11 runs in dev mode).

