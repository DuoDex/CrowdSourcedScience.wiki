Adding support for a new experiment is a bit more difficult and time consuming.  
You'll need to know the experiment ID (eID for short) you'd like to add to.

1: Create a new file called "eID".cfg  
2: Insert the following block of text into that file and replace the "inserts".  

```
@EXPERIMENT_DEFINITION[*]:HAS[#id["eID"]]
{
    %RESULTS
    {
        // Science Data is available in different situations for each
        // planetary body. Please use this framework as a guide to the
        // situational science that is available for this body. You may
        // copy-paste and remove '//' to add your entry. Please add your
        // entry just before '//LAST_ENTRY' or with similar entries.
        // "Insert a list of valid combinations for this specific combination of planet/situation/circumstance/biome here"
        //LAST_ENTRY
    }
}
```

3: Put a copy of the file into every default and biome folder. If the experiment is insensitive to a biome in all situations just add it to the default folder.  
**NOTE:** If the experiment is planet specific at most (e.g. SCANSat) it may be interesting to skip step 3.  
4: Add a copy to the 000_default folder and replace "%RESULTS" with "!RESULTS {}", a new line and "RESULTS".  
5: Note the eID and the mod it is attached to to the modlist.txt (it helps us track it).  
6: Push the changes to your repo on GitHub and then create a Pull Request to the main repo.