# BPMS Tasks
In order to simulate the approach of an API, .json files have been used for the tasks, allowing the manipulation the same way you would to an API by editing the json of those files.

Please note the following:
* GET functions are used by getting the file.
* PUT functions are used by editing the file.
* POST functions are used by adding content to the file.
* Files are reset upon a restart of the program (just so it doesn't accumulate too many records over the time, can be removed easily), this is also valid for **Users**.

# Users
In order to avoid setting up a database to verify the project, users are manipulated through .json files as well.
However the DatabaseContext has still been added just to verify how the transition would be made.
