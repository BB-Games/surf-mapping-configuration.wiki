# surf_configuration

surf_configuration is a point entity of which its' existence within a map tells the gamemode to not process the usual configuration (e.g. reading from a file to set up a map zones) and to instead rely on what the map provides instead.

## Key / Value pairs
This entity has no required key / value pairs although it is recommended to set an `author` key / value pair and a `steamid64` key / value pair to appropriately attribute credit to whoever the final publisher is. 

Any other miscellaneous information specific to the map and / or configuration should be placed here as it allows for a de facto single source of truth. 

## Best Practises
- Only one should appear in any map. While it's down to a developer to choose if they want to handle multiple, there's no  need for more. 