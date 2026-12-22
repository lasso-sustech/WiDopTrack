# WiDopTrack

This repository provides the dual-channel Wi-Fi I/Q recordings for Case 1 and Case 2 in **Doppler-based Drone Trajectory Reconstruction via Bistatic Wi-Fi Sensing**.

The study reconstructs a drone's horizontal trajectory from bistatic Doppler measurements on three Wi-Fi links. The `data/` directory contains only the six I/Q files, one per link for each flight. The onboard RTK positions used for evaluation in the paper are not included in this release.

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

## Download

The six recordings occupy 1.96 GB in total. Install Git LFS and run the following commands.

```bash
git lfs install
git clone https://github.com/meowwwu/WiDopTrack.git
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

## Illustrations

The [Case 1 animation](Imgs/animations/case1_trajectory_reconstruction_en.gif) illustrates the coarse trajectory search with EKF and RTS smoothing, followed by reliability-weighted control-point optimization (JointOpt). [Download the MP4](Imgs/animations/case1_trajectory_reconstruction_en.mp4).
