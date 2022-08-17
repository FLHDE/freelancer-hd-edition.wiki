If you find that there's a slight input latency when playing Freelancer: HD Edition, there are a few things you can do to lower that.

## Use a different Graphics API
![image](https://user-images.githubusercontent.com/45081813/185232029-1533f227-abc7-4ed5-b9da-bd29a8a2a1cf.png)

dgVoodoo, the default selected Graphics API, always adds a bit of input latency because it's a legacy DirectX wrapper. Try experimenting with the other options to see if that makes a difference.

## Disable ReShade
![image](https://user-images.githubusercontent.com/45081813/185232606-3b42c659-694b-49e1-bb57-572b20d23464.png)

We can't confirm this as of now, but we've heard from some players that ReShade adds input latency too. Therefore, disabling it may have a positive effect on that. Please note that the Vanilla Freelancer and Lighting Bug Fix graphics APIs don't support ReShade anyway.

## Ensure VSync is not forced by GPU drivers
It's possible that the issue is not caused by the mod, but rather by your GPU drivers (NVIDIA, AMD, or Intel. Please check your GPU drivers to ensure that there isn't any forced VSync or FPS lock, because this can cause input lag.
