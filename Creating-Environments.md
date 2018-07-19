nes-py provides an interface to building custom OpenAI Gym environments for individual NES games 
in pure Python. This page provides a reference for this interface with some examples based on 
**Super Mario Bros.**

# Boilerplate

Use this stub code when defining your own interfaces. It utilizes designs that are backward 
compatible with python 2, which is highly recommended as nes-py is python 2 compatible.

```python
"""An OpenAI Gym interface to the NES game <TODO: Game Name>"""
from nes_py import NESEnv


class FooGame(NESEnv):
    """An OpenAI Gym interface to the NES game <TODO: Game Name>"""

    def __init__(self):
        """Initialize a new <TODO: Game Name> environment."""
        super(FooGame, self).__init__('TODO: path to ROM for the game')
        # setup any variables to use in the below callbacks here

    def _will_reset(self):
        """Handle any RAM hacking after a reset occurs."""
        # use this method to perform setup before and episode resets.
        # the method returns None
        pass

    def _did_reset(self):
        """Handle any RAM hacking after a reset occurs."""
        # use this method to access the RAM of the emulator 
        # and perform setup for each episode. 
        # the method returns None
        pass

    def _will_step(self):
        """Handle any RAM hacking before a step occurs."""
        # use this method to access the RAM of the emulator 
        # and perform any necessary modification before a step.
        # the method returns None
        pass

    def _did_step(self):
        """Handle any RAM hacking before a step occurs."""
        # use this method to access the RAM of the emulator 
        # and perform any necessary modification after a step.
        # the method returns None
        pass

    def _did_request_reward(self):
        """Calculate and return the reward from a step."""
        # this method occurs after a step runs on the emulator.
        # use it to calculate and return the reward.
        return 0

    def _did_request_done(self):
        """Calculate and return the done flag."""
        # this method occurs after a step runs on the emulator.
        # use it to calculate and return the done flag.
        return False

    def _did_request_info(self):
        """Calculate and return the info dictionary."""
        # this method occurs after a step runs on the emulator.
        # use it to calculate and return the info dictionary.
        return {}


# explicitly define the outward facing API for the module
__all__ = [FooGame.__name__]
```

## Life Cycle

### Reset

The reset lifecycle executes in order like this pseudocode:

```python
_will_reset()
obs = reset()
_did_reset()
return obs
```

### Step

The step lifecycle executes in order like this pseudocode:

```python
_will_step()
obs = step()
_did_step()
reward = _did_request_reward()
done = _did_request_done()
info = _did_request_info()
return obs, reward, done, info
```


# Reference

NESEnv features methods to directly interact with the underlying NES emulator.

## Read Byte

`self._read_byte(address)`

This method takes an 8-bit memory address and returns the value of the NES memory
at this address. It returns the value as an unsigned `int`.

## Write Byte

`self._write_byte(address, value)`

This method takes an 8-bit memory address and an unsigned 8-bit value and writes 
the value to the given address in the NES memory.

# Super Mario Bros Example

See [gym-super-mario-bros](https://github.com/Kautenja/gym-super-mario-bros) for an 
example project for Super Mario Bros.