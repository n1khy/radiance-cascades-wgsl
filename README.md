![Radiance Cascades WGSL](assets/banner.jpg)

# Radiance Cascades WGSL

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

2D Radiance Cascades global illumination library in TypeScript and WebGPU / WGSL, with a headless CPU reference solver and a Three.js shader pass adapter.

Based on Alexander Sannikov's Radiance Cascades formulation, decoupling spatial and angular resolution across geometric cascade intervals:

- **Angular resolution**: cascade $c$ casts $A_c = 4 \cdot s^c$ rays (default scaling factor $s = 4$: 4, 16, 64, 256).
- **Interval bounds**: contiguous intervals starting at $0$ with step $r_0 \cdot s^c$.
- **Merge operator**: $L_c(\mathbf{x}, \theta) = L_c^{\text{local}}(\mathbf{x}, \theta) + \tau_c(\mathbf{x}, \theta) \cdot \frac{1}{s}\sum_{k=0}^{s-1} L_{c+1}(\mathbf{x}, \theta_k)$.
- **Tone mapping**: ACES filmic curve $f(x) = \frac{x(2.51x + 0.03)}{x(2.43x + 0.59) + 0.14}$ with gamma 2.2 encoding.

## Install

```bash
npm install radiance-cascades-wgsl
```

Requires Node.js `>=20` and a WebGPU-capable environment (`@webgpu/types` peer dependency).

## Exported API

All exports are exposed from `radiance-cascades-wgsl` (`src/index.ts`):

- **`CascadeOrchestrator`** — Manages cascade level metadata, WebGPU compute pipeline creation (`init`), VRAM footprint estimation (`calculateTotalVRAMBytes`), viewport resizing (`resize`), output texture access (`getOutputTexture`), and resource cleanup (`destroy`).
  - *Note*: `CascadeOrchestrator` currently allocates textures and compiles compute pipelines; command-buffer dispatch/render loops are not yet implemented in the class.
- **`CPUReferenceCascades`** — Headless CPU solver for testing and verification:
  - `solvePointRadiance(sampleSceneFn, probePos, levels)`
  - `solveDirectionalRadiance(sampleSceneFn, probePos, normal, levels)`
- **`ThreeRadianceAdapter`** — Helper for Three.js fullscreen quad passes:
  - `createShaderPassDefinition(orchestrator)`
  - `updateUniforms(uniforms, exposure, width, height)`
  - `packLightBuffer(lights)` (packs 2D point lights into 32-byte aligned `Float32Array` payloads)
- **`CascadeMath`** — Pure math utilities:
  - `generateCascadeLevels(numCascades, baseInterval, scalingFactor)`
  - `acesFilm(x)` / `toSRGB(linear)`
  - `getRayAngle(rayIndex, rayCount)` / `getRayDirection(rayIndex, rayCount)`
  - `isWithinInterval(distance, intervalMin, intervalMax, epsilon)`
  - `computeBilinearWeights(u, v)` / `interpolateRadiance(c00, c10, c01, c11, u, v)`
- **WGSL Shader Strings**:
  - `sdfSceneShader` — 2D SDF primitives (`sdCircle`, `sdBox2D`, `sdSegment2D`) and `sampleScene`
  - `cascadeRaymarchShader` — `@compute` interval raymarching pass (`CascadeUniforms`)
  - `cascadeMergeShader` — `@compute` hierarchical cascade merge pass (`MergeUniforms`)
  - `cascadeRenderShader` — `@compute` irradiance integration and ACES tonemapping (`RenderUniforms`)
- **Types**: `CascadeLevelConfig`, `RadianceCascadesConfig`, `EmissiveLightSource`, `CascadeTelemetry`, `RadianceProbe`, `SceneHit`.

> **WebGPU note**: `cascadeMergeShader` declares `texture_storage_2d<rgba16float, read_write>`, which requires a WebGPU implementation supporting `rgba16float` read-write storage textures.

## Usage

```typescript
import {
  CascadeMath,
  CascadeOrchestrator,
  CPUReferenceCascades,
  ThreeRadianceAdapter,
} from 'radiance-cascades-wgsl';

// Configure cascade hierarchy and estimate VRAM footprint
const orchestrator = new CascadeOrchestrator({
  numCascades: 4,
  baseInterval: 0.02,
  intervalScaling: 4.0,
  resolution: [800, 600],
});
console.log(orchestrator.getLevels());
console.log(orchestrator.calculateTotalVRAMBytes());

// Initialize WebGPU pipelines & storage textures (in a WebGPU environment)
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter!.requestDevice();
await orchestrator.init(device, 800, 600);

// Headless CPU reference evaluation
const levels = CascadeMath.generateCascadeLevels(3, 0.05, 4.0);
const irradiance = CPUReferenceCascades.solvePointRadiance(
  (x, y) => ({
    dist: Math.hypot(x - 0.5, y) - 0.1,
    radiance: [2.0, 1.0, 0.5],
    isEmissive: true,
  }),
  [0, 0],
  levels,
);

// Three.js shader pass definition & 32-byte aligned light buffer
const passDef = ThreeRadianceAdapter.createShaderPassDefinition(orchestrator);
ThreeRadianceAdapter.updateUniforms(passDef.uniforms, 1.8, 1280, 720);
const lightBuf = ThreeRadianceAdapter.packLightBuffer([
  { position: [0.5, -0.2], radius: 0.15, intensity: 5.0, color: [1.0, 0.8, 0.6] },
]);
```

## Development

```bash
npm run build   # Compile TypeScript to dist/
npm test        # Run Vitest unit suite
```

## Project Structure

```text
radiance-cascades-wgsl/
├── assets/banner.jpg
├── examples/index.html
├── scripts/benchmark.ts
├── src/
│   ├── core/
│   │   ├── CascadeOrchestrator.ts
│   │   ├── CPUReferenceCascades.ts
│   │   └── ThreeRadianceAdapter.ts
│   ├── shaders/
│   │   ├── sdfScene.wgsl.ts
│   │   ├── cascadeRaymarch.wgsl.ts
│   │   ├── cascadeMerge.wgsl.ts
│   │   └── cascadeRender.wgsl.ts
│   ├── types/index.ts
│   ├── utils/math.ts
│   └── index.ts
├── tests/cascades.test.ts
├── package.json
├── tsconfig.json
└── vitest.config.ts
```

## License

Apache License 2.0 © 2026 n1khy. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

### Why this exists (Research Notes)

Realistic bounce lighting usually forces a bad trade: shoot too few rays and the room looks noisy; shoot enough rays and your frame rate dies. Radiance Cascades solves this the way your eyes do — measure sharp, tiny details close up and broad, blurry light far away, then merge the layers together. These notes explain the penumbra bound and how the cascade merge avoids light leaks.

→ [Read the Radiance Cascades write-up on Lunar Paradox Labs](https://labs.lunarparadox.com/spectral-gi-radiance)  
More write-ups: [labs.lunarparadox.com](https://labs.lunarparadox.com/) · Free browser tools: [products.lunarparadox.com](https://products.lunarparadox.com/)
