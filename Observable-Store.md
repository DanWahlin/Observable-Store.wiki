## Observable Store for State Management (Angular, React, Vue.js)

Front-end state management has become so complex that many of us spend more hours working on the front-end code then on our back-end code. Something's wrong with that!

The goal of the Observable Store is to provide an extremely simple way to store state in a front-end application (Angular, React, Vue.js or any other) while achieving key goals offered by more complex state management options.  

### Key Goals:
1. Single source of truth
1. State is read-only/immutable
1. Provide state change notifications
1. Track state change history (can be turned off)
1. Works with Angular (demo included), React (demo included), Vue.js (coming soon), or any front-end library/framework

### Running the Samples

Open the `samples` folder and follow the instructions provided in the readme file for one of the provided sample projects.

### Steps to use Observable Store

1. Create a class that extends ObservableStore
2. Pass any initial store state as well as observable store settings into super()
3. Update the store state using setState(action, state)
4. Retrieve from the store using getState()
5. Subscribe to store changes using the store.stateChanged observable

### Using Observable Store

* [Using Observable Store with Angular](Using-Observable-Store-with-Angular)
* [Using Observable Store with React](Using-Observable-Store-with-React)

