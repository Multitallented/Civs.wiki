List of public functions I promise not to change:

## Town
* Town town = TownManager.getInstance().getTown("TownName");
* town.getName();
* town.getLocation();
* town.getPower();
* town.getMaxPower();
* HashMap<UUID, String> people = town.getPeople(); // map of player UUIDs mapped to their role in the town.

Roles types are as follows: 
* "ally" - Member of an allied town. Not an actual member.
* "member" - Normal member. No management permissions.
* "owner"

## TownType
* TownType townType = (TownType) ItemManager.getInstance().getItemType(town.getType());
* townType.getBuildRadius();
* townType.getBuildRadiusY();

## Region
* Region region = RegionManager.getInstance().getRegionAt(location);
* Set<Region> regions = RegionManager.getInstance().getContainingRegions(location, 50); // get all regions within 100x100x100 square of that location
* region.getLocation(); // location of the center block of the region
* region.getRadiusXP(); // positive X length
* region.getRadiusXN(); // negative X length
* region.getRadiusYP(); // positive Y height
* region.getRadiusYN(); // negative Y height
* region.getRadiusZP(); // positive Z width
* region.getRadiusZN(); // negative Z width
* region.hasUpkeepItems(ignoreReagents); // returns whether the region has at least one upkeep. boolean param to ignore reagents and just look at inputs
