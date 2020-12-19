# Prototypes
----------
## Version 1
- 2D map
  - Square/rectangular grid with square tiles.
  - Tiles are present, but topography or aesthetic features not necessary.

- Resources
  - GUI
    - Simple dots/icons on the map
  - Attributes
    - Location
      - Random distribution function depends on resource.
        - Uniform for essential/common resources
        - Clustered for nonessential resources
    - Type

- City
  - GUI:
    - Simple dot/icon on the map with a health bar
  - Attributes:
    - Location
    - Health
    - Attack? (When defending from an army)
  - Actions:
    - Invest buttons
      - Increase production of a resource available at that city

- Army
  - GUI
    - Simple dot/icon on the map
  - Attributes
    - Location
    - Health
    - Attack
    - Types and number of units in army (dict of {type: count}?)
  - Actions
    - Buy Units buttons (or buy upgrades? See open issue regarding unit types)
      - Needs to choose type and number
    - Start "war" once you have enough units (e.g. >10)
    - "war" lasts for 30-60 seconds, winner is who has more units at the end
    - "units" destroyed based on relative army sizes
    - winner may may get cities (nearest the border) from the loser
- Economy
- Payout function
  - depends on:
    - war/peace time
    - production of all other resources
    - market share of players
    - max demand


## Version 2
  - Roads
  - distributed resources
  - City types
