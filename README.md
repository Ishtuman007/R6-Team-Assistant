# R6-Team-Assistant
This is a Java terminal application that will help Rainbow Six Siege players build and improve their teams.

The Problem:

Choosing operators in Rainbow Six Siege is a very important part of the game. A good balanced team brings complementary roles and diferent utility based on the bans and available options.

I wanted to build a tool called R6 Team Assistant that makes building a balanced team easier by looking at your teammates selections, potential missing roles, and overlapping utility to find the best operators for you. You can also build a complete random balanced team too.


How It Works: 

R6 Team Assistant loads both the operator and map information from CSV files and gives users a few different options.

Users can build a team manually or generate a random full team. They can select a map, bomb site, attacking or defending side, and operator bans. This is all analyzed to then in manual mode recommend available operators based on what roles and utility are missing. Users can also save complete teams if they wish under a name and view, load, or delete them. 

Here is the System Diagram:

![R6 Team Assistant System Diagram](docs/System-Diagram.png)

All Features:

1. Map and Bomb Site Selection -

Select a map from the available map database.

Choose a bomb site inside the selected map.

2. Operator Bans -

Select up to three operator bans for each side.

Prevents banned operators from being selected or recommended later.

Checks bans without looking at different spelling as separate operators.

3. Manual Team Builder -

Select attacking or defending side.

Add teammates selected operators.

Prevent duplicate operator selections.

Only allow selections from the appropriate side.

4. Team Analysis -

Identify the roles in the cureent selected team.

Mention potentially missing roles.

Identify overlapping operator utility.

5. Operator Recommendation -

Rank available operators using a scoring system.

Prioritize operators that have missing roles.

Also give points (less tham missing role) to operators that have new utility.

Exclude banned operators and operators already selected.

6. Random Team Generator -

Generate a 5 operator team for the selected side.

Try to make teams that have different roles.

Fill in the remaining positions while avoiding duplicate operators.

Operator bans need to be taken into account.

7. (my 1 schedule feature) Save and Load Favorite Teams -

Save completed full teams with custom names.

View previously saved teams.

Load saved teams.

Delete saved teams.

Store saved teams locally in a text file.



Tech Stack: 

Language: Java 

Libraries and packages: Java standard library: 
Scanner - to read terminal input.
ArrayList - to store the collection of operators and team selections that might change.
Random - select the operators randomly for the random balanced team generator.
FileWriter - to write saved teams to a file.
FileReader/BufferReader - to read saved teams information.
File - to check and create the saved team file.
IOException - to handle some errors that deal with inputs and outputs.

Input: Select map, sites, sides, bans, and operators.

Data storage: CSV and txt files which include data/operators.csv (for operators), data/maps.csv (for maps), and data/saved-teams.txt (for saved teams for the save/load/delete feature).
External tools: Git, GitHub, and Visual Studio Code.


Instructions:

Need Java Development Kit and Git installed.
1. Clone the Repository: git clone https://github.com/Ishtuman007/R6-Team-Assistant.git
2. Go into the project, Compile java files, and run: cd R6-Team-Assistant, then javac src/*.java, and then java -cp src Main. (This should display the main menu)

Example Format: 
This is an example of a manual team building run.The exact output will be different based on the selected map, operators, and bans.

Select an option:
1. Manual Team Builder
2. Random Team Generator
3. View Saved Teams
4. Load Saved Team
5. Delete Saved Team
6. Exit

Choice: 1
Select a map: [Map selection]
Select a bomb site: [Site selection]
Select operator bans: [Ban selections]
Select side: Attack
Select teammates' operators: [Operator selections]

Example output could be: 
Team Analysis:
- Displays selected team roles
- Identifies potentially missing roles
- Identifies overlapping utility

Operator Recommendations:
- Displays available operators
- Ranks operators based on missing roles and utility

EXAMPLE: 

Now here is a run in both Manual Team Builder and Random Team Generator: 
==================================
 RAINBOW SIX SIEGE TEAM ASSISTANT
==================================
Build balanced teams and find the
best operator for every situation.

1. Manual Team Builder
2. Random Team Generator
3. View Saved Teams
4. Load Saved Team
5. Delete Saved Team
6. Exit

Select an option: 1

Available Maps and Bomb Sites:
1. Bank - Lockers/CCTV
2. Bank - CEO/Lounge
3. Clubhouse - Church/Arsenal
4. Clubhouse - Cash/CCTV
5. Consulate - Garage/Cafeteria
6. Consulate - Meeting/Office
Choose a map/site number: 
3
Selected map/site: Clubhouse - Church/Arsenal

Select Attack bans:

Available Attack Operators:
- Sledge
- Thermite
- Thatcher
- Ash
- Zofia
- Buck
- Ace
- Hibana
- Montagne
- Lion
- Dokkaebi

Enter the banned operator by name (or type 'done' to finish): Sledge
Sledge has been banned.

Enter the banned operator by name (or type 'done' to finish): done

Select Defense bans:

Available Defend Operators:
- Mute
- Smoke
- Kapkan
- Jager
- Bandit
- Lesion
- Valkyrie
- Mira
- Kaid

Enter the banned operator by name (or type 'done' to finish): done

Choose your side:
1. Attack
2. Defend
1

Available Attack Operators:
Thermite | Role: Hard Breacher | Utility: Hard Breach
Thatcher | Role: Support | Utility: EMP
Ash | Role: Entry | Utility: Explosives
Zofia | Role: Entry | Utility: Explosives
Buck | Role: Breacher | Utility: Soft Breach
Ace | Role: Hard Breacher | Utility: Hard Breach
Hibana | Role: Hard Breacher | Utility: Hard Breach
Montagne | Role: Shield | Utility: Protection
Lion | Role: Intel | Utility: Scan
Dokkaebi | Role: Intel | Utility: Phone Hack

Select an operator by name (or type 'done' to finish): thermite
Thermite added to your team.

Select an operator by name (or type 'done' to finish): ash
Ash added to your team.

Select an operator by name (or type 'done' to finish): done

Your team:
 - Thermite
 - Ash

========== TEAM ANALYSIS ==========
Thermite | Role: Hard Breacher | Utility: Hard Breach
Ash | Role: Entry | Utility: Explosives

Team Size: 2

Roles Covered: 
- Hard Breacher
- Entry

Potentially Missing Roles: 
- Breacher
- Support
- Intel
- Shield

Overlapping Utility: 
No overlapping utility! Your team has a great variety.
==================================

Recommended Operator: Thatcher

1. Manual Team Builder
2. Random Team Generator
3. View Saved Teams
4. Load Saved Team
5. Delete Saved Team
6. Exit

Select an option: 2

Available Maps and Bomb Sites:
1. Bank - Lockers/CCTV
2. Bank - CEO/Lounge
3. Clubhouse - Church/Arsenal
4. Clubhouse - Cash/CCTV
5. Consulate - Garage/Cafeteria
6. Consulate - Meeting/Office
Choose a map/site number: 
2
Selected map/site: Bank - CEO/Lounge

Choose your side:
1. Attack
2. Defend
Selection: 2

Select Attack bans:

Available Attack Operators:
- Sledge
- Thermite
- Thatcher
- Ash
- Zofia
- Buck
- Ace
- Hibana
- Montagne
- Lion
- Dokkaebi

Enter the banned operator by name (or type 'done' to finish): done

Select Defense bans:

Available Defend Operators:
- Mute
- Smoke
- Kapkan
- Jager
- Bandit
- Lesion
- Valkyrie
- Mira
- Kaid

Enter the banned operator by name (or type 'done' to finish): lesion
Lesion has been banned.

Enter the banned operator by name (or type 'done' to finish): kais
Operator not found. Please try again.

Enter the banned operator by name (or type 'done' to finish): kaid
Kaid has been banned.

Enter the banned operator by name (or type 'done' to finish): done

========== RANDOM TEAM ==========
Side: Defend
- Valkyrie | Role: Intel | Utility: Cameras
- Mute | Role: Support | Utility: Jammer
- Bandit | Role: Anti-Breach | Utility: Shock
- Smoke | Role: Area Denial | Utility: Gas
- Kapkan | Role: Trap | Utility: Explosives
=================================

========== TEAM ANALYSIS ==========
Valkyrie | Role: Intel | Utility: Cameras
Mute | Role: Support | Utility: Jammer
Bandit | Role: Anti-Breach | Utility: Shock
Smoke | Role: Area Denial | Utility: Gas
Kapkan | Role: Trap | Utility: Explosives

Team Size: 5

Roles Covered: 
- Intel
- Support
- Anti-Breach
- Area Denial
- Trap

Potentially Missing Roles: 
No missing roles! Your team is already balanced.

Overlapping Utility: 
No overlapping utility! Your team has a great variety.
==================================

Would you like to save this team? (yes/no): yes
Enter a name for this team: save test
Team saved successfully!

1. Manual Team Builder
2. Random Team Generator
3. View Saved Teams
4. Load Saved Team
5. Delete Saved Team
6. Exit

Select an option: 6
Thanks for using the R6 Team Assistant!



Road Map:
- [x] Build map and bomb site selection
- [x] Implement operator bans
- [x] Create the manual team builder
- [x] Implement team roles and utility analyzer.
- [x] Create the operator recommendation system.
- [x] Implement the random 5 man team generator. 
- [x] Add the ability to save, view, and delete favorite teams.
- [x] Make and merge the save/load feature by using a seperate Git branch.
- [ ] Create a graphical user interface (GUI) with the protraits of the operators.
- [ ] Add a interactive map visual
- [ ] Implement more advanced map specifc strategies and site recommendations.
- [ ] Add operator statistics and current game balancing updates.



Demo: 
(I had a 9 minute video to start so sorry if it is choppy and I do not go over everything I have because it is too big for a 4 min video. Thank you for understanding): 

https://youtu.be/OrMm2s7H5dk?is=-2nc2QvUCt6Hlq43