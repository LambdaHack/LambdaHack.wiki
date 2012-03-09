## Projectile velocity and distance

Note: for now only throwing weapons considered. TODO: test in the field.

### Sources

Lots of averaging and rounding below. The speeds listed there are initial projectile speeds.

http://en.wikipedia.org/wiki/Range_of_a_projectile

http://en.wikipedia.org/wiki/Projectile#Typical_projectile_speeds

 * thrown club (expert thrower, weight conjectured, range computed) 1 kg 150 km/h 170 m
 * spear-thrower dart --- the same stats conjectured

Sports data, sorted by weight, range or velocity computed, if necessary:

 * sling (tennis or golf ball) 100 g 200 km/h 300 m
 * baseball fastball pitch (range computed) 150 g 150km/h 170 m
 * Olympic javelin (a long run needed) 1 kg 110 km/h 100 m
 * Olympic discus (uses air resistance to fly further) 2 kg 80 km/h 70 m
 * Olympic shot put (velocity computed) 7 kg 50 km/h 20 m
 * Olympic hammer (with a long wire, and multiple spins) 7kg 120 km/h 80 m
 * weight throw (a short handle, velocity computed) 15 kg 60 km/h 25 m

http://w4.ub.uni-konstanz.de/cpa/article/view/181 (fit individuals, but not sportsmen, velocity computed from v = sqrt (g * d), g = 127000 km/h*h):

 * tennis ball 60 g 70 km/h 40 m
 * tennis ball 180 g 80 km/h 48 m
 * tennis ball 360 g 70 km/h 40 m

http://www.jssm.org/vol9/n3/24/v9n3-24text.php (two-handed overhead throw (a major factor!), fit individuals, but not sportsmen, range computed from d = v*v / g):

 * medicine ball 500 g 40 km/h 12 m
 * medicine ball 1 kg 32 km/h 8 m
 * medicine ball 3 kg 25 km/h 5 m
 * medicine ball 5 kg 20 km/h 3 m

assorted from Wikipedia:

 * pilum (possibly requires a short run, e.g., during a charge) 3 kg 60 km/h 30 m 
 * throwing axe 500 g 45 km/h 15 m

For throwing, in general, comparing with baseball and short put, fit individuals seem to reach half the speeds of sportsmen. There's not enough data to say how much better object with wires or spear-throwers are; it may be around 50%. If we disregard object shape, the speed seems to be affected as much by density as by weight. High density causes less air resistance and enables one hand throwing with fully extended swinging arm. A handle can similarly help with throwing, even with low density or very high weight.

### Simplified formulas or tables

We only consider fast methods of launching projectiles, which rules out Olympic hammer and Olympic javelin and renders heavy crossbows one-shot weapons. We disregard rotation and elasticity of the projectile (but not of the launcher). We assume fit individuals with basic training.

We compute range from d = v*v / g, but then clip it due to ceiling height. We assume interiors with a ceiling at a few couple of meters, close to the height of combatants, so we set the elevation angle to 0 and initial height to 2 m. We don't take into account excessive air resistance due to weird object shapes. We conjecture that heavier objects are larger and so have higher air resistance, but instead of reducing range, we reduce velocity to account for that (so the velocity is not the initial velocity, but an average).

We assume thrown objects of up to 500 g do not require an extraordinary strength to throw them at full speed. Objects between 500 g to 3 kg are either dense enough or have a handle good enough for one-handed throw, though their weight restricts throwing effectiveness and air resistance comes into play. Objects up to 7 kg can be thrown two-handed. Above 7 kg, very high density and strength would be required to make throwing manageable, so they always travel only a minimal distance and drop to the ground.

 * thrown object speeds:
   * no handles: 500 g 70km/h, 1 kg 60 km/h, 2 kg 50 km/h, 3 kg 40 km/h, 5 kg 30 km/h, 7 kg 20 km/h
   * with a spear thrower, or a wires (but without multiple spinning) or a sling: 50% better.
