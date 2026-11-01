# Recipes

Every crafting recipe in the mod. Grids read like the crafting table, top row first. A dot means the slot stays empty. Recipes without a grid are shapeless or use a furnace.

If you have JEI installed, it shows all of these in game too.

## Sections

- [Fuel and Materials](#fuel-and-materials)
- [Machines](#machines)
- [Protection](#protection)
- [Weapons](#weapons)
- [Missiles](#missiles)
- [Launch Pads and Control](#launch-pads-and-control)
- [Air Defense](#air-defense)
- [Command and Control](#command-and-control)
- [Communication and Security](#communication-and-security)
- [Reactor](#reactor)
- [Power Plant](#power-plant)
- [Building Blocks](#building-blocks)

## Fuel and Materials

**Graphite Plate (×2)**
```
C C C
C I C
C C C
```
C = Coal or Charcoal · I = Iron Ingot

**Plutonium Core** (from enriched uranium)
```
L E L
E D E
L E L
```
L = Lead Ingot · E = Enriched Uranium · D = Diamond

**Plutonium Core** (from plutonium)
```
L P L
P D P
L P L
```
L = Lead Ingot · P = Plutonium · D = Diamond

**Battery**
```
. N .
C R C
C R C
```
N = Iron Nugget · C = Copper Ingot · R = Redstone Dust

**Guidance Chip**
```
R Q R
G C G
R Q R
```
R = Redstone Dust · Q = Nether Quartz · G = Gold Ingot · C = Comparator

**Rocket Motor**
```
I G I
I B I
F . F
```
I = Iron Ingot · G = Gunpowder · B = Blaze Rod · F = Fire Charge

**Enriched Uranium**
```
U R U
R B R
U R U
```
U = Uranium Ingot · R = Redstone Dust · B = Blaze Powder

**Fuel Pellet (×3)**: shapeless, Enriched Uranium

**Uranium Fuel Rod**
```
N P N
N P N
N P N
```
N = Iron Nugget · P = Fuel Pellet

**MOX Fuel Rod**
```
N P N
N X N
N P N
```
N = Iron Nugget · P = Plutonium · X = Fuel Pellet

**Block of Lead**
```
L L L
L L L
L L L
```
L = Lead Ingot

**Lead Ingot (×9)**: shapeless, Block of Lead

**Uranium Ingot**: Furnace, from Raw Uranium

**Uranium Ingot**: Furnace, from Uranium Ore

**Uranium Ingot**: Blast Furnace, from Raw Uranium

**Uranium Ingot**: Blast Furnace, from Uranium Ore

**Lead Ingot**: Furnace, from Raw Lead

**Lead Ingot**: Furnace, from Lead Ore

**Lead Ingot**: Blast Furnace, from Raw Lead

**Lead Ingot**: Blast Furnace, from Lead Ore

**Black Dye**: shapeless, 2 × Soot

**Charcoal**: Furnace, from Charred Log

## Machines

**Gas Centrifuge**
```
I G I
X P X
I R I
```
I = Iron Ingot · G = Glass · X = Copper Ingot · P = Piston · R = Redstone Dust

**Reprocessing Plant**
```
L G L
L F L
L R L
```
L = Lead Ingot · G = Glass · F = Blast Furnace · R = Redstone Dust

**Nuclear Waste Barrel**
```
L Y L
L . L
L L L
```
L = Lead Ingot · Y = Yellow Dye

**Machine recipes**: the Gas Centrifuge turns 2 Uranium Ingots into 1 Enriched Uranium (10 s, 40 FE/t). The Reprocessing Plant turns 1 Spent Fuel Rod into 1 Plutonium and 2 Nuclear Waste (15 s, 80 FE/t).

## Protection

**Geiger Counter**
```
I G I
C R C
I I I
```
I = Iron Ingot · G = Glass Pane · C = Copper Ingot · R = Redstone Dust

**RadAway (×2)**: shapeless, Glass Bottle + Golden Carrot + Redstone Dust + Sugar

**Hazmat Helmet**
```
Y Y Y
Y G Y
```
Y = Yellow Wool · G = Glass Pane

**Hazmat Suit**
```
Y . Y
Y L Y
Y Y Y
```
Y = Yellow Wool · L = Lead Ingot

**Hazmat Pants**
```
Y Y Y
Y . Y
Y . Y
```
Y = Yellow Wool

**Hazmat Boots**
```
Y . Y
L . L
```
Y = Yellow Wool · L = Lead Ingot

## Weapons

**Little Man**
```
I E I
T C T
I L I
```
I = Block of Iron · E = Enriched Uranium · T = TNT · C = Observer · L = Block of Lead

**Fat Man**
```
O Y O
L N L
O Y O
```
O = Obsidian · Y = Yellow Dye · L = Little Man · N = Nether Star

**Detonator**
```
. . A
I B I
I R I
```
A = Lightning Rod · I = Iron Ingot · B = Stone Button · R = Redstone Dust

**Multi Detonator**
```
D G D
D R D
```
D = Detonator · G = Guidance Chip · R = Block of Redstone

## Missiles

**Tactical Missile**
```
. G .
I T I
I M I
```
I = Iron Ingot · G = Guidance Chip · M = Rocket Motor · T = TNT

**Incendiary Missile**
```
. G .
I L I
I M I
```
I = Iron Ingot · G = Guidance Chip · M = Rocket Motor · L = Lava Bucket

**Cluster Missile**
```
. G .
T T T
I M I
```
I = Iron Ingot · G = Guidance Chip · M = Rocket Motor · T = TNT

**Bunker Buster**
```
. G .
O T O
I M I
```
I = Iron Ingot · G = Guidance Chip · M = Rocket Motor · T = TNT · O = Obsidian

**Thermobaric Missile**
```
. G .
T F T
M M M
```
G = Guidance Chip · M = Rocket Motor · T = TNT · F = Fire Charge

**Nuclear Missile**
```
. G .
L X L
M M M
```
G = Guidance Chip · M = Rocket Motor · L = Lead Ingot · X = Little Man

**MIRV Missile**
```
G G G
X X X
M M M
```
G = Guidance Chip · M = Rocket Motor · X = Little Man

**Mark 6**
```
N G N
L X L
M M M
```
G = Guidance Chip · M = Rocket Motor · N = Nether Star · L = Block of Lead · X = Fat Man

**ICBM**
```
I G I
L X L
M M M
```
G = Guidance Chip · M = Rocket Motor · I = Block of Iron · L = Block of Lead · X = Fat Man

**Interceptor Missile (×4)**
```
I G I
P M P
I M I
```
I = Iron Ingot · G = Guidance Chip · P = Gunpowder · M = Rocket Motor

**Hypersonic Interceptor**
```
I G I
M D M
I M I
```
I = Iron Ingot · G = Guidance Chip · M = Rocket Motor · D = Diamond

**Stealth Coating (×2)**
```
C I C
I P I
C I C
```
C = Coal · I = Black Dye · P = Steel Tread Plate

**Jammer**
```
. A .
W G W
S R S
```
A = Lightning Rod · W = White Wool · G = Guidance Chip · S = Iron Ingot · R = Block of Redstone

**Decoys**
```
I F I
P R P
I F I
```
I = Iron Nugget · F = Firework Rocket · P = Paper · R = Redstone Dust

**Missile modules**: put an attack missile and Stealth Coating, a Jammer or Decoys into the crafting grid together. Each module fits once per missile, and a missile can have all three. Interceptors cannot take modules.

## Launch Pads and Control

**Launch Pad**
```
B . B
L X L
S S S
```
B = Iron Bars · L = Block of Lead · X = Guidance Chip · S = Block of Iron

**Nuclear Launch Pad**
```
L C L
L P L
L L L
```
L = Block of Lead · C = Guidance Chip · P = Launch Pad

**Multi Launch Pad**
```
P C P
P L P
P C P
```
P = Launch Pad · C = Guidance Chip · L = Block of Lead

**Abort Launch Pad**
```
B . B
L X L
S D S
```
B = Iron Bars · L = Block of Lead · X = Guidance Chip · S = Block of Iron · D = Diamond

**Missile Silo**
```
C H C
C X C
C P C
```
C = Reinforced Concrete · H = Iron Trapdoor · X = Guidance Chip · P = Launch Pad

**Target Finder**
```
I C I
P M P
I X I
```
I = Iron Ingot · C = Compass · P = Glass Pane · M = Map · X = Guidance Chip

**Launch Control**
```
G F G
R B R
I I I
```
G = Glass Pane · F = Target Finder · R = Redstone Dust · B = Stone Button · I = Iron Ingot

**Salvo Computer**
```
C R C
G Q G
C R C
```
C = Guidance Chip · R = Redstone Dust · G = Gold Ingot · Q = Comparator

**Remote Terminal**
```
I G I
I X I
I R I
```
I = Iron Ingot · G = Glass Pane · X = Guidance Chip · R = Redstone Dust

## Air Defense

**Missile Defense Battery**
```
I O I
G D G
S S S
```
I = Iron Ingot · O = Observer · G = Guidance Chip · D = Dispenser · S = Block of Iron

**Air Defense Console**
```
G O G
R C R
I I I
```
G = Glass Pane · O = Observer · R = Redstone Dust · C = Guidance Chip · I = Iron Ingot

## Command and Control

**Command Center**
```
G S G
C D C
I R I
```
G = Glass Pane · S = Screen · C = Guidance Chip · D = Block of Redstone · I = Iron Ingot · R = Comparator

**Radar Station**
```
. D .
I C I
I O I
```
D = Iron Trapdoor · I = Iron Ingot · C = Guidance Chip · O = Observer

**Screen (×4)**
```
I G I
G R G
I G I
```
I = Iron Ingot · G = Glass Pane · R = Redstone Dust

**Strategy Table**
```
G M G
W C W
I I I
```
G = Glass Pane · M = Map · W = Dark Oak Planks · C = Guidance Chip · I = Iron Ingot

**Target Archive**
```
P F P
R B R
I I I
```
P = Paper · F = Target Finder · R = Redstone Dust · B = Chest · I = Iron Ingot

## Communication and Security

**Teleprinter**
```
P P P
R B R
I K I
```
P = Paper · R = Redstone Dust · B = Guidance Chip · I = Iron Ingot · K = Stone Button

**Red Telephone**
```
R R R
R C R
I B I
```
R = Red Dye · C = Guidance Chip · I = Iron Ingot · B = Bell

**Linker**
```
. R .
I C I
I E I
```
R = Redstone Torch · I = Iron Ingot · C = Guidance Chip · E = Ender Pearl

**Keycard (×2)**
```
P P P
P G P
```
P = Paper · G = Gold Nugget

**Keycard Reader**
```
I R I
I C I
I G I
```
I = Iron Ingot · R = Redstone Dust · C = Guidance Chip · G = Glowstone Dust

**Air Raid Siren**
```
. N .
I R I
S S S
```
N = Note Block · I = Block of Iron · R = Block of Redstone · S = Iron Ingot

**Alarm Siren**
```
I N I
N R N
I N I
```
I = Iron Ingot · N = Note Block · R = Redstone Dust

**Rotating Warning Light**
```
. G .
R L R
. I .
```
G = Red Stained Glass · L = Redstone Lamp · R = Redstone Dust · I = Iron Ingot

## Reactor

**Reactor Casing (×4)**
```
I L I
L X L
I L I
```
I = Iron Ingot · L = Lead Ingot · X = Gray Concrete

**Reactor Lead Glass (×4)**
```
L G L
G . G
L G L
```
L = Lead Ingot · G = Glass

**Neutron Reflector (×2)**
```
C G C
G . G
C G C
```
C = Reactor Casing · G = Graphite Plate

**Fuel Assembly**
```
L B L
B . B
L B L
```
L = Lead Ingot · B = Iron Bars

**Control Rod Drive**
```
I P I
I G I
I G I
```
I = Iron Ingot · P = Piston · G = Graphite Plate

**Graphite Moderator**
```
G G
G G
```
G = Graphite Plate

**Heavy Water Moderator**
```
I G I
G W G
I G I
```
I = Iron Ingot · G = Glass · W = Water Bucket

**Reactor Controller**
```
C X C
R G R
C X C
```
C = Reactor Casing · X = Comparator · R = Block of Redstone · G = Guidance Chip

**Coolant Port**
```
C B C
. P .
C B C
```
C = Reactor Casing · B = Bucket · P = Fluid Pipe

**Fuel Access Hatch**
```
C H C
C K C
```
C = Reactor Casing · H = Hopper · K = Chest

**Reactor Redstone Port**
```
C R C
R X R
C R C
```
C = Reactor Casing · R = Redstone Dust · X = Comparator

**Emergency Coolant System**
```
C W C
W T W
C W C
```
C = Reactor Casing · W = Water Bucket · T = Coolant Tank

**Control Panel**
```
G X G
R C R
I I I
```
G = Glass Pane · X = Comparator · R = Redstone Dust · C = Guidance Chip · I = Iron Ingot

**Blueprint Projector**
```
I G I
G X G
I R I
```
I = Iron Ingot · G = Glass Pane · X = Guidance Chip · R = Redstone Dust

## Power Plant

**Turbine Casing (×4)**
```
I I I
I X I
I I I
```
I = Iron Ingot · X = Copper Ingot

**Turbine Glass (×4)**
```
I G I
G . G
I G I
```
I = Iron Nugget · G = Glass

**Turbine Controller**
```
T X T
R G R
T X T
```
T = Turbine Casing · X = Comparator · R = Block of Redstone · G = Guidance Chip

**Rotor Shaft (×2)**
```
I
B
I
```
I = Iron Ingot · B = Block of Iron

**Turbine Blade (×2)**
```
. . I
. I .
I . .
```
I = Iron Ingot

**Generator Coil**
```
X R X
R I R
X R X
```
X = Copper Ingot · R = Redstone Dust · I = Iron Ingot

**Turbine Steam Port**
```
T B T
. P .
T B T
```
T = Turbine Casing · B = Bucket · P = Fluid Pipe

**Turbine Power Port**
```
T R T
R X R
T R T
```
T = Turbine Casing · R = Redstone Dust · X = Power Cable

**Cooling Tower**
```
C C C
C . C
C P C
```
C = Gray Concrete · P = Fluid Pipe

**Coolant Pump**
```
I X I
B P B
I R I
```
I = Iron Ingot · X = Fluid Pipe · B = Bucket · P = Piston · R = Redstone Dust

**Fluid Pipe (×6)**
```
I G I
```
I = Iron Ingot · G = Glass

**Coolant Tank**
```
I G I
G B G
I G I
```
I = Iron Ingot · G = Glass · B = Bucket

**Power Cable (×6)**
```
W X W
```
W = Black Wool · X = Copper Ingot

**Energy Storage**
```
I R I
R X R
I R I
```
I = Iron Ingot · R = Block of Redstone · X = Battery

## Building Blocks

**Reinforced Concrete (×8)**
```
C C C
C I C
C C C
```
C = Gray Concrete · I = Iron Ingot

**Reinforced Concrete Stairs (×4)**
```
C . .
C C .
C C C
```
C = Reinforced Concrete

**Reinforced Concrete Slab (×6)**
```
C C C
```
C = Reinforced Concrete

**Reinforced Concrete Wall (×6)**
```
C C C
C C C
```
C = Reinforced Concrete

**Concrete Tiles (×4)**
```
C C
C C
```
C = Reinforced Concrete

**Hazard Stripes (×4)**
```
Y B
B Y
```
Y = Yellow Concrete · B = Black Concrete

**Steel Tread Plate (×4)**
```
I I
I I
```
I = Iron Ingot

**Steel Grate (×4)**
```
B B
B B
```
B = Iron Bars

**Lead Bricks (×4)**
```
L L
L L
```
L = Block of Lead

**Lead Brick Stairs (×4)**
```
L . .
L L .
L L L
```
L = Lead Bricks

**Lead Brick Slab (×6)**
```
L L L
```
L = Lead Bricks

**Lead Brick Wall (×6)**
```
L L L
L L L
```
L = Lead Bricks

**Lead Glass (×2)**
```
. L .
L G L
. L .
```
L = Lead Ingot · G = Glass

**Armored Glass (×4)**
```
G I G
I G I
G I G
```
G = Glass · I = Iron Ingot

**Bunker Door**
```
S S
S S
S S
```
S = Steel Tread Plate

**Bunker Lamp (×2)**
```
. I .
I G I
. I .
```
I = Iron Bars · G = Glowstone
