1. Add customer folder to the RS project. You have 2 options: 
> 1. Create customers project from scratch - run the gradle task `gradlew initFromScratch`
> 2. Checkout existing customer project to the RS - run the gratle task `gradlew installExisting -Prepo="git@github:company/repo.git" -Pbranch=sample-branch`

***
2. There should be generated `customers` folder in the project structure. Now add the `.env` file to the generated project `customers/<GENERATED_PROJECT_NAME>/`

***
3. Build the customers project by the gradle task `checkoutAndUpdateComponents`. It will generate the project blocks to the `build-blocks` folder e.g., 'frontend',..

***
4. Create `settings.gradle` file with the text `installation=build`. This setting allows building images locally instead of deploying where the images are fetched from the dockerhub.