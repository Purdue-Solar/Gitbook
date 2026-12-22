# Upper Wishbone

### Design Intent

<figure><img src="../../../../../.gitbook/assets/Screenshot 2026-09-12 012111.png" alt="" width="369"><figcaption><p>Upper Wishbone Joint</p></figcaption></figure>

The **upper wishbone joint** has a built in bracket where a carbon rod fits in so that the control arm's angle can be adjusted. It also has a swivel joint (like the ball in socket of a rod end) that is bolted through to the upright, with a specific range of motion that will help determine max bump. It has a built-in cylindrical insert that allows the second carbon rod to be epoxied directly on.

### Manufacturing

<img src="../../../../../.gitbook/assets/Pasted image 2026-12-22 00.47.19.png" alt="" height="408" width="624">

\
**Stock Size: 3’’ x 5’’ x .8”**\
Extra long so that the first setup clamps onto the extra stock, and reducing from 1” to .8” saves a little time facing (part is .628” thick)\
\
**Operations List: VF2, UMC 500, Horizontal Bandsaw**\
Table 1 - **VF2, Part oriented with 1” side as the height and 5” side parallel with the jaws**\
-Probe Z-axis on the back jaw because it never moves\
-CAM gives an error but that’s just from probing the jaws and it’s fine\
-Probe X- and Y-axis of the sides of the stock, all four sides\
-Face the front side (top) of the part down\
-2D adaptive to carve out the area of lower depth near the largest hole\
-Throws a warning, but there’s no geometry selection that works otherwise\
-Scallop to round out the new depth difference\
-Drill hole for fore tube, 7/32” diam\
-Drill hole for bracket and central socket, .3125” diam, and large hole’s drill goes almost all the way through\
-Bore center hole past lip (smaller diameter than .6869 main hole)\
-Bore center socket hole until reaching the lip, which is a majority of the way through\
-20 thou radial stock to leave, meant to result in .5869” diam hole\
-Manual probe using VF2 (ask TA) and inner micrometer to measure hole diameter as many times needed to feel sure about the measurement\
-Initial probe on 1 inch bore centering thing to gauge accuracy of the VF2 probe - account for this -difference when measuring with the manual probe\
-2D contour with 10 thou radial stock to leave and 1 thou axial stock to leave to avoid rubbing the lip floor\
-2D contour finishing pass with calculated stock to leave and still 1 thou axial stock to leave\
-Feed per tooth changed to 0.0005\
-Ideal bore size is .6869 with a tolerance of +- 0.35 thou\
-Bore the retaining ring hole (largest socket hole)\
-Using custom grooving tool, groove (duh), line right above the lip

Table 2 - **VF2, Upside down from previous setup**\
-Probe Z-axis to the back jaw because that doesn’t move\
-Probe X- and Y-axis of the sides of the stock, all four sides\
-Face down to the back side of the part\
-2D adaptive to carve out the area of lower depth near the largest hole\
-Throws a warning, but there’s no geometry selection that works otherwise\
-Scallop to round out the new depth difference

Table 3 - **UMC500**, **Oriented with 5” side as the height and 3” side parallel with the jaws**\
-Probe the z-axis\
-Probe front side jaw so that the op is visible during machining\
-Probe far enough away from the stock that holder and stock won’t collide\
-Probe the x- and y-axis\
-2D adaptive to carve out general shape - done in two depths\
-Moved as far towards end of cam as possible because this is the op that renders the part un-probeable once removed from the machine\
-2D contour to finish general shape - done in two depths\
-.201” drill to drill out axial hole in cylindrical extrusion\
-Bore around cylindrical extrusion to make into cylinder (slower than Cylindrical op but less prone to breaking)\
-2D Contour to clear out space between nubs of aft attaching side\
-Flow to create fillet between nubs of aft attaching side\
-2D Contour on horizontal line where part ends, this is the line that parts the part of about 70% of the way, and then can easily be vertical bandsawed off and filed down\
\
On Bandsaw:\
Cut leftover stock off bottom of part along where 2d contour shows to\
\
Extra CAM Notes:\
-Use Project in Fusion to get the outline of the part as a sketch on the same plane as the front of the stock, in order to contour\
-Part itself is angled with respect to every plane when first imported from NX, so pick carefully the correct faces of the part and the stock to joint\
-Put outlining adaptive as far down the cam as possible because otherwise it pretty much all has to be done in one sitting, the outlined funny shape is what prevents the part from being reprobeable\
-Mirrored CAM is essentially the same, the only asymmetry is the socket holes\
-Mirror refers to left side, non mirrored is right side\
-Use from preceding setup so stock shape carries over every time<br>



<br>
