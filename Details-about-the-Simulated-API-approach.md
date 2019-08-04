# BPMS Tasks
In order to simulate the approach of an API, .json files have been used for the tasks, allowing the manipulation the same way you would to an API by editing the json of those files.

Please note the following:
* GET functions are used by getting the file.
* PUT functions are used by editing the file.
* POST functions are used by adding content to the file.
* Files are reset upon a restart of the program (just so it doesn't accumulate too many records over the time, can be removed easily), this is also valid for **Users**.
* Authentication methods for an actual API have been included in the project as you will see commented, these include:
   * Credentials
   * Bear token
   * API token
* API functions for the GET, PUT and POST have been added and commented for demonstration.

# Approvals
Was not a necessity, but in order to demonstrate that this data can also be added and viewed I added a table for it.

Please note the following:
* You are not able to change these records once added.
* These will reset once the back-end is restarted to save space.

# Users
In order to avoid setting up a database to verify the project, users are manipulated through .json files as well.
However the DatabaseContext has still been added just to verify how the transition would be made.
