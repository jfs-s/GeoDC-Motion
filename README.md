# GeoDC-Motion

**Geometry-Aware Decomposition and Collaborative Modeling for Text-to-Motion Generation**



![Figure 1. A high kick illustrates geometry-aware dual-stream RVQ, a jumping half turn illustrates the interleaved bidirectional SSM, and a knee hug illustrates shared soft-screw coupling.](previews/fig01-method-overview.png)

*Figure 1. From left to right: a high kick, a jumping half turn, and a knee hug.*

GeoDC-Motion generates 3D human motion from text. A high kick, for example, requires the knee to extend as the foot moves forward. GeoDC-Motion represents joint rotations and positions in two streams: it multiplies rotations in order on SO(3) and adds corrections to positions and other Euclidean features. Interleaved bidirectional scanning and cross-stream temporal alignment keep the streams at the same stage of the action. A shared soft screw coupling mechanism helps the predicted rotations and positions describe the same pose.

## Motion gallery

![Figure 1. From left to right: a forward high kick, a jumping half turn, and a two-handed knee hug.](previews/fig01-motion-examples.gif)

The first three rows link the individual demonstrations in **Figure 1** to the corresponding comparisons in **Figure 14**. Each comparison shows **T2M-GPT**, **MLD**, **MotionDiffuse**, **MoMask**, and **GeoDC-Motion**, from left to right.

| Motion | Figure 1 | Figure 14 | What to look for |
| :--- | :---: | :---: | :--- |
| Forward high kick | [1a](videos/fig01a-high-kick.mp4) | [Row 1](videos/fig14-01-high-kick.mp4) | Does the lower leg extend forward after the knee rises? |
| Jumping half turn | [1b](videos/fig01b-half-turn-jump.mp4) | [Row 2](videos/fig14-02-half-turn-jump.mp4) | Which way does the person face after landing? |
| Two-handed knee hug | [1c](videos/fig01c-knee-hug.mp4) | [Row 3](videos/fig14-03-knee-hug.mp4) | Do both hands reach the raised right knee? |
| Standing long jump | — | [Row 4](videos/fig14-04-standing-long-jump.mp4) | How does the arm swing change between takeoff and landing? |
| Taekwondo spin kick | — | [Row 5](videos/fig14-05-taekwondo-spin-kick.mp4) | Does the torso turn as the kicking leg extends? |
| Overhead carry | — | [Row 6](videos/fig14-06-overhead-carry.mp4) | Do the hands stay above the head while the person walks? |

[![Standing long jump: five methods shown side by side. Open the full-resolution MP4.](previews/fig14-standing-long-jump.gif)](videos/fig14-04-standing-long-jump.mp4)

*Figure 14, row 4. “A person swings both arms back and jumps forward, landing on both feet.”*



<details>
<summary>Text prompts for all six comparisons</summary>

1. A person takes two steps forward, kicks their right leg forward as high as possible, then returns to a standing position.
2. A man jumps high in the air doing a half turn and lands on both feet facing the opposite direction.
3. A man standing on one leg grabs his raised right knee with both hands and puts his foot back down.
4. A person swings both arms back and jumps forward, landing on both feet.
5. He performs spin kick with taekwondo skills.
6. A person bends down to pick up a box, then walks forward holding it above their head.

</details>

## Ablation videos

These videos animate the joint sequences used in the paper. The moving markers on each plot identify the frame shown above it.

| [Figure 11 · Scan strategies · 4.4 s](videos/fig11-scan-strategies.mp4) | [Figure 13 · Full-body consistency · 3.8 s](videos/fig13-jumping-jacks-fk.mp4) |
| :---: | :---: |
| [![Scan strategies](previews/fig11-scan-strategies.gif)](videos/fig11-scan-strategies.mp4) | [![Shared soft-screw coupling](previews/fig13-jumping-jacks-fk.gif)](videos/fig13-jumping-jacks-fk.mp4) |

### Figure 11 · Stepping forward before reaching down

> a person takes a step forward, squats down, places their right hand on the ground in front of them, moves their hand slightly counter clockwise then stands up.

Compare **no scanning**, **separate scanning**, and **interleaved scanning** in the state space model (SSM). Blue and red show the person’s left and right limbs, respectively. A ring marks the right wrist. The solid line tracks forward displacement of the root joint from its starting position. The dashed line tracks right wrist height above the floor. The three examples use the same prompt.

With interleaved scanning, the root moves 0.64 m forward in the first 1.6 s. The right wrist reaches its lowest point, 0.15 m above the floor, at 3.0 s. By 4.0 s, the person is standing again, facing roughly the original direction.

### Figure 13 · Three jumping jacks

> a person performs three jumping jacks.

Compare **no coupling**, **decoupled rotation and translation**, and the **full model**. Solid lines show directly predicted joint positions. Dashed gray lines show positions reconstructed from the predicted rotations using forward kinematics (FK). At each frame, the plot reports the mean 3D distance between corresponding positions across the 21 non-root joints, in millimeters.

## Implementation Details

GeoDC-Motion is implemented in PyTorch and trained on an NVIDIA RTX 6000D GPU with 84 GB of memory. Training consists of three stages: dual-stream motion tokenization, masked token generation, and residual token generation. The motion tokenizer and the CLIP text encoder remain frozen during generator training.

### Motion representation and tokenization

| Setting | HumanML3D | KIT-ML |
| :--- | :---: | :---: |
| Number of joints | 22 | 21 |
| Motion feature dimension | 263 | 251 |
| Frame rate | 20 FPS | 12.5 FPS |
| Temporal downsampling factor | 4 | 4 |
| Quantization levels per stream | 6 | 6 |
| Codebook size per level | 512 | 512 |

Joint rotations are represented on SO(3), while the remaining motion features are represented in Euclidean space. Both streams use independent codebooks, with tokens aligned by temporal position and quantization level. Each four-frame motion segment is represented by six rotation tokens and six Euclidean tokens.

- **Rotation stream.** Each codeword is parameterized using a continuous 6D rotation representation and converted into a rotation matrix through orthonormalization. Codewords are selected using the mean geodesic angle across joints. Residuals are computed through relative rotations, and reconstruction proceeds by multiplying the selected rotations in quantization order.
- **Euclidean stream.** Codewords are selected using Euclidean distance. Residuals are computed by vector subtraction, and reconstruction proceeds by summing the selected codewords.
- **Codebook optimization.** Both streams use data-driven initialization and straight-through gradient estimation. Rotation codebooks are optimized through gradient descent using squared chordal distance, with a commitment loss weight of 0.25. Euclidean codebooks are updated using an exponential moving average with a decay factor of 0.99.

The quantized features from both streams are fused and passed to a shared decoder. Forward kinematics supervision and rotation–position consistency supervision are incorporated into tokenizer training with weights of 0.5 and 0.25, respectively.

### Generator architecture

The masked and residual generators use the same architectural design but are trained separately. The masked generator predicts the first quantization level of both streams, while the residual generator progressively predicts levels 2–6 conditioned on previously generated tokens.

| Component | Configuration |
| :--- | :--- |
| Text encoder | CLIP ViT-B/32 (frozen) |
| Transformer layers | 8 |
| Hidden dimension | 384 |
| Feed-forward dimension | 1,024 |
| Attention heads | 6 |
| Transformer dropout | 0.2 |
| Text condition dropout | 0.1 |
| Cross-attention dropout | 0.1 |
| SSM inner dimension | 192 |
| SSM state dimension | 16 |
| SSM convolution kernel size | 4 |
| SSM time-step rank | 24 |
| CTCA projection dimension | 128 |
| CTCA temperature | 0.1 |
| Soft-screw coupling hidden dimension | 256 |

Within each generator, the two streams are first processed by their respective Transformers. Their features are then interleaved and processed by a bidirectional state space model (SSM). After separating the streams, text cross-attention injects token-level language information. Shared soft-screw coupling subsequently provides a common pose reference for both prediction heads.

Cross-stream temporal contrastive alignment (CTCA) is applied during training and does not introduce an additional inference stage.

### Training configuration

The following settings are used to train the full generators on HumanML3D.

| Hyperparameter | Masked generator | Residual generator |
| :--- | :---: | :---: |
| Optimizer | AdamW | AdamW |
| Learning rate | 0.0002 | 0.0002 |
| Adam betas | (0.9, 0.99) | (0.9, 0.99) |
| Batch size | 1,024 | 1,024 |
| Weight decay | 0.01 | 0.01 |
| Warm-up steps | 500 | 500 |
| Learning rate schedule | Cosine decay | Cosine decay |
| Gradient clipping | 1.0 | 1.0 |
| CTCA loss weight | 0.05 | 0.05 |
| Random seed | 3407 | 3407 |

Model checkpoints are selected according to validation FID. The full model contains approximately 59.53 million generator parameters, excluding the frozen motion tokenizer and CLIP text encoder.

### Inference settings

| Hyperparameter | Value |
| :--- | :---: |
| Masked generation iterations | 18 |
| Classifier-free guidance scale | 4.0 |
| Sampling temperature | 1.0 |
| Residual generation levels | 5 |
| Total quantization levels | 6 |

At inference time, the masked generator iteratively predicts and refines first-level tokens in both streams. The residual generator then completes the remaining five quantization levels. The shared motion decoder reconstructs the final motion sequence from the two sets of generated tokens.

### Evaluation protocol

All generation metrics are evaluated over 20 runs using fixed model checkpoints. We report the mean and the corresponding 95% confidence interval.

| Evaluation setting | HumanML3D | KIT-ML |
| :--- | :---: | :---: |
| Evaluation runs | 20 | 20 |
| Samples per run | 3,200 | 704 |
| Retrieval group size | 32 | 32 |
| Diversity pairs | 300 | 300 |
| Multimodality prompts | 100 | 100 |
| Generations per prompt | 30 | 30 |
| Multimodality pairs | 10 | 10 |
| Initial evaluation seed | 3407 | 3407 |

The HumanML3D evaluation uses the available motion–text pairs in our local dataset. Of the test split IDs, 1,360 were unavailable, including 1,355 mirrored motion IDs. After motion-length filtering, 3,215 samples remained, of which 3,200 were evaluated per run in complete retrieval groups. All HumanML3D generator ablations use the same available test set. Published baseline results are taken from their respective references unless otherwise specified.

### Additional evaluation metrics

**Rotation neighborhood preservation (Recall@10).** For each evaluation run, we randomly extract one four-frame segment from each motion sequence. The nearest neighbor in the original rotation space is identified using squared chordal distance. Recall@10 measures how often this neighbor appears among the ten nearest neighbors retrieved in the quantized feature space. Mirrored counterparts of the same source motion are excluded from the candidate set.

**Cross-stream temporal retrieval (Temporal Recall@1).** We construct a temporal similarity profile for each token using its cosine similarities to tokens at alternating temporal positions within the same stream. The centered and normalized profiles are matched across streams. A retrieval is successful when the highest-scoring candidate corresponds to the same temporal position as the query. Results are averaged over both temporal partitions and retrieval directions.

**Forward kinematics consistency (FK error).** We measure the mean Euclidean distance between directly predicted joint positions and positions reconstructed from the predicted rotations through forward kinematics. The error is calculated over non-root joints and reported in millimeters.
