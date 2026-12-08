# PACE-GRPO

**Rethinking Exploration in Online RL with Diffusion-Based Robot Policies**

[Zeeshan Khan](https://zeeshank95.github.io)\*, [Javier Alejandro Lopetegui Gonzalez](https://jlopetegui98.github.io/index.html)\*, [Paul Pacaud](https://paulpacaud.com), [Shizhe Chen](https://cshizhe.github.io/), [Cordelia Schmid](https://cordeliaschmid.github.io/)

Inria, École normale supérieure, CNRS, PSL Research University &nbsp;·&nbsp; \*Equal contribution

**[Project page](https://zeeshank95.github.io/pacegrpo/)**

PACE-GRPO (Persistent Action perturbations for Concentrated Exploration) is an online RL framework for post-training
diffusion- and flow-based generalist robot policies from task success alone. It structures exploration with three
components:

- **Output-space perturbation:** noise is added to the final action output, and denoising stays deterministic.
- **Temporally coherent perturbation:** one action offset is shared by all the actions of a chunk and carried over to the following chunks.
- **Windowed exploration:** perturbations are confined to a short interval of each episode.

We evaluate it with a world action model, Cosmos Policy, and a vision-language-action model, π<sub>0.5</sub>, on
RoboCasa, LIBERO-Plus, DexSuite and a real UR5 robot.

## Code

Code and models will be released in this repository.

## Citation

```bibtex
@article{khan2026pacegrpo,
  title   = {Rethinking Exploration in Online RL with Diffusion-Based Robot Policies},
  author  = {Khan, Zeeshan and Lopetegui Gonzalez, Javier Alejandro and Pacaud, Paul and Chen, Shizhe and Schmid, Cordelia},
  journal = {arXiv preprint},
  year    = {2026}
}
```
