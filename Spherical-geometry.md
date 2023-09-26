**IMPORTANT:** The approach outlined below was abandoned. The current PoC is available on [spherical-space-2](https://github.com/Non-Euclidean-World/Hyper/tree/spherical-space-2) branch. This page will be updated soon.
## Rendering
Rendering spherical geometry using the exponential map (as proposed [in this paper](https://link.springer.com/article/10.1007/s00371-021-02303-2)) is only feasible close to the origin. Even though the approach applies to 3D balls of radius up to $\pi$, the distortions become unacceptable when rendering objects at distances $> \pi/2$ from the origin; see below.
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/a8729704-e1c6-49ac-920c-0484c19edbdc" width="500" />
</p>
Moreover, there are problems when applying the standard way of specifying camera position (relative to the player, constant offset) -- when moving away from the origin the camera tends to "stay behind" the character.

To solve this problem, a modification of this approach is used. We define two balls of radius $\pi/2$, and map each of them onto a different hyper-hemisphere. One of them is mapped using the standard exponential map, i.e. $P_1(p) = (p / d \sin(d), \cos(d))$, and the second one is mapped onto the "lower hyper-hemisphere" using the mapping given by $P_2(p) = (p / d \sin(d), -\cos(d))$, where $d = \lVert p \rVert$. In both cases $p$ is given relative to the ball's center. The decision about what mapping should be used for a ball depends on the player's position: if the player is in ball A, then ball A uses $P_1$ and B uses $P_2$, and  *vice versa* for player currently being in ball B.

When a game object moves out of one of the balls, it is "teleported" into the second one.

Using the described approach we can render objects at the opposite pole of the hypersphere without any noticeable distortions; see below (camera pointing upward, showing objects in the opposite hyper-hemisphere).
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/b3d4ad4d-1f40-45d7-b8b1-daffe8a3b30c" width="500" />
</p>

## Teleportation considerations 
When crossing the boundary of one sphere, the player is teleported into the second one. This causes unwanted effect of "mirror imaging" caused by the fact that the players velocity has to be negated upon teleportation. This can be seen here: on the left - just before teleportation / on the right - just after it
<p float="left" align="center">
  <img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/4bdcd5cc-0874-41d7-8508-d9dba5abd086" width="400" />
  <img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/07bd6a7a-de9e-4159-94c6-77b197535033" width="400" /> 
</p>

To better see what's happening, consider the orange crossmark representing some object in the game. At first it appears to be on the player's left hand side, but after the teleportation it's on the right hand side.
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/4c905556-ea69-495e-86d4-0282a17bed14" width="500" />
</p>

To solve this problem, we apply a reflection transformation when the player is in the sphere B.
The reflection transform is given by $R(v) = v - 2 (v \cdot n)n$
where $n$ is the normal of the surface, so in this case it is simply $n = (\mathrm{player\ pos}) \times \hat{y}$.
Another problem that has to be taken into account is that the terrain change between spheres should be seamless. In order to achieve that, the terrain is flat towards the edges. The flattening is performed using by "merging" the values of scalar field for a given portion of the terrain generated using the standard Perlin noise with "boundary noise" $b$ which is just a linear function of $y$ with zero at the average elevation of the terrain. To be precise, the scalar field after merging looks like that (in point $p$, if the sphere this point belongs to is centered at $c$)

$$ F_1(\lVert p-c \rVert) b(y_p) + F_2(\lVert p-c \rVert) \mathrm{Perlin}(p).$$

$F_1$ and $F_2$ were defined as $F_1(x) = 0.5 (\tanh(a(x - k R)) + 1)$ and $F_2(x) = 0.5 (-\tanh(a(x - k R)) + 1)$. This ensures smooth transition and $F_1 + F_2 = 1$ for all $x$. The parameter $a$ determines how aggressive the change from "boundary" to Perlin noise is, and $k R$ is the mid point of where the transition happens.
## Reverse perspective
Notice that far-away objects appear unproportionally huge. This is due to "reverse perspective" which characterizes spherical geometry. Similar effects can be seen in *Hyperbolica*, cf. [here](https://youtu.be/yY9GAyJtuJ0?t=108&si=8HgQeaN4afEDZ9zr).
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/f4ee9b63-64c4-483b-900a-ec4c8cf1d8f4" width="600" />
</p>