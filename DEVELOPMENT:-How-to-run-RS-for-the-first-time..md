1. Prepare local device for RS:
> - Some project dependencies are loaded from the Nexus. Create`dtq.gradle` file into `C:/<USER>/dtq/dtq.gradle` with text:

> `ext.nexusUrl = "http://dev-5.pc:8081/repository/dtq-rockycube/"`

> `ext.nexusPassword = "d@t2Qu3sTBr8t2lPassw0rD"`

> `ext.nexusUsername = "admin"`

***
2. Add customer folder to the RS project. You have 2 options: 
> 1. Create customers project from scratch - run the gradle task `gradlew initFromScratch`
> 2. Checkout existing customer project to the RS - run the gratle task `gradlew installExisting -Prepo="git@github:company/repo.git" -Pbranch=sample-branch`

***
3. There should be generated `customers` folder in the project structure. Now add the `.env` file to the generated project `customers/`

***
4. Build the customers project by the gradle task `checkoutAndUpdateComponents`. It will generate the project blocks to the `build-blocks` folder e.g., 'frontend',..

***
5. Necessary settings for local development:
> 1. Create `gradle.properties` file with the text `installation=build` to the RS project. This setting allows building images locally instead of deploying where the images > are fetched from the dockerhub.

***
6. Refresh Gradle tasks:
![image](https://user-images.githubusercontent.com/90026355/221582727-763b9cef-60e4-4576-a50f-c41668a56dad.png)

***
7. Run gradle task `generateDatabaseDump` to create some data for the database. 

**NOTE:** It could throw an error: 'No such container `dev-postgres`', it's because the docker network `dtq-int` doesn't exists, just create a network `dtq-int` rerun the gradle task `generateDatabaseDump` and in will work.

***
8. Now the RS is ready for start. Run the gradle task `run-Dev`.

***
9. The RS is running but without frontend, you must run it separately by following these instructions:
> 0. **IMPORTANT:** If the `build-configs/_deploy/` folder is missing the `frontend` folder, at first run the gradle action `copyFrontend`.
> 1. Prepare `.env` file by running the gradle task `generateFrontendEnv-.env`.
> 2. It will generate `.env` file to the `build-configs/_deploy/frontend/.env` from there copy it to the `/build-blocks/frontend/` and update the properties.
> 3. Go to `/build-blocks/frontend/` and run the command in the CLI `npm install`
> 4. Run the command `npm run dev`