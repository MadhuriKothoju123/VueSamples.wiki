*It is suite of backend services(not only a data base) (authentication, cloud functions, hosting, and machine learning
*  Realtime Database and Firestore.
* Using firestore we can flexibly change the schema, but it is not there in real time database in FB.
* ### SDK versions: namespaced and modular
1. nameSpaced:
2. Global Namespace: All Firebase services are accessed through a single "firebase" object.
3.Modular: Requires individual imports for each service and uses functional syntax.
Namespaced: Less efficient tree shaking can result in larger bundle sizes.
Modular: Improved tree shaking leads to smaller bundle sizes and better performance.
JavaScript module bundlers can do many things, but one of their most useful features is the ability to add and use external libraries in your code base.
