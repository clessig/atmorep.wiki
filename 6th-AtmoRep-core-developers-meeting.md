Date: 04.11.2024

### Javad intro:
- working in Stefan Kesselheims Group, trying to profile/improve code
- epicure project with BSC => gpu profiling looking at dataloader
    - where is the gpu memory leaking
    - convert venv to Apptainer image (more stable) => follow Apptainer container discussion up with Christian (Atos, Leonardo, JSC, BSC)
    - pytorch profiling

### Announcement:
**develop, epicure-dev, main are all synchronised and up do date with the code used to train new models.**

### How to communicate:
- more active outreach from HClirmrep contributors if they want to contribute certain improvements/ features to Atmorep
- Clear notification from Christian/Ilaria if it is currently undesirable/untimely to integrate develop new features/improvements

### Current Issues:
- Discuss dependencies, what Python Version to target (Simon)
    - only Python 3.9 available at BSC
    - is BSC capable of running docker images ? 
    => follow up in Issue
- configuration (Simon)
    - separate code and configuration
    - make configuration object more parseble
    - paths on different HPC platforms
    => follow up in Issue
- embeddings in develop (Asma)
    - issues with inference on global forecast
    - has bean resolved
- new pretrained model for diffusion model ? (Nishant)
    - global fields for diffusion models vs. 
    => Christian is working on latent space global tiling **URGENT** (best before 27.11.)
    => train on Pangu ?
    => train on Mock with same dimensionality ?
