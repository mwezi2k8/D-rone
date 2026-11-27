# Electronics and flight setup

This is a proposed build for a four-motor RC quadcopter. The electronics layout adds eight bodies to the original STEP. The Pixhawk, power board and ESCs use manufacturer body dimensions. The GPS and receiver use reserved mounting space. The original battery, motors and propellers remain visible for context. Use the BOM parts and verify their fit on the physical frame.

## Mounting plan

- Pixhawk 6C Mini and PM07 sit above the centre plates. Use a tray that bridges the openings and leaves room for USB, plug insertion and the GPS harness.
- The four ESC bodies are grouped near the centre instead of out by the motors. Check wire and capacitor clearance, give the ESCs airflow and keep the wiring clear of arm joints.
- The M10 sits above the flight controller on a mount. Route its cable away from the ESC power leads. Leave space to reach its safety switch, where fitted.
- The frame export names a 4S 2200 mAh battery and 10×4.5 props. Use the BOM’s 9545B props for the published 4S motor combination. Compare the 16 × 19 mm M2.5 motor pattern with each arm pad before fitting the motors. Check screw penetration, adapter fit, hub orientation and running clearance on all four corners.
- The STEP is a packaging view. The trays, fasteners, mast and cables still need physical fitting. Choose the front of the airframe and mark it before mounting or orienting the flight controller.

## Power and signal connections

| From | To |
| --- | --- |
| 4S battery | PM07 battery input through a correctly rated main connector and loom |
| PM07 power pads | Four ESC battery inputs, in parallel |
| PM07 analog power output | Pixhawk POWER1 using the compatible six-pin lead |
| Pixhawk motor outputs | ESC PWM signal and ground in ArduPilot’s Quad X motor order |
| Pixhawk GPS1 | Holybro M10 using the matching ten-pin harness |
| Pixhawk full-duplex UART | RP3 V2 CRSF, with TX to RX, RX to TX, regulated power and common ground |

Use the port diagrams for the exact connector pinouts. The XRotor ESCs have no BEC. Use the PM07 for regulated flight-controller power and follow the flight controller’s receiver power specification. [Pixhawk 6C Mini ports](https://docs.holybro.com/autopilot/pixhawk-6c-mini/pixhawk-6c-mini-ports) · [PM07 guide](https://docs.holybro.com/power-module-and-pdb/power-module/pm07-quick-start-guide) · [ArduPilot CRSF/ELRS setup](https://ardupilot.org/copter/docs/common-tbs-rc.html)

## Checks before flight

1. Verify the frame and mounts are stiff, free of damage and secure. Weigh the complete aircraft with the battery and confirm the centre of gravity is close to the centre of the four motor axes. Check that each propeller clears the frame, cables and adjacent propellers.
2. Verify the current draw and thrust of the exact motor and prop combination. LIGPOWER reports 10.3 A and 918 g of static thrust per motor at 14.8 V. That’s about 41 A and 3.67 kgf across all four in the manufacturer’s test conditions. A fresh 4S pack reaches 16.8 V. Measure with the actual pack and use the data to check thermal limits and thrust margin. Holybro rates the supplied PM07 XT60 lead for 30 A continuous and 60 A burst under 60 seconds. Use a suitably rated main connector and loom when sustained current can exceed that lead’s rating. [Motor test data](https://www.ligpower.com/product/ligpower-mn2212-v2-motor-navigator-type.html) · [PM07 current ratings](https://holybro.com/collections/power-modules-pdbs/products/pixhawk-4-power-module-pm07)
3. With all props off, check continuity and polarity before power-up. Configure ArduCopter for Quad X, set board orientation and calibrate the accelerometer, compass, radio and battery monitor. Verify the radio and battery failsafes, then verify each motor output and rotation against the Quad X diagram. Resolve any pre-arm errors. [Motor order and test](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) · [Pre-arm checks](https://ardupilot.org/copter/docs/common-prearm-safety-checks.html) · [Radio failsafe](https://ardupilot.org/copter/docs/radio-failsafe.html) · [Battery failsafe](https://ardupilot.org/copter/docs/failsafe-battery.html)
4. Refit matching CW and CCW props only after the bench checks pass. Use ArduPilot’s first-flight procedure for the initial hover. Land if the aircraft oscillates, drifts unexpectedly or reports a battery, sensor or control problem. [Initial tuning flight](https://ardupilot.org/copter/docs/initial-tuning-flight.html)
