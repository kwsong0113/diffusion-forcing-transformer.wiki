## Tasks

During validation and testing, we support two tasks: **video prediction** and **video interpolation**, controlled by `algorithm.tasks`. By default, only video prediction is enabled. To enable video interpolation, set `algorithm.tasks.interpolation.enabled=True`.

-   **Video Prediction**: Given initial frames, predict future frames. This can extend beyond the model’s training horizon using sliding window rollouts. Additionally, setting `algorithm.tasks.prediction.keyframe_density` to a value below 1 allows predicting only keyframes at a lower density, then interpolating to fill in missing frames.
-   **Video Interpolation**: Given only the first and last frames, generate intermediate frames. If the gap exceeds the model’s horizon, interpolation is performed _iteratively_ to fill in missing frames.

For both tasks, we support logging videos and metrics to wandb.

## Logging Videos

Videos are automatically collected from all GPUs and then logged to wandb by rank 0. To prevent excessive video logging, we limit the maximum number of videos logged per validation epoch using `algorithm.logging.max_num_videos`. This cap is applied after gathering videos from all GPUs. The logged videos are named `{task}_vis/video_{i}`, where the left side is the generated video and the right side is the ground truth video.

## Logging Metrics

Metrics are automatically synced across GPUs. We support a comprehensive set of metrics as described below:

### Training

-   **Loss**

### Validation/Testing

-   **Loss** – Computed the same way as training loss but on the validation set
-   **Mean Squared Error (MSE)**
-   **Peak Signal-to-Noise Ratio (PSNR)**
-   **Structural Similarity Index (SSIM)**
-   **Learned Perceptual Image Patch Similarity (LPIPS)**
-   **[Inception Score (IS)](https://arxiv.org/abs/1606.03498)**
-   **[Fréchet Video Distance (FVD)](https://arxiv.org/abs/1812.01717)**
-   **[Fréchet Inception Distance (FID)](https://arxiv.org/abs/1706.08500)**
-   **[Fréchet Video Motion Distance (FVMD)](https://arxiv.org/abs/2407.16124)**
-   **[VBench](https://arxiv.org/abs/2311.17982)**

### Configuring Metrics

You can specify the metrics to compute using `algorithm.logging.metrics=[...]`. For example, to compute only FVD and VBench:

```bash
... algorithm.logging.metrics=[fvd, vbench]
```

For implementation details, see `algorithms/common/metrics/video/video_metric.py`.
