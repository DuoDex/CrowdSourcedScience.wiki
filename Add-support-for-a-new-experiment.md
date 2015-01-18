Adding support for a new experiment is a bit more difficult and time consuming.<br />
You'll need to know the experiment ID (eID for short) you'd like to add to.<br />

1: Create a new file called "eID".cfg<br />
2: Insert the following block of text into that file and replace the "inserts". Since the wiki does not allow for indents we recomend you copy the template from another file (e.g. how-to-contribute.txt):

@EXPERIMENT_DEFINITION[*]:HAS[#id["eID"]]<br />
{<br />
	%RESULTS<br />
	{<br />
		// Science Data is available in different situations for each<br />
		// planetary body. Please use this framework as a guide to the<br />
		// situational science that is available for this body. You may<br />
		// copy-paste and remove '//' to add your entry. Please add your<br />
		// entry just before '//LAST_ENTRY' or with similar entries.<br />
		// "Insert a list of valid combinations for this specific combination of planet/situation/circumstance/biome here"<br />
		//LAST_ENTRY<br />
	}<br />
}

3: Put a copy of the file into every default and biome folder. If the experiment is insenstitve to a biome in all situations just add it to the default folder.<br />
NOTE: If the experiment is planet specific at most (e.g. SCANSat) it may be interesting to skip step 3.<br />
4: Add a copy to the 000_default folder and replace "%RESULTS" with "!RESULTS {}", a new line and "RESULTS".<br />
5: Note the eID and the mod it is attached to to the modlist.txt (it helps us track it).<br />
6: Push the changes to your repo on GitHub and then create a Pull Request to the main repo.<br />