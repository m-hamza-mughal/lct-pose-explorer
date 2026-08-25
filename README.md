# Pose Explorer — LCT Workshop

Interactive companion to the *Basics of Behavior Modelling* session.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/m-hamza-mughal/lct-pose-explorer/blob/main/LCT_pose_explorer.ipynb)

Two views of the same pose, side by side and always in sync: the **SMPL-X body
surface**, and the same pose as **joint positions** — the numbers from the
slides. Play the motion, watch the 22×3 table update, then pause and drag a
joint's rotation ring to see the edit propagate down the kinematic chain.

Runs in Colab, no GPU. Motions are pulled from
[`lxxiao/272-dim-HumanML3D`](https://huggingface.co/datasets/lxxiao/272-dim-HumanML3D)
with HTTP range requests — a few hundred KB, not the 8 GB archive.

## The body model

The surface needs `SMPLX_NEUTRAL_2020.npz`, which is **not redistributable** —
register at [smpl-x.is.tue.mpg.de](https://smpl-x.is.tue.mpg.de) and download it
yourself. Without it the notebook still runs: you get joint positions and
playback, but no surface and no joint editing.

Use of the motion data is governed by the
[AMASS license](https://amass.is.tue.mpg.de/license.html).
