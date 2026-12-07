# Underwater sonar signal processing and 3D point-cloud reconstruction

A Python simulation of how an active sonar finds objects underwater and maps them in 3D. The notebook builds a sonar ping, simulates the echoes coming back from a seafloor scene, cleans them up with standard signal processing, turns echo times into distances, and scans the scene beam by beam to build a point cloud. Because the scene is simulated, the true geometry is known, so the reconstruction can be checked point by point.

## How it works

### 1. Simulating the signal

The sonar sends a 1 ms ping at 20 kHz, shaped with a Hann window so it fades in and out smoothly. Three objects sit at 8 m, 15 m and 22 m. Each one returns a delayed copy of the ping, with the delay set by the round trip (2 × distance ÷ 1500 m/s) and the amplitude falling with the square of distance. White noise and a 500 Hz hum (like a nearby engine) are added on top. At this point the 22 m echo is completely hidden in the noise.

### 2. Filtering and detection

- A 4th-order Butterworth band-pass filter (15 to 25 kHz) removes the hum and most of the white noise. It is run forwards and backwards (`sosfiltfilt`) so the echoes are not shifted in time, which matters because timing is the measurement.
- A matched filter correlates the recording with the known ping shape. Echoes line up with the ping and spike; noise does not.
- The Hilbert envelope turns each echo into one smooth peak.
- Peaks are kept if they rise above a threshold set from the median of the envelope, which tracks the noise level automatically.

![Signal processing chain](figures/01_signal_processing_chain.png)

### 3. Distance

Each echo time converts to distance with d = c·t / 2. One sample at 100 kHz corresponds to 7.5 mm of range, which sets the timing resolution.

![Range profile](figures/02_range_profile.png)

### 4. 3D reconstruction

The test scene has a bumpy seafloor 10 m down, a rock (sphere, 1.5 m radius), a wreck (3 × 2 × 2 m box) and a pipe (16 m long, 0.5 m radius), all described as surface points with a reflectivity value.

The sonar beam is a 1.5° cone. It is swept from −40° to +40° in azimuth (0.75° steps) and from −75° to −20° in elevation (0.5° steps), for 11,877 pings in total. For each ping, the code finds the scene points inside the beam, builds the noisy recording, runs the detection chain above and keeps the first echo, since that is the nearest surface the sound hits. The range and beam angles are then converted to x, y, z:

```
x = r · cos(elevation) · cos(azimuth)
y = r · cos(elevation) · sin(azimuth)
z = r · sin(elevation)
```

![Point cloud, top-down view](figures/03_point_cloud_top_view.png)

![True scene vs reconstruction](figures/04_scene_vs_reconstruction_3d.png)

## Results

Single-ping distance test:

| True distance (m) | Estimated (m) | Error (cm) |
|---|---|---|
| 8.00 | 8.003 | 0.25 |
| 15.00 | 14.993 | −0.75 |
| 22.00 | 22.012 | 1.25 |

All three echoes were found, including the 22 m one that could not be seen in the raw signal. Every error is within two samples of timing.

Full scan: 10,324 of the 11,877 pings returned an echo. Each cloud point was compared with the nearest true surface point using a KD-tree.

| Object | Points | Mean error (cm) | 95% of points within (cm) |
|---|---|---|---|
| Seafloor | 8,460 | 10.9 | 18.4 |
| Rock | 405 | 8.4 | 17.4 |
| Wreck | 242 | 11.3 | 23.3 |
| Pipe | 1,217 | 8.0 | 15.4 |
| All | 10,324 | 10.5 | 18.2 |

![Error histogram](figures/05_error_histogram.png)

The range itself is accurate to about 1 cm, so most of the 10 cm comes from two other sources. First, an echo can come from anywhere inside the beam, but the point is placed on the beam's centre line; at 20 m the 1.5° cone is about 50 cm wide. Second, the true seafloor points are 25 cm apart, so even a perfectly placed point can be up to about 12 cm from the nearest one.

The cloud also shows two things real sonar images have: acoustic shadows behind the rock and the wreck, where the floor is hidden, and thinner coverage of the far floor, where echoes drop below the threshold.

## Output files

| File | Contents |
|---|---|
| `point_cloud.csv` | x, y, z, range, azimuth, elevation, object label and error for every point |
| `point_cloud.ply` | Coloured point cloud, opens in MeshLab or CloudCompare |
| `point_cloud_interactive.html` | Rotatable 3D view (Plotly), opens in any browser |
| `summary.json` | Simulation settings and headline results |
| `figures/` | The figures shown above |
