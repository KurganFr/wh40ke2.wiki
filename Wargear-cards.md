# How to add a Wargear card
To add a Wargear card, entries must be created in the following sections of the data file:
1. Add an entry in Shared Rules

    a. Name: name of the Wargear card
    
    b. Description: text of the Wargear card
2. Add an entry in Shared Profiles (weapons and armour only)

    a. Name: name of the Wargear card

    b. Characteristics: select appropriate Profile Type and add appropriate information from Wargear card
3. Add an entry in Shared Selection Entries

    a. Name: name of the Wargear card

    b. Points: as per Wargear card

    c. Add Info Link (type: Rule) to the entry in Shared Rules

    d. Add Info Link (type: Profile) to the entry in Shared Profiles (if applicable)

    e. Add Constraints if applicable (e.g. "max 1 Selections in Roster")
4. Add an entry in Shared Selection Entry Groups (if one does not already exist)

    a. Name: name of the type of Wargear card (e.g. "Wargear cards (all races)", "Vehicle Wargear cards (all races)")

5. Add Entry Link in Shared Selection Entry Groups entry, setting the Target as the Shared Selection Entries entry

Universal Wargear cards (those used by any faction) need to be entered into the main .gst file.

Faction-specific Wargear cards (those used by a specific faction) need to be entered into the .cat file for the corresponding faction.