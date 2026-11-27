<h1 align="center">Drone CAD</h1>
<p align="center">A quadcopter model with a stacked frame and space laid out for the flight electronics.</p>

<p align="center"><img src="images/assembly.png" alt="Drone assembly with four arms and propellers" width="600"></p>

I modelled the drone in Fusion around a small stack of plates. Four arms stick out from the centre, with a red motor and a two-blade prop at each tip. My favourite detail is the row of triangular cutouts in the arms. They’re easy to miss until you turn the model a little.

## Electronics layout

The flight controller and power board sit near the centre, with two ESCs on each side. I left room for the receiver near the edge and the GPS above the controller. The grey boxes show where the parts would go and how much space to leave.

![CAD close-up showing the proposed electronics layout above the centre frame](images/electronics-layout.png)

The BOM specifies the Pixhawk 6C Mini, PM07 power board and four XRotor 20A ESCs. It pairs 780 KV motors with 9545B props and a 4S battery. The assembly still shows the original 10-inch props from the Fusion model. The motor mounts, wiring clearance and current draw need to be checked on the physical drone before flight.

## Project files

| File | What’s inside |
| --- | --- |
| [Original Fusion design](cad/drone_CAD.f3d) | The editable model and its timeline |
| [Original STEP assembly](cad/drone_CAD.step) | The original geometry for other CAD apps |
| [Electronics layout STEP](cad/drone_electronics_layout.step) | The same assembly with electronics placement added |
| [BOM](BOM.csv) | The selected parts, quantities, sources and fit checks |
| [Flight setup](FLIGHT-SETUP.md) | The mounting plan, wiring and bench checks |
| [Build journal](JOURNAL.md) | Notes and CAD images for each part of the build |
