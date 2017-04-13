# Spacesettlers Resources

Every ship can collect resources from the environment.  These resources come in several forms:
* Mineable asteroids (composed of fuel, water, and metals)
* Energy beacons
* Flags

Each mineable asteroid has a different mixture of fuel, water, and metals.  The average ratio is specified in the configuration file for the simulator.  Once a ship touches a mineable asteroid, it collects those resources inside the ship.  To be used for purchases, the resources must be brought back to one of the team's bases.  Once they are delivered to the base (by touching the base with the ship), they can be used.

# Power-ups and Purchases

Resources can be used to purchase a variety of power-ups.  These are listed in PurchaseTypes.  The full list is below.

* **BASE**: Additional bases for the team.  Note that extra bases can be killed by enemy teams but your home-base can never be killed.
* **SHIP**: Additional ships for the team.  The maximum number of ships is specified in the configuration file.
* **POWERUP_SHIELD**: These can be used on either ships or bases to temporarily protect from enemy fire.
* **POWERUP_EMP_LAUNCHER**: An EMP can be used to temporarily disable an enemy ship.
* **POWERUP_DOUBLE_BASE_HEALING_SPEED**: This allows you to double the speed with which your base heals itself to provide healing energy to your own ships.
* **POWERUP_DOUBLE_MAX_ENERGY**: Ships have a default maximum energy level and this power-up lets you double that.
* **POWERUP_DOUBLE_WEAPON_CAPACITY**: This power-up lets you double the capacity of weapons that you own.  This includes missiles by default but also includes EMPs if you own those.