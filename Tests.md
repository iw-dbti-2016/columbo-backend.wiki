The tests for the project's backend are located in the [./tests/](https://github.com/iw-dbti-2016/travel-companion-backend/tree/master/tests) folder.

There are both unit- and feature-tests available.

## Unit tests

The unit-tests are mainly used to test the models of the entities in the application. The models define, amongst other things, the relationships between the entities. To test the validity of these definitions, and others (scopes, mutators, visibility of fields, casts etc) we use unit-tests. All unit tests for an entity are located in a single file with the name of that entity in the subfolder Unit (e.g. [./tests/Unit/ActionTest.php](https://github.com/iw-dbti-2016/travel-companion-backend/blob/master/tests/Unit/ActionTest.php)).

## Feature tests

The feature-tests are the most important ones. There are way more feature tests, so these have to be structured a little better than the unit-tests.

All feature-tests are found in the [./tests/Feature/](https://github.com/iw-dbti-2016/travel-companion-backend/tree/master/tests/Feature) folder. For each entity, there is a subfolder (e.g. [./tests/Feature/Sections/](https://github.com/iw-dbti-2016/travel-companion-backend/tree/master/tests/Feature/Sections)) with a predefined structure. The predefined structure can change in the future when new features are implemented, but for now the current structure seems to be enough. Every entity-folder contains a subfolder [/CRUD/](https://github.com/iw-dbti-2016/travel-companion-backend/tree/master/tests/Feature/Sections/CRUD), which holds the test for the [CRUD-actions](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) (Create, Read, Update and Delete). These are the important action for the entities. They're basically the only ones allowed. There might be heavy constraints bound to some CRUD-action. These files will test if the API fulfills these constraints.

Each entity-file also holds a file for Authentication-tests and one for DataValidation-tests. The former of the two checks all API-endpoints for authentication. Every action performed requires a user to be logged in. The tests in the CRUD-folder thus also assume that the authentication is correct. _**Note**_ that this does not imply that the autorization is correct, the CRUD-tests should extensively test the authorization of users (in fact, that is their main goal besides one test that checks if the action is actually correctly persisted to the database). The latter (DataValidation-tests) checks if the backend correctly rejects invalid data of any sort.

All of these tests together make up the test suite. To run with coverage, make sure the `./coverage/`-folder is present on your system. The generated reports will end up in that folder. You can open the `index.html`-file (or just open the folder in you browser) to see the highest level of the report. Be aware that coverage might seem low because of templated file that are currently not used, but nonetheless are present. Make sure to look at the correct folders or files the get an accurate representation of the actual coverage reached by the tests.
