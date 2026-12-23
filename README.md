# Julius Pfaff

I build tools that let people and software interact with a desktop. My current work spans wearable input, gesture recognition and computer-use agents.

## [NellozAir](https://github.com/juliuspfaff/NellozAir)

I use a Meta Neural Band to move the Windows pointer with my wrist and copy and paste text by closing and opening my hand. NellozAir processes eight channels of muscle activity locally and checks the desktop context before it sends a command.

The question I keep coming back to is **how often will it fire when I’m doing something else?** I record everyday motion alongside deliberate gestures and report accidental commands separately.

[See the gestures](https://github.com/juliuspfaff/NellozAir/blob/main/docs/GESTURES.md) · [Read the measurements](https://github.com/juliuspfaff/NellozAir/blob/main/docs/BENCHMARKS.md) · [Run the tests without a band](https://github.com/juliuspfaff/NellozAir#try-it-without-a-band)

## Agent experiments

| Project | What I’m testing |
| --- | --- |
| [JxAgent](https://github.com/juliuspfaff/JxAgent) | Can post-training improve recovery from desktop mistakes while preserving general model capabilities? |
| [JxMinecraftAgent](https://github.com/juliuspfaff/JxMinecraftAgent) | How far can a local planner get in Minecraft survival with action checks and replay? |
| [JxA1](https://github.com/juliuspfaff/JxA1) | Can a small controller decide when to retrieve context, call a tool or verify an answer? |

I work mainly in **Python** and **TypeScript**.
