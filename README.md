# TunPlan · Realism prototype (demo build)

Live: https://menuasepoyan.github.io/tunplan-realism-demo/

A static build of an experimental renderer: one example house you can orbit inside and out.
While the camera moves it is drawn in real time; when it rests, the view is path traced and
denoised in the browser. The path-traced mode needs WebGPU (current Chrome or Edge on a computer
with a dedicated GPU is best); other browsers get the real-time view only. About 145 MB is
downloaded on first load.

## Third-party assets

- Sofa: *Glam Velvet Sofa*, © 2021 Wayfair, LLC, licensed CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/), from the Khronos glTF Sample Assets.
- Sky, surface scans and the other models: Poly Haven (https://polyhaven.com), CC0. Authors and
  source pages are listed in `assets/credits.json`.
- Denoiser weights: Intel Open Image Denoise, Apache-2.0.
- Libraries: three.js, three-gpu-pathtracer, three-mesh-bvh, oidn-webgpu (MIT).
