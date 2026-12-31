# Mission supervisor reconstruction

[한국어](README.ko.md) · [Technical record](README.en.md) · 2026 Kookmin University Autonomous Driving Competition, preliminary round

This repository contains a hardware-independent Python reconstruction of mission supervision patterns from the SKKU EMP team's ROS 2 / Unity preliminary work. It is not the submitted team source.

![Illustrative consecutive-frame confirmation and emergency override in the portable mission supervisor](docs/portfolio-overview.svg)

## Design

The supervisor accepts structured sensor observations rather than raw camera/LiDAR/IMU signals. It selects a mission state and returns bounded steering/speed requests.

- WAIT_GREEN: wait for consecutive green observations.
- CONE: use valid cone-path information; otherwise conservative low-speed straight fallback.
- LANE: follow lane observations; cap speed in school zones and degrade on lane loss.
- FINISHED: retain stop.
- Emergency override: stop independently of mission state and require consecutive clear observations before release.

## Code and tests

```bash
python -m unittest discover -s tests -v
```

[Mission supervisor](src/mission_supervisor.py) · [Tests](tests/test_mission_supervisor.py) · [Provenance](docs/provenance.md)

Team planning records identify ROS 2 setup, framework work, sensor integration and debugging; original file-level authorship is not available. The personal public artifact is the reconstructed supervisor and its tests. It does not include perception, ROS communication, exact team calibration or the simulator. Decision-logic tests are not vehicle-safety or driving-performance evidence.
