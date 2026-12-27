# BiSP-MoE for Hyperspectral and Multispectral Image Fusion

BiSP-MoE combines a low-resolution hyperspectral image with a high-resolution multispectral image of the same scene. It reconstructs a high-resolution hyperspectral image that captures fine spatial details, such as roof edges and field boundaries, while preserving the spectral signatures of different materials.

Four experts refine the initial reconstruction by correcting overall brightness, regional contrast, fine spatial detail, and differences between neighboring spectral bands. The model keeps these corrections separate and learns how much each expert should contribute at each pixel. During training, it learns these weights by evaluating how an update on one image region affects reconstruction in another.

## Datasets

We use four airborne hyperspectral scenes.

- **Houston** covers the University of Houston campus and nearby neighborhoods in Texas, USA. The National Center for Airborne Laser Mapping collected the imagery used in the [2013 IEEE GRSS Data Fusion Contest](https://www.grss-ieee.org/community/technical-committees/2013-ieee-grss-data-fusion-contest/).
- **Salinas** shows farmland in California’s Salinas Valley, USA, imaged by the AVIRIS sensor.
- **Pavia Center (Pavia)** shows the city center of Pavia, Italy, imaged by the ROSIS sensor.
- **Pavia University (PaviaU)** shows the University of Pavia campus in Italy, also imaged by ROSIS.

The University of the Basque Country lists Salinas and both Pavia scenes in its [Hyperspectral Remote Sensing Scenes archive](https://www.ehu.eus/ccwintco/index.php?title=Hyperspectral_Remote_Sensing_Scenes).
