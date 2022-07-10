Welcome to the PlayerStatueBuilder wiki!

The provided API can be accessed from the package `com.skytechbytes.api` under the class `PlayerStatueBuilderAPI`.
Examples can be found in `PlayerStatueBuilderAPIExamples` in that same package.

For convenience, here is an example call:
<br>
`PlayerStatueBuilderAPI.createStatue("SkyTechBytes", new Location(w, 0, 80, 0), "South", "default", "glass", "concrete", "head", "diamond_helmet");`

* `SkyTechBytes` the statue is created based on the username "SkyTechBytes"
* `new Location(w, 0, 80, 0)` the statue origin/base is at x=0, y=80, z=0 in world "w", which is a world object you must provide
* `South` the statue will face south
* `default` the statue model (slim/legacy/default) will automatically be determined
* `glass` the statue will use glass blocks
* `concrete` the statue will also use concrete blocks
* `head` only the statue's head will be constructed
* `diamond_helmet` the statue will wear a diamond helmet

Note that parameters after the word `default` can be in any order. See the javadoc comment for all possible options.

Below is the result of executing the examples:


![The bottom red wool block is at 0, 80, 0; the head is about 24 blocks above it.](https://i.imgur.com/nH1PPOH.png)

The bottom red wool block is at 0, 80, 0; the head is about 24 blocks above it.