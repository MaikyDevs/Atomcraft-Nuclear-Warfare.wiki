# Turbine and Power Grid

A full power plant looks like this:

**Pump** → water → **Reactor** → steam → **Turbine** → power → **Energy Storage**
and **Turbine** → exhaust steam → **Cooling Tower** → water → back to the **Reactor**

`/atomcraft build kraftwerk` places a complete working one in front of you if you want to see how it fits together.

Power is Forge Energy (FE), so it works with cables and machines from other mods.

## Turbine

The turbine is a multiblock box from 5 × 5 × 5 up to 15 × 15 × 15.

**Edges and corners**: Turbine Casing only.

**Walls**: Turbine Casing, Turbine Glass, and:

| Part | How many |
|---|---|
| Turbine Controller | Exactly one |
| Turbine Steam Port | At least two: one for steam in, one for exhaust out |
| Turbine Power Port | At least one |

**Inside**:

- **Rotor Shaft**: one single vertical column from the floor up to just below the roof
- **Turbine Blades**: in straight lines out from the shaft
- **Generator Coils**: each one has to touch the shaft or another coil

Right-click a steam port to switch it between steam input and exhaust output.

### How it works

Steam drives the rotor. Engaged coils brake the rotor and turn that into power. With the coils off, the rotor spins up freely.

| Value | |
|---|---|
| Best speed | 1800 RPM |
| Max speed | 3000 RPM |
| Steam per blade | up to 25 mB per tick |
| Power at best efficiency | 20 FE per mB of steam |
| Steam and exhaust tanks | 8 B each |

Efficiency drops off the further you are from 1800 RPM. At 600 or 3000 RPM you get nothing. Tune it with the steam flow slider and by switching coils on and off.

One fuel assembly makes about 10 mB of steam per tick at full power. So as a rough rule: one blade for every 2 to 3 fuel assemblies, and you get around 200 FE per tick per assembly.

The rotor actually spins in the world while it runs.

## Cooling Tower

5 × 5 base, the tower itself is about 18 blocks high. Place it like a single block.

Feed exhaust steam into any part of the basin edge. The tower condenses it back into water (95 %, the rest goes up as a steam plume) and puts the water out on the outlet side, which is the side that faced you when you placed it. It handles up to 4000 mB per tick and holds 32 B of exhaust and 32 B of water.

## Coolant Pump

Place it on a water source block. It pumps water into every pipe and machine next to it, except downward. The source block stays.

| | Rate |
|---|---|
| Without power | 200 mB per tick |
| With 20 FE per tick | 1000 mB per tick |

## Fluid Pipe

Carries water, steam and exhaust steam. Holds 4 B, moves up to 2000 mB per tick. Right-click to see what's inside.

## Coolant Tank

Buffer for water or steam, 64 B. Fills from every side, empties downward (2000 mB per tick).

## Power Cable

Carries FE with a 50,000 FE buffer and up to 50,000 FE per tick. Power cables are also the data line for launch pads, air defense and the command center, so one cable can do both.

## Energy Storage

Stores 10,000,000 FE. Charges from every side except the front, and gives power out through the front at up to 100,000 FE per tick. The front shows how full it is.

## Recipes

See [Recipes](Recipes#power-plant).
