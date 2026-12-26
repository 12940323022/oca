# Sources and credits

The films in `g/` and the data in this folder show objects and robots made by others. `trials.csv` names the collection, the original object and its license for every trial.

Objects, all changed for these simulations (converted; masses, friction, springs and latches set; some rescaled or given extra joints):

| Collection | By | License |
|---|---|---|
| [Articraft-10K](https://huggingface.co/datasets/camvsl/Articraft-10K) | camvsl | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [ArtVIP](https://huggingface.co/datasets/X-Humanoid/ArtVIP) | X-Humanoid | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [RoboCasa](https://github.com/robocasa/robocasa) | the RoboCasa authors | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Infinigen-Articulated](https://huggingface.co/datasets/princeton-vl/infinigen-articulated) | Princeton Vision and Learning Lab | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Articulated Hinge Objects](https://huggingface.co/datasets/leejason2025/njc-articulated-hinge) | notjustchairs.ai | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [SimReady Articulated Objects, free sample](https://huggingface.co/datasets/projectsim/simready-articulated-objects-sample) | Project Sim | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Robots, joint trees and masses only, converted for the simulator, controller values chosen for these simulations:

| Robot | By | License |
|---|---|---|
| [Vega 1U](https://github.com/dexmate-ai/dexmate-urdf) | Dexmate Inc. | [Apache 2.0](licenses/dexmate-vega.txt) |
| [Wuji Hand 2.2](https://github.com/wuji-technology/wuji-description) | Wuji Technology | [MIT](licenses/wuji-hand.txt) |
| [ProHand Gen2](https://github.com/Proception-AI/pro-models) | Proception Inc. | [BSD 3-Clause](licenses/prohand.txt) for the joint tree and masses. The hand's 3D shapes are proprietary and are not included. |

Simulator: [SuperDex](https://github.com/facebookresearch/project_superdex) 1.2.0.
