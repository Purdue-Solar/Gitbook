# Rocker

### Design Intent

The **rocker** has specific sidelengths so as to have a desired motion ratio, where moving the pushrod by some amount will move the shock by a proportional amount. The rocker rotates about one of its corners, which is bolted to the chassis sitting atop a frustum. The frustum distributes force from the small area where the rocker makes contact with it to the larger area where it is bolted and epoxied into the chassis.

<figure><img src="../../../../../.gitbook/assets/Screenshot 2026-09-12 100832.png" alt="" width="164"><figcaption><p>rocker</p></figcaption></figure>

### Manufacturing

<img src="../../../../../.gitbook/assets/Pasted image 2026-12-22 00.30.16.png" alt="Rocker Drawing" height="404" width="624">

**Stock Size: 5” x 5” x 1.25**”\
\
**Operations List: VF2**\
Table 1: Orient squared stock with 5’’ in the X, 1’’ in the Y, and 5’’ in the Z\
-Probe XY, Probe Z\
-Face from the positive Y down to size\
-2D adaptive from the Y to create the Rocker Geometry\
-2D contour for finishing pass\
-Drill two top rocker holes, bore to size\
-2D adaptive and contour from positive Y to create Rocker gaps\
-Face from negative Y\
-2D adaptive and contour from negative Y to finish Rocker gaps\
-3D adaptive on the XY plane to create gap for pushrod, flow to finish

\
Table 2: Flip stock counterclockwise about the X axis (upside down essentially)\
-Face large amounts of stock from the X axis\
-2D Adaptive to create Rocker Shape, Contour for finish\
-Face from the positive Y down to size\
-2D adaptive and contour from positive Y to create Rocker gaps\
-Drill top rocker hole, bore to size\
-Face from the negative Y down to size\
-2D adaptive and contour from negative Y to finish Rocker gaps\
-3D adaptive on the XY plane to create gap for foxtrot damper, flow to finish
