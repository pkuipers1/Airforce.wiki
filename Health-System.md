## Health System
Efficient Health System that does and has everything you'd expect from a health system.

The Health System allows entities to have HealthData. Which does a number of things, including but not limited to:
* Track the current amount of Health.
* Create "HealthEvents" that can parse data when called.
* Contains HealthExtensions, allowing the methods used in this system to be called on any gameObject.
* And more.

Methods | Explanation
:-----------|:------------
AddHealth(float)    | Adds Health to current amount.
TakeDamage(float)   | Remove Health to current amount.
Resurrect(float)    | Allows entities to be resurrected.
Kill()              | Kills entities by calling the Die() method.