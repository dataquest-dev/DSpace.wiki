# How to debug disappearing HTML element
1. Open console
2. Type in setTimeout(()=>{debugger;},5000); // after 5 seconds debug mode will be started where element should pop up
3. Press Enter

# Integration Test errors
### Expected object but was LinkedHashMap
Use `Mathers.is` instead of `Matchers.hasItem`