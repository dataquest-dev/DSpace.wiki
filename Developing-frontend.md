# How to debug disappearing HTML element
1. Open console
2. Type in setTimeout(()=>{debugger;},5000); // after 5 seconds debug mode will be started where element should pop up
3. Press Enter

# How to test async observables
1. Use `fixture.whenStable().then(() => {`
2. Maybe it throw error `An error was thrown in afterAll ` then check this stackoverflow [thread](https://stackoverflow.com/questions/51543241/angular-6-unit-tests-an-error-was-thrown-in-afterall-nreferenceerror-cant-fin).   `afterEach(() => {fixture.destroy();});` solved this error.
 