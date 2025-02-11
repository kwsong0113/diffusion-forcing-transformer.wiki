## Overview

**History Guidance** is a family of guidance methods for video generation proposed by the paper. We have implemented the general API for History Guidance in the `HistoryGuidance` class located at `algorithms/dfot/history_guidance.py`. Please refer to the code for more details.

## Commands

You can utilize history guidance by either editing the configuration file or overriding the configuration with command line arguments. The default configuration employs typical conditional sampling (without history guidance).

-   For prediction tasks, edit `algorithm.tasks.prediction.history_guidance`.
-   For interpolation tasks, edit `algorithm.tasks.interpolation.history_guidance`.

### Conditional Sampling (Without History Guidance)

```yaml
history_guidance:
  name: conditional
```
```bash
... algorithm.tasks.{task}.history_guidance.name=conditional
```

### Vanilla History Guidance (HG-v)

```yaml
history_guidance:
  name: vanilla
  guidance_scale: 1 <= float
```
```bash
... algorithm.tasks.{task}.history_guidance.name=vanilla +algorithm.tasks.{task}.history_guidance.guidance_scale={guidance_scale}
```

### Fractional History Guidance (HG-f)

```yaml
history_guidance:
  name: fractional
  guidance_scale: 1 <= float
  freq_scale: 0 <= float <= 1
```
```bash
... algorithm.tasks.{task}.history_guidance.name=fractional +algorithm.tasks.{task}.history_guidance.guidance_scale={guidance_scale} +algorithm.tasks.{task}.history_guidance.freq_scale={freq_scale}
```

### Temporal History Guidance (HG-t)

```yaml
history_guidance:
  name: temporal
  hist_subsequences: List[List[int]]
  hist_weights: List[int]
  # optional:
  gen_segments: List[List[int]]
```
```bash
... algorithm.tasks.{task}.history_guidance.name=temporal +algorithm.tasks.{task}.history_guidance.hist_subsequences={hist_subsequences} +algorithm.tasks.{task}.history_guidance.hist_weights={hist_weights} +algorithm.tasks.{task}.history_guidance.gen_segments={gen_segments}
```

### Stabilization

For conditional sampling, HG-v, and HG-f, you can apply the stabilization technique proposed by Diffusion Forcing to stabilize long rollouts. To do this, use `stabilized_conditional`, `stabilized_vanilla`, or `stabilized_fractional` instead of `conditional`, `vanilla`, or `fractional`, respectively. Additionally, you need to specify the `history_guidance.stabilization_level` parameter (`0 <= float << 1`), which controls the strength of stabilization.
