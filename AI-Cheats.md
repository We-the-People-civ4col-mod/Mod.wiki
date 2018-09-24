## About this page
This page collects knowledge about the ways the AI "cheats" to pose a challenge to human players and where the associated code and values can be found.

If you contribute to this page, please also leave your nickname at the end of the addition, so developers know who to talk to about a topic.

## How the AI cheats

* The AI players never incur boycotts by their kings in europe. ([devolution](https://github.com/orgs/We-the-People-civ4col-mod/people/ErikSandbraaten))
* If an AI player would incure a boycott, its cities would still be able to ignore the boycott. Currently hardcoded. Lookup CvCity::m_bIgnoresEuropeanBoycott . ([Shades](https://github.com/orgs/We-the-People-civ4col-mod/people/ShadesOT))
* The percentage of what is sold to europe from the warehouse overflow, has for the AI a minimum value, that depends on the players handicap level (explorer, pioneer, conquistador, ...) and not on the buildings in the AI cities. Code references to be added. ([Shades](https://github.com/orgs/We-the-People-civ4col-mod/people/ShadesOT))