# FYSETC lightweight X beam for Tulip 2.1

XY joints for a Voron V0.2 with the open-truss FYSETC X beam. This version assumes flat mounting faces and two M3 taps at each end of **both** faces. The taps must be 12 mm apart, center to center, with the same offset from the end on top and bottom.

**Fit status** — Checked in the STL models. A physical test fit is still pending.

![Cross-sections of the original and modified OEM left joint, with the beam end on the left](./images/xy-section.svg)

## Choose one set

| Tulip configuration | Files to print |
| --- | --- |
| OEM idlers | [OEM Idlers](./STLs/OEM%20Idlers/) |
| Live idlers | [Live Idlers](./STLs/Live%20Idlers/) |

Print one left upper, left lower, right upper and right lower from the same folder. Use the [Tulip print settings](../../../STLs/README.md) and the original print orientations. All other gantry parts stay stock for your chosen idler configuration.

## What changed

- **Upper** — Removed the 0.8 mm locating rib. The beam face is flat and the original M3 hole positions are unchanged.
- **Lower** — Shifted the two-hole pattern 12 mm toward the nearest beam end. The original outer hole becomes the inner hole. The old inner hole and its head recess are filled.
- **New outer hole** — The 3.4 mm clearance bore has a 6 mm diameter, 2 mm deep recess for an M3 button head. The seat is 4 mm from the beam face.

## Check the fit before assembly

1. Try one upper and lower pair first. Seat the upper flat on the beam and start both screws by hand. Check that the underside taps sit directly opposite the upper taps. Matching pitch alone is insufficient.
2. Install the lower beam screws before fitting the joint to the Y carriage. The new outer screw is on the carriage side. Its head must sit below the surrounding flat surface. Check thread engagement and clearance to the opposite screws before tightening.
3. Confirm that the joint seats without rocking and the gantry moves freely through its full travel. If a screw binds, recheck the end offsets and the beam orientation before proceeding.

Adapted by [kaibsora](https://github.com/kaibsora) from [Amekyras/Tulip 2.1](https://github.com/Amekyras/tulip/tree/ae015cdbfe1c0d97bb8048491dbaef341831ff53/STLs) under the [repository license](../../../LICENSE).
