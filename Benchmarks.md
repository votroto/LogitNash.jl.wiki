
This implementation tries to improve on the speed and stability of `gambit-logit`. A representative slate of 22 distributions from GAMUT for six-player five-action games is shown below.

<img width="806" height="537" alt="Xeon Gold 6146 Single-thread race-to-lambda" src="https://github.com/user-attachments/assets/c07ed6d5-8798-440a-9537-5c4ed947ef28" />

Note that this is not a direct port of `gambit-logit`. The path following algorithm, as well as the profile encoding is different. Compare the path tracing behavior on the game of Bach or Stravinsky:

<img width="833" height="460" alt="bach_or_stravinsky" src="https://github.com/user-attachments/assets/18c8a5af-2812-4608-9f21-872d91757ceb" />


