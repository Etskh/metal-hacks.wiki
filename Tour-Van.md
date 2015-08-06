[Issue #15](/Etskh/metal-hacks/issues/15)

# Summary

The tour-van is a prop that can be activated to portal to a different world.


# Design

It has three stages, after being upgraded in various worlds. It offers better fuel economy at each level. The tour shed cannot move (it must be upgraded to a tour-van).

The type of vehicle also unlocks upgrades for it (additional cargo space, colours, etc.)

## Types
 * Shed: an out-house-esque piece of architecture, dilapidated and run down (no upgrades)
 * Van: a non-descript van in need of repair. Some rust around the edges.
     * Available upgrades: Cargo, Wheels
 * Bus: a larger version of the van and if it were on the cover of a judas priest album.
     * Available upgrades: Cargo, Cargo+, Wheels, Wheels+
 * Longboat: it's a longboat
     * Available upgrades: Cargo, Cargo+, Cargo++, Wheels, Wheels+, Wheels++

## Upgrades

The upgrades are cumulative. The functional upgrades will just keep adding layers under the previous sprites. This can be done technically by addChild() then swapping until it's at the bottom. Each functional upgrade costs a set amount, but is there forever. Cosmetic upgrades can be cumulative, with different levels filling up certain areas. The first cosmetic upgrade will add onto the base-layer. The second cosmetic upgrade will add onto the second layer, and the third onto the final layer.

### Functional
 * Cargo: unlockable inventory area (extra space)
 * More wheels: makes it more gas-efficient (somehow)
 * Angrier: unlocks special thing in area (somehow)

### Cosmetic
 * Red Paint: paint it more red (make it more drippy bloody)
 * Black Paint: paint it more black (make it more dark)
 * Chrome-plate: doesn't matter (make it more shiny)
 * Au-natural: use the default colours (back to normal)

# Technical 

Tour-Van is an entity sub-class that instantiates once per-level. It is placed with the editor as a single flag to where the sprite should start.

