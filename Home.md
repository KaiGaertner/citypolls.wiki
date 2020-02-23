Welcome to the **Help yourself city** wiki!

Here you can find detailed information about the different parts of the project.

# Concept & Usecase

# Casing
The casing for the UrbanAnt was created by using a laser cutter and a 3D printer. It is about 22cm x 10.5cm x 11cm in size and could be mounted easily on a wide range of places.
On front of the case are two buttons to vote about a given issue, which is briefly described above them. The proposal description could easily be changed by printing and replacing it in the cover of the UrbanAnt.
A bright LED inside ensures the readability to all given times and light conditions. Two smaller LEDs are use to provide a visual feedback when voting.
The case is big enough to provide enough space for the battery pack, the Raspberry Pi and the GSM router.
A brief assembly guide can be found [here](https://github.com/KaiGaertner/citypolls/blob/master/UrbanAnt%20Assembly%20Guide.pdf).

# Programming
The main program runs in an endless loop and is executed by booting the device which calls the *launcher.sh* script in the home folder of the user *pi*. It consists of two types of database functions. *count_vote()* is used for storing the votes on the device in an sqlite database. The functions *get_votes()* and *push_votes()* are used to retrieve the current votes stored in the sqlite database and push them to the MySQL databse online. By adjusting the timespan between the remote commits energy can be saved.

## Adjustments
Different votes and boxes can be defined by adjusting the variables *vote_id* and *box_id*. The timespan for the delay between the counts of two votes could also be adjusted to tackle abusive behaviour. Values between one and five minutes should be feasible but would depend on the frequency of people who are going to use the device.

# Further improvements
The currently used LEDs for visual feedback on a given vote are very dim and could be replaced with some more visually outstanding, maybe in connection with the backlight of the casing. Also the backlight could be improved by distributing the light more evenly. Adding a light sensor to use a background light only if really needed could also improve battery life.
Even if we haven't done any long term test so far, it could be considered to take advantage of hibernation and powersaving options of the Raspberry Pi to improve the runtime even further.