Running on NVidia GTX660

```
Profile: 0.334 s
   11.049 %:initialization
    0.011 %:set leaves
    0.028 %:random leaf sampling
    5.668 %:oriented pair sampling
    8.289 %:generate hypotheses
   53.383 %:accept hypotheses
   16.632 %:convert to shapes
    2.904 %:filter weak
    0.086 %:save shapes
    0.008 %:cleanup
    1.932 %:icp
```

NVidia GTX660 + GTX690

```
Creating thread on CUDA device 0 to process 8423 transforms (37.0778%)
Creating thread on CUDA device 1 to process 8423 transforms (37.0778%)
Creating thread on CUDA device 2 to process 5871 transforms (25.8444%)
Profile: 0.174 s
   22.479 %:initialization
    0.003 %:set leaves
    0.048 %:random leaf sampling
   10.006 %:oriented pair sampling
   15.323 %:generate hypotheses
   29.642 %:accept hypotheses
   16.837 %:convert to shapes
    2.864 %:filter weak
    0.159 %:save shapes
    0.012 %:cleanup
    2.610 %:icp
```

GTX690
```
Creating thread on CUDA device 0 to process 11693 transforms (50%)
Creating thread on CUDA device 1 to process 11693 transforms (50%)
Profile: 0.209 s
   14.823 %:initialization
    0.003 %:set leaves
    0.035 %:random leaf sampling
    8.601 %:oriented pair sampling
   12.967 %:generate hypotheses
   46.226 %:accept hypotheses
   13.073 %:convert to shapes
    2.228 %:filter weak
    0.092 %:save shapes
    0.010 %:cleanup
    1.923 %:icp
```