# Overview over the included example plugins

## Galactic

- production-listener: A plugin that refunds the cost of a unit upon construction. Demonstrates how to use the events of the `GalacticConquest` class.
- weekly-game-message-service: A plugin that shows a pop up message depending on the amount of produced objects. Demonstrates how to use plugin dependencies.
- weekly-kuat-flip: Flips the affiliation of Kuat between the Empire and the Rebels every week. 
- ui-listener: Shows a pop up message when the player clicks the credit filter on the commandbar in galactic mode. Demonstrates the `story_flag` plugin target.
- statemachine-main: A plugin theat demonstrates how to use the DeepCore state machine. The `DEFAULT.lua` file contains a sample for the domain specific language of the state machine.

## Tactical 

### Space

- microjump: An ability that teleports a unit to a given position using the weaken enemy ability. It is attached to the Tartan Cruiser. Unlike the other included plugins this is not just an example, but a fully usable ability and is also used in Empire at War Expanded: Thrawns Revenge.