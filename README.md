# GeoDC-Motion

**Geometry-Aware Decomposition and Collaborative Modeling for Text-to-Motion Generation**

[All six comparisons · MP4, 35.4 s](videos/fig14-all-comparisons.mp4) · [Individual motions](#motion-gallery) · [Ablation videos](#ablation-videos)

![Figure 1. A high kick illustrates geometry-aware dual-stream RVQ, a jumping half turn illustrates the interleaved bidirectional SSM, and a knee hug illustrates shared soft-screw coupling.](previews/fig01-method-overview.png)

*Figure 1. From left to right: a high kick, a jumping half turn, and a knee hug. The knee hug is a pose-edited illustration.*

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

**Reading the comparisons.** These clips are curated examples, not estimates of average performance. Each video shows the prompt above the characters. All sequences start together; shorter sequences hold their final pose until the longest one ends. The GeoDC-Motion knee hug in row 3 reuses the edited demonstration from Figure 1c, not an unmodified model output. The overhead carry shows body motion only; the box is not rendered.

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
| [![Three scan strategies at 3.00 seconds.](previews/fig11-scan-strategies.png)](videos/fig11-scan-strategies.mp4) | [![Direct and reconstructed skeletons at frame 53.](previews/fig13-jumping-jacks-fk.png)](videos/fig13-jumping-jacks-fk.mp4) |

### Figure 11 · Stepping forward before reaching down

> a person takes a step forward, squats down, places their right hand on the ground in front of them, moves their hand slightly counter clockwise then stands up.

Compare **no scanning**, **separate scanning**, and **interleaved scanning** in the state space model (SSM). Blue and red show the person’s left and right limbs, respectively. A ring marks the right wrist. The solid line tracks forward displacement of the root joint from its starting position. The dashed line tracks right wrist height above the floor. The three examples use the same prompt. The interleaved example uses a different random seed from the other two.

With interleaved scanning, the root moves 0.64 m forward in the first 1.6 s. The right wrist reaches its lowest point, 0.15 m above the floor, at 3.0 s. By 4.0 s, the person is standing again, facing roughly the original direction.

### Figure 13 · Three jumping jacks

> a person performs three jumping jacks.

Compare **no coupling**, **decoupled rotation and translation**, and the **full model**. Solid lines show directly predicted joint positions. Dashed gray lines show positions reconstructed from the predicted rotations using forward kinematics (FK). At each frame, the plot reports the mean 3D distance between corresponding positions across the 21 non-root joints, in millimeters. Lower values indicate closer agreement between the two predictions, not distance to a ground-truth motion.

## Availability

This [repository](https://github.com/jfs-s/GeoDC-Motion) contains visualizations only. Source code and model weights are not included. The full-resolution MP4s run at 20 frames per second. If a video does not play in the browser, download the MP4 from its file page.
