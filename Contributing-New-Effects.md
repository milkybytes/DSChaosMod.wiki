## Summary

Every new effect should contain implementations of the `onStart` and `onStop` functions, as well as have a field for `name` and `config_alias`. The `config_alias` should match what you decide to name the effect in the corresponding game configuration file.

Calls will be made to the inherited class's `start` method which will make calls to `onStart`. Likewise for `stop`.

## Example (Dark Souls Remastered's Big Head Effect)

```
from ChaosHandler.DarkSoulsRemastered.DSREffect import DSREffect
from ChaosHandler.DarkSoulsRemastered.Memory import BaseAddress, Pointer
from pymem import memory

class BigHead(DSREffect):
    name = "Big Head Mode"
    config_alias = "big_head"

    async def onStart(self, pm, module):
        BaseB = BaseAddress.BaseB(pm, module)
        HeadPointer = Pointer.PlayerHeadSize(pm, BaseB)

        memory.write_float(pm.process_handle, HeadPointer, 20)
        await self.tick(self.seconds, pm, module)

    async def onStop(self, pm, module):
        BaseB = BaseAddress.BaseB(pm, module)
        HeadPointer = Pointer.PlayerHeadSize(pm, BaseB)

        memory.write_float(pm.process_handle, HeadPointer, 0)
```

As you can see here, the big head effect relies on the base address `BaseB` as well as a pointer to the player's head size. This information has been grabbed from using cheat engine to discover these pointers as well as base addresses.

If we look at the Pointer class...

```
class Pointer:
    @classmethod
    def get(cls, pm, base, offsets=False):
        addr = pm.read_ulonglong(base)

        if not offsets:  # No offsets, return address
            return addr

        for i in offsets[:-1]:  # Loop over all but the last
            addr = pm.read_ulonglong(addr + i)
        return addr + offsets[-1]

    ...

    @classmethod
    def PlayerHeadSize(cls, pm, BaseB):
        return cls.get(pm, BaseB, PointerOffsets.PlayerHeadSize)
   ...
```

You can see that the PlayerHeadSize pointer is obtained by using the BaseB parameter as well as using offsets provided from PointerOffsets. The corresponding pointer offsets are `[0x10, 0x388]`.

Using this information, we can see that this corresponds pretty closely to how the attribute is access in a fairly popular cheat engine table for Dark Souls Remastered, with a base address labelled `BaseB` and offsets `[0x10, 0x388]`. 

![001141](https://user-images.githubusercontent.com/69075941/221429648-aa5b2a72-dd56-4fca-9482-4c1c02bb2690.png)

All of the effects for the chaos mod have been obtained using cheat engine to find the necessary values to make the changes we want. Therefore, a firm understanding of how to edit values using cheat engine as well as find them is greatly recommended.

It's worth noting that at the time of this writing, integrity checks haven't been handled properly with the current implementation of this mod. This means certain effects such as mob vacuum, noclip, etc. likely will not work if you try to implement them. 