# City Chaos: Mini - self-hosted build with GLB loader

## Run locally
The game fetches files, so it must be served over http (double-clicking index.html will not load models).

    cd city-chaos-selfhosted
    npx serve .        # then open the printed localhost address

With no models in `assets/`, the game falls back to the built-in procedural models.

## Add your models
1. Put `car.glb` and `hero.glb` in `assets/` (names are set in `assets/manifest.json`).
2. Model rules:
   - Car: front must face +Z (or set `rotY` in the manifest, in radians). It is auto-scaled to 4.4 units long and placed on the ground.
   - Hero: auto-scaled to 2.3 units tall. It is shown as a static model that bobs while walking. Character customization (skin, hair, clothes) only applies to the built-in character.
   - Name the car's body material `paint` (or `body`) so the paint color picker and the NPC car colors work.
   - Keep the car under about 8,000 triangles and the hero under 5,000 for mid-range phones. Textures 1024px or smaller.
   - Compress with meshopt, for example: `npx gltfpack -i in.glb -o car.glb -cc -tc`
3. When you change a model, bump `"version"` in the manifest so players' caches refresh.

## Hosting on Cloudflare R2 / a CDN
- Put `index.html` and `assets/` on the same site (for example Cloudflare Pages) and it works as is.
- To keep models on a separate R2 bucket, change the two `assets/` paths in `index.html` to the bucket URL and enable CORS on the bucket for your site origin.
- Cache API caching needs https (or localhost).
- Failed downloads retry 3 times, then the game continues with built-in models.
