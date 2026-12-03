# Animal-Habitat-explorer
The Animal Habitat Explorer program is an Explainable AI assistant designed to help environmental researchers identify suitable habitats for animals based on their characteristics.
## technologies Used 
* Prolog: Used to build the knowledge base and classification rules.
* SWISH: Used to write and execute the Prolog code.
## Animals and Their Profiles

|Animal    |Climate|Habitat  |Characteristic|
|----------|-------|---------|--------------|
|Fish      |Cool   |Sea      |Gills         |
|Monkey    |Warm   |Forest   |Long tail     |
|Polar Bear|Cold   |Arctic   |Thick fur     |
|Camel     |Hot    |Desert   |Hump          |
|Pigeon    |Warm   |Buildings|Wings         |

## Main Features

The system includes the following predicates:

* animal/1: Defines the animals in the system.
* animal_profile/4: Stores each animal’s climate, habitat and characteristic.
* live_in_habitat/2: Finds the habitat associated with an animal.
* live_in_climate/2: Finds the climate associated with an animal.
* has_characteristic/2: Identifies an animal’s characteristic.
* is_suited_for/3: Checks the climate and habitat associated with an animal.
* recommend_habitat/3: Recommends a habitat based on the animal’s profile and provides an explanation.
* classify_habitat/2: Classifies a habitat based on a given characteristic.
* dfs_classify/2: Searches for a suitable habitat using Depth-First Search (DFS).
## How to Run and Execute the Code

1- Open [https://swish.swi-prolog.org/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fswish.swi-prolog.org%2F).

2- Open and paste the project source code into the editor.

3- Enter a query in the query section.

4- Click the Run button to execute the query.

5- View the results displayed by SWISH.


## Example Queries and Expected Results

Example 1: Find an animal’s habitat

?- live_in_habitat(camel, Habitat).

Expected output:
Habitat = desert

Example 2: Find an animal’s climate

?- live_in_climate(Animal, warm).

Expected output:

Animal = monkey

  Animal = pigeon

Example 3: Find an animal’s characteristic

?- has_characteristic(Animal, thick_fur).

Expected output:
Animal = polar_bear

Example 4: Is animal suited for climate and habitat

?- is_suited_for(fish, hot, desert).

Expected output:
false

Example5: Recommend a habitat for animal

?- recommend _habitat(monkey, Habitat, Explanation).

Expected output:

Explaination = ‘Habitat matches animal profile’,

Habitat = forest


Example 6: Classify a habitat using a characteristic

?- classify_habitat(thick_fur, H).

Expected output:

Habitat = arctic

false

Example 7: Search for a habitat using DFS

?- classify_habitat_stack(thick_fur,Habitat,Path, ExpandedNodes,ExpandedCount).

Expected output:

ExpandedCount = 3,

ExpandedNodes = [fish, monkey, polar_bear],

Habitat = arctic,

Path = [fish, monkey, polar_bear, arctic]
## Project Files

• animal_habitat_explorer.pl: Contains the Prolog source code, animal facts, profiles and classification rules.
## Team Members 
- Lama Asaad Al-Maghamsi
- Lamar ibrahim Al-maghthawi
- Razan Nayaf Alamri
- Hala Naif Al-saedi 

