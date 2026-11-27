# Drone CAD — Build journal

I wanted to see how everything would fit together in Fusion, from the plates in the middle to the props at the ends. Here are the parts of the model I worked through, with a CAD view for each.

## 1. The middle bit

Time spent — ___ h ___ min

The centre is where all four arms meet. The frame is a stack of plates with a gap between them. There’s a big rectangular opening and two smaller cutouts in the outer plate. You can see the yellow battery through the opening, which helps make sense of how the plates stack up.

![Close-up of the centre plates and the battery visible through the opening](images/centre-frame.png)

## 2. Four arms later

Time spent — ___ h ___ min

The arms are probably my favourite part to look at. The triangular cutouts show up clearly on this one, and there’s a small joint about halfway along. From this angle you can follow the arm from the centre frame all the way to the motor mount.

![Detail of an arm showing the triangular cutouts and the joint](images/arm-detail.png)

## 3. On go the props

Time spent — ___ h ___ min

Each arm gets a red motor and a two-blade prop. The mounts sit just behind the motors. Once all four props are in the view, it finally looks like a quadcopter.

The Fusion model shows 10-inch props. For the parts list, I went with the smaller 9545B props because the motor maker tested them with the 780 KV motor on 4S. I still need to check the motor holes and prop adapters against the real parts.

![Close-up of a red motor and its propeller at the end of an arm](images/motor-and-prop.png)

## 4. The whole thing in Fusion

Time spent — ___ h ___ min

Here’s the full assembly with the timeline at the end. This is where I can see how much room is around the centre and how the four props sit relative to the frame.

![Completed drone assembly with the Fusion timeline visible](images/fusion-timeline-final.jpg)

## 5. Making room for the electronics

Time spent — ___ h ___ min

I went back to the centre plate to see where the real parts could sit. The Pixhawk and PM07 sit near the middle, with two ESCs on each side. I left a spot above the controller for the GPS and space near the edge for the receiver. The grey boxes in the CAD view show the space each part needs.

Next I need to fit the mounts and check there’s room to plug everything in and get the wires past the arm joints. I put the parts and the bench checks in the [BOM](BOM.csv) and [flight setup](FLIGHT-SETUP.md) so they’re easy to find when the build gets to that point.

![Rendering of the proposed electronics placement on the centre frame](images/electronics-layout.png)

[Back to the README](README.md)
