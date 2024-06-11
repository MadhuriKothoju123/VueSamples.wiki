*It is suite of backend services(not only a data base) (authentication, cloud functions, hosting, and machine learning
*  Realtime Database and Firestore.
* Using firestore we can flexibly change the schema, but it is not there in real time database in FB.
* ## SDK versions: namespaced and modular
1. nameSpaced:
2. Global Namespace: All Firebase services are accessed through a single "firebase" object.
3.Modular: Requires individual imports for each service and uses functional syntax.
Namespaced: Less efficient tree shaking can result in larger bundle sizes.
Modular: Improved tree shaking leads to smaller bundle sizes and better performance.
JavaScript module bundlers can do many things, but one of their most useful features is the ability to add and use external libraries in your code base.

## realtime DB vs FireStore
###  Data Structure:
1. Realtime DB:
*  RD is NoSQL and Json DB
* Data stored in Json format(and nested json).
* Offline support is there for only android and Apple(we can read and write the data into DB during offline but updates will sync when network restored.
* While Firebase Realtime Database provides built-in support for tracking client connection status and presence, Cloud Firestore does not offer this feature natively. However, you can implement presence functionality in Cloud Firestore by syncing it with Firebase Realtime Database using Cloud Functions.
* Limited support for horizontal scaling.
* Performance can degrade with complex queries or large datasets.
* deep query data return.
* Security rules are written in a JSON-like language.
* Rules are applied at the database level.

***
Cloud Firestore:
* flexible, scalable NoSQL cloud database.
* The data stored in documents, and they are organized into collections.
* Document can contain various types of datatypes of data(premitive, complex nested objects, even reafference to subcollection)

### Firebase functions
* are serverless mean cloud will manage and allocate dynamic servers based on usage. just developers need to focus on code and just run the application.
* Ex: we have Events, schedular tasks, sending out daily reports, cleaning up old data, or performing scheduled backups, order confirmations, password resets, or promotional offers(notifications).
* Autoscaling.
* Cost efficiency.

** Http function:**

* 




** Callable Functions:**



**trigger Functions**








