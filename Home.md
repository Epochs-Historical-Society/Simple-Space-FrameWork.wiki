# "Simple" Space FrameWork

## Overall design intention:

SSFW will NOT include any player facing mechanics. (IE rocket thrusters, physics contraptions etc)
SSFW is designed to be a back end mod, providing complex functionality for mod developers to build on top of, allowing for many permutations of vessel type, propulsion systems and interstellar travel implementations.

SSFW will include a square orbital physics simulation for all celestial objects (moon, planets, stars and belts), alongside a data driven system for the creation of star systems and their celestial objects, (powered by JSON).

All aspects of a planet is theoretically changeable at run time, further documentation will detail the intended json formatting for the creation of all celestial objects.

Rendering of celestial objects is intended to utilize [Veil](https://github.com/FoundryMC/Veil)
