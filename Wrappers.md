nes-py includes a full collection of OpenAI Gym wrappers for standard functionality. These functions are located in the `nes_py.wrappers` module.

-   easily converting the 256 action binary space to a smaller space
-   clipping rewards in {-1, 0, 1}
-   downsampling frames to B&W with a smaller size via linear interpolation
-   stacking the previous k frames into a frame tensor
-   normalizing rewards in [-1, 1] using the L-infinity norm
-   penalizing deaths using the done flag
-   caching unmodified rewards for analysis

# BinarySpaceToDiscreteSpaceEnv

```python
from nes_py.wrappers import BinarySpaceToDiscreteSpaceEnv
```

# ClipRewardEnv

```python
from nes_py.wrappers import ClipRewardEnv
```

# DownsampleEnv

```python
from nes_py.wrappers import DownsampleEnv
```

# FrameStackEnv

```python
from nes_py.wrappers import FrameStackEnv
```

# NormalizeRewardEnv

```python
from nes_py.wrappers import NormalizeRewardEnv
```

# PenalizeDeathEnv

```python
from nes_py.wrappers import PenalizeDeathEnv
```

# RewardCacheEnv

```python
from nes_py.wrappers import RewardCacheEnv
```

# wrap

```python
from nes_py.wrappers import wrap
```
