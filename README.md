# WiDopTrack

This repository provides the dual-channel Wi-Fi I/Q recordings for Case 1 and Case 2 in **Doppler-based Drone Trajectory Reconstruction via Bistatic Wi-Fi Sensing**.

The study reconstructs a drone's horizontal trajectory from bistatic Doppler measurements on three Wi-Fi links. The `data/` directory contains the six I/Q files.

## Experimental setup

Three commercial Wi-Fi routers transmitted on different channels during the two outdoor flights of a DJI M400. On each link, a USRP X310 recorded two signals through separate, fixed directional antennas. The reference antenna pointed toward the associated router, and the surveillance antenna faced the flight area.

<p align="center">
  <img src="Imgs/system_model1.png" width="44%" alt="Three bistatic Wi-Fi links">
  <img src="Imgs/EXPERIMENTS.png" width="52%" alt="Outdoor experimental setup">
</p>

| Link | Carrier frequency | Case 1 | Case 2 |
| --- | --- | --- | --- |
| 1 | 2.412 GHz | [sur1/case1.dat](data/iq/sur1/case1.dat) | [sur1/case2.dat](data/iq/sur1/case2.dat) |
| 2 | 2.437 GHz | [sur2/case1.dat](data/iq/sur2/case1.dat) | [sur2/case2.dat](data/iq/sur2/case2.dat) |
| 3 | 2.462 GHz | [sur3/case1.dat](data/iq/sur3/case1.dat) | [sur3/case2.dat](data/iq/sur3/case2.dat) |

## Trajectory reconstruction in Case 1

The animation shows the time–Doppler spectrograms of the three links on the left and the drone's horizontal trajectory on the right.

[![Case 1 animation showing the three Wi-Fi links, the initial-state search, and trajectory reconstruction](Imgs/animations/case1_trajectory_reconstruction_en.gif)](https://github.com/meowwwu/WiDopTrack/raw/refs/heads/main/Imgs/animations/case1_trajectory_reconstruction_en.mp4)

[Download the Case 1 video (MP4)](https://github.com/meowwwu/WiDopTrack/raw/refs/heads/main/Imgs/animations/case1_trajectory_reconstruction_en.mp4)

Extended Kalman filtering (EKF) and Rauch–Tung–Striebel (RTS) smoothing yield the coarse trajectory (dashed orange). **JointOpt** weights each retained Doppler observation by its reliability and jointly optimizes the control-point positions. The refined trajectory (green) is shown alongside the drone's onboard real-time kinematic (RTK) positioning data (blue).
For clarity, the animation shows only the EKF–RTS run corresponding to the selected trajectory. In the experiment, EKF–RTS was performed separately for eight candidate initial states, and the smoothed trajectory with the lowest accumulated normalized Doppler error was selected.

## Doppler ridge recovery

For each link, the left panel shows the time–Doppler spectrogram after clutter suppression. The right panel shows the recovered ridge on a different color scale.

We use robust principal component analysis (RPCA) to suppress the background and constant false-alarm rate (CFAR) detection to identify Doppler candidates. Second-order dynamic programming (DP) then tracks the drone's Doppler ridge over time.

- **DP ridge** (dashed white) shows the Doppler estimates recovered by the DP tracker.
- **Retained ridge** (red) marks the observations used for trajectory reconstruction after screening.
- **Ground truth** (cyan) shows the bistatic Doppler shift computed from the drone's RTK trajectory.

### Case 1

| Link | Time–Doppler spectrogram | Recovered Doppler ridge |
| :---: | :---: | :---: |
| 1 | ![Case 1, link 1, time–Doppler spectrogram](Imgs/raw_doppler/case1_link1_raw_doppler.png) | ![Case 1, link 1, recovered Doppler ridge](Imgs/recovered_doppler/case1_link1_recovered_doppler.png) |
| 2 | ![Case 1, link 2, time–Doppler spectrogram](Imgs/raw_doppler/case1_link2_raw_doppler.png) | ![Case 1, link 2, recovered Doppler ridge](Imgs/recovered_doppler/case1_link2_recovered_doppler.png) |
| 3 | ![Case 1, link 3, time–Doppler spectrogram](Imgs/raw_doppler/case1_link3_raw_doppler.png) | ![Case 1, link 3, recovered Doppler ridge](Imgs/recovered_doppler/case1_link3_recovered_doppler.png) |

### Case 2

| Link | Time–Doppler spectrogram | Recovered Doppler ridge |
| :---: | :---: | :---: |
| 1 | ![Case 2, link 1, time–Doppler spectrogram](Imgs/raw_doppler/case2_link1_raw_doppler.png) | ![Case 2, link 1, recovered Doppler ridge](Imgs/recovered_doppler/case2_link1_recovered_doppler.png) |
| 2 | ![Case 2, link 2, time–Doppler spectrogram](Imgs/raw_doppler/case2_link2_raw_doppler.png) | ![Case 2, link 2, recovered Doppler ridge](Imgs/recovered_doppler/case2_link2_recovered_doppler.png) |
| 3 | ![Case 2, link 3, time–Doppler spectrogram](Imgs/raw_doppler/case2_link3_raw_doppler.png) | ![Case 2, link 3, recovered Doppler ridge](Imgs/recovered_doppler/case2_link3_recovered_doppler.png) |

## Download

The six recordings occupy 1.96 GB in total. Install Git LFS and run the following commands.

```bash
git lfs install
git clone https://github.com/lasso-sustech/WiDopTrack.git
cd WiDopTrack
git lfs pull
```

## Read the recordings

Each `.dat` file stores 20.4 s of measured complex baseband samples at 1 MSa/s per channel. The first 20,400,000 samples belong to the reference channel and the next 20,400,000 to the surveillance channel. Each complex sample consists of two little-endian 32-bit floats, I followed by Q.

```python
from pathlib import Path
import numpy as np

path = Path("data/iq/sur1/case1.dat")
n = 20_400_000
if path.stat().st_size != 2 * n * np.dtype("<c8").itemsize:
    raise ValueError("Expected 326,400,000 bytes. Check the Git LFS download.")

iq = np.memmap(path, dtype="<c8", mode="r", shape=(2, n))
reference, surveillance = iq
```
