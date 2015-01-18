Adding support for a new planet is easier than adding an experiment in terms of workload.<br />
Still a few steps have to be taken and a few things to be considered.

1: Duplicate (copy and paste) one of the planets folder and rename it to the target planet.<br />
NOTE: When choosing the base planet to copy from consider if the target planet has an atmosphere.<br />
2: Remove all but the default folder.<br />
3: Edit the files in the default folder to be specific to the planet for the description and remove all results contained.<br />
4: Duplicate the default folder and change it's name to one of the biomes.<br />
5: Adapt the files inside to this biome.<br />
6: Duplicate this biome-specific folder until there are as much folders (excluding the default folder) as the planet has biomes.<br />
7: Rename the folders for the biomes.<br />
8: Adapt the files inside to the relative biomes (Search and Replace is helpful here).<br />
9: Note the Planet and the mod it is attached to to the modlist.txt (it helps us track it).<br />
10: Push the changes to your repo on GitHub and then create a Pull Request to the main repo.<br />