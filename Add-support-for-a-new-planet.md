Adding support for a new planet is easier than adding an experiment in terms of workload.  
Still a few steps have to be taken and a few things to be considered.

1. Duplicate (copy and paste) one of the planet folders and rename it to the target planet.  
**NOTE:** When choosing a planet to copy from, consider if the target planet has an atmosphere.
2. Remove all folders, except for the default folder.
3. Edit the files in the default folder to be specific to the planet for the description and remove all results contained.
4. Duplicate the default folder and change its name to one of the biomes.
5. Adapt the files inside to this biome.
6. Duplicate this biome-specific folder until there are as much folders (excluding the default folder) as the planet has biomes.
7. Rename the folders for the biomes.
8. Adapt the files inside to the relative biomes (Search and Replace is helpful here).
9. Add the planet and the mod it is attached to, to the modlist.txt (it helps us track it).
10. Push the changes to your repo on GitHub and then create a Pull Request to the main repo.