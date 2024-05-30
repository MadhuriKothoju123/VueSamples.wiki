* Instead of declaring the options here we are going to import functions.
* Controlled Usage: Developers have complete control over what gets imported from the composable function and how it's used within the component. This explicitness enhances readability and maintainability.
* Composable functions require explicit imports and destructuring. This makes it clear what is being imported and used, reducing the risk of accidental overwrites or conflicts.

* Encapsulation: Each composable function defines its own scope. State and methods are defined within the function and returned explicitly, making them local to the components that use them. This avoids global pollution and potential name clashes.

* We get name clashes we multiple mixins uses property with same name and it is hard to understand where certain properties or methods come from.
* Type Safety: Better support for TypeScript and enhanced type inference.
* Explicitness: Dependencies are explicit, making it easier to understand and track where state and methods come from.
* Better logic for reusable