# Vanilla Event Overrides (VEO)
Adds some additional behavior for a few vanilla warden events.\
These events previously did not use the `Position` or `Count` fields, but if for some reason you were using them, it might retroactively cause unintended behavior.

### PlaySound
New fields:
* `Position` -- If not default value, play non-global sounds from position.

### SpawnEnemyOnPoint
New fields:
* `Position` -- If not default value, spawn enemies from position. Note: must be on, above, or below valid nav mesh to spawn.
* `Count` -- Spawn X number of enemies, if not 0.