### BeforeCreate
* This Hook is called after the component instance is initialized(mean setup()is called) but before the execution of other lifecycle hooks such as data() or computed.
* If we want to create ant reactive or refs we can do in this ref.

### created
* At this point, the component has been fully initialized, and reactive data, computed properties, and methods are available for use.
*  Data fetching, or any logic that depends on the initialized state of the component can setup here.
*  Fetching data from an API.
### beforeMount
* This called right before the component is about to be mounted to the DOM(DoM Dodes are not created)
* 
* 
* 