
This implementation tries to improve on the speed and stability of `gambit-logit`. On randomly-generated (normally-distributed) five-player general-sum games with up to seven actions per player, the speedup can be significant:

<img width="480" height="400" alt="speedup" src="https://github.com/user-attachments/assets/ad6761cd-44e4-4fff-8dc0-7cc821a3dda2" />

a representative slate of 22 distributions from GAMUT for six-player five-action games is shown below.

<img width="834" height="519" alt="gamut" src="https://github.com/user-attachments/assets/7839056d-2764-4e07-a0ed-37bbe4900e44" />

Note that this is not a direct port of `gambit-logit`. The path following algorithm, as well as the profile encoding is different. Compare the path tracing behavior on the game of Bach or Stravinsky:

<img width="833" height="460" alt="bach_or_stravinsky" src="https://github.com/user-attachments/assets/18c8a5af-2812-4608-9f21-872d91757ceb" />


