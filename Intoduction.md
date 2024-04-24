# vue JS Advantages:
*  Easy to understand.
* Flexibility (As application complexity increases we can more vue components).
* Versatility(vue can work with other libraries and frameworks(UI Component Libraries(BootstrapVue,Vuetify)) state management libraries(vuex, view-redux), Axios.
* Data Binding: Vue allows you to bind data to the DOM, making the UI automatically reflect changes in the data. This simplifies managing the state of your application.
* Virtual DOM: Vue utilizes a virtual DOM for efficient updates. The virtual DOM is an in-memory representation of the real DOM, allowing Vue to efficiently calculate the minimal changes needed in the actual DOM.
* Efficient Updates: When the underlying data in your Vue application changes, Vue compares the old virtual DOM with the new virtual DOM it creates based on the updated data
1. Data Change: When the data in your Vue application changes (e.g., user interaction or API response).
New Virtual DOM: Vue creates a new virtual DOM representation that reflects the updated data.
Diffing: Vue compares the old virtual DOM with the new one to identify the differences (often referred to as "diffing").
Patching: Based on the differences, Vue generates a minimal set of instructions (called a "patch") to update the real DOM efficiently.
Real DOM Update: Vue applies the patch to the actual DOM, making the necessary changes to reflect the updated data.
