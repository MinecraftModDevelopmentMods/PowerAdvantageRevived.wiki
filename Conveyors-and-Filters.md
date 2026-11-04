# Conveyors and filters

The ordinary belt accepts cargo from behind, either side or above and sends it forward. It can pull from an inventory behind it and catch dropped items on top. Empty-hand right-click recovers carried cargo. A normal belt with no receiver stops; it does not spit items into the world. A broken belt drops what it was carrying.

## Sorting

Place a filter with its forward outlet facing the direction you want nonmatching items to go. Matching cargo goes **down**. Put an inventory under the filter for a controlled test; with empty space below, matching items can drop as entities.

| Filter | What goes down |
| --- | --- |
| Inventory | Item types matching any of the nine sample slots. With no samples, nothing matches. |
| Block / Food / Fuel | Block items / items with a food component / items with a furnace burn value. |
| Ore | Items in common ore, ingot, dust and nugget tags. |
| Plant | Recognized plants and crop seeds. |
| Smelt | Items with a smelting recipe. |
| Overflow | Uses the lower inventory when it can accept cargo; otherwise tries the forward outlet. |

Ordinary filters do not send a blocked match forward. If overflow cannot insert in either outlet, it tries the lower route: cargo waits if that route is obstructed, or drops if there is open space. Use one matching and one nonmatching item to prove the routing before filling the input chest.

**Rated belt:** 8 processed server ticks per segment, up to 16 items arriving or departing per segment per tick. Occupancy and server budgets can reduce actual throughput. Do not use the rating as a delivery guarantee.

[Conveyor internals](https://github.com/MinecraftModDevelopmentMods/PowerAdvantageRevived/blob/3.1.2.121012%2BNeo/docs/conveyor-networks.md) | [Filter reference](https://github.com/MinecraftModDevelopmentMods/PowerAdvantageRevived/blob/3.1.2.121012%2BNeo/docs/item-filters.md)
