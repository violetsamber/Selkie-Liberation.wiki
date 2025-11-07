# What are spawn and execVM scripts

Scripts that use `spawn` or `execVM` have issues. The biggest thing for this project is that Arma Script Profiler cannot see them. So its very hard to get an understanding of a scripts performance impact.

All scripts should use `call`.

Ace goes into detail more on why its bad to use them.
https://ace3.acemod.org/wiki/development/arma-3-scheduler-and-our-practices

# Converting a script

Use CBA per frame handlers if you need code in a loop.

## CBA PFHS

This one creates a space to store varibles between executions which is really useful for stuff like giving a function a list of units to spawn and then using the pfh to spawn one every 0.1 seconds.

https://cbateam.github.io/CBA_A3/docs/files/common/fnc_createPerFrameHandlerObject-sqf.html

https://cbateam.github.io/CBA_A3/docs/files/common/fnc_addPerFrameHandler-sqf.html






