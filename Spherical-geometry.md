Rendering spherical geometry using the exponential map (as proposed [in this paper](https://link.springer.com/article/10.1007/s00371-021-02303-2)) is only feasible close to the origin. Even though the approach applies to 3D balls of radius up to $\pi$, the distortions become unacceptable when rendering objects at distances $> \pi/2$ from the origin; see below.
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/a8729704-e1c6-49ac-920c-0484c19edbdc" width="500" />
</p>
Moreover, there are problems when applying the standard way of specifying camera position (relative to the player, constant offset) -- when moving away from the origin the camera tends to "stay behind" the character.

To solve this problem, a modification of this approach is used. We define two balls of radius $\pi/2$, and map each of them onto a different hyper-hemisphere. One of them is mapped using the standard exponential map, i.e. $P_1(p) = (p / d \sin(d), \cos(d))$, and the second one is mapped onto the "lower hyper-hemisphere" using the mapping given by $P_2(p) = (p / d \sin(d), -\cos(d))$, where $d = \lVert p \rVert$. In both cases $p$ is given relative to the ball's center. The decision about what mapping should be used for a ball depends on the player's position: if the player is in ball A, then ball A uses $P_1$ and B uses $P_2$, and  *vice versa* for player currently being in ball B.

When a game object moves out of one of the balls, it is "teleported" into the second one.

Using the described approach we can render objects at the opposite pole of the hypersphere without any noticeable distortions; see below (camera pointing upward, showing objects in the opposite hyper-hemisphere).
<p align="center">
<img src="https://github.com/Non-Euclidean-World/Hyper/assets/54417806/8008a137-aba5-4678-bcef-41a0e474eb6e" width="500" />
</p>

The current PoC is available on [this branch](https://github.com/Non-Euclidean-World/Hyper/tree/elliptic-space).
