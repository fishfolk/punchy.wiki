_Implemented in `enemy_ai.rs`._

Boxes represent components on the enemy fighter entity.

```mermaid
graph TB

idle["`Idling` Without `EnemyTarget`"]
targeting[With `EnemyTarget`]
moving[`Moving` Toward Target]
check{Check Proximity}
attack[`Attacking`]

idle -- "set_target_near_player()" --> targeting
targeting --> check
check -- "Far from target" --> moving
moving --> targeting
check -- "Close to target" --> attack
attack -- "Attack finished" --> idle
```