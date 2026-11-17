# Automatic Onboarding

`silnlp.common.auto_onboarding` automates many of the decisions that need to be made when creating onboarding experiments. It will create a maximum of four experiments, from two different sources, with and without a back translation in the same language. If there is no back translation it will create a maximum of two experiments. 

It takes as an argument the folder created by Scripture Forge where the onboarding proceed saved files. The script reads the information from the form that is saved there in onboarding_config.yml

From the iso code the country and language are found, these are modified to create folder names for the experiments.

If experiments are created the script offers to run them. 

## Folder naming:

Folder names for countries and languages come from the Ethnologue data stored in assets/languageFamilies.json.
These rules are applied:

1. If the Ethnologue name has an entry in `nameOverrides.json` replace hyphens and spaces with underscores (rule 5). If the override is empty, ignore it.
2. Remove text within brackets.
3. Remove the words "Spoken" and "Standard".
4. For language names with a qualifier after a comma, "Name, Qualifier" becomes "Qualifier Name". For example, "Mixtec, Southern Pueblo" becomes "Southern Pueblo Mixtec".
5. Join the words. Spaces and hyphens become underscores, and runs of underscores collapse to one.
6. Keep everything else. The Ethnologue capitalisation, accents, apostrophes and modifier letters are left as they are. This keeps the second-letter capitals in names that begin with a click: !Xóõ, ǀGwi, ǀXam, ǁAni, ǁGana, ǁXegwi and ǂ’Amkhoe. The first letter of each word is not capitalised.

