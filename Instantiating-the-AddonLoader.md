## Code

You can instanciate the AddonLoader in 4 different ways:
```java
AddonLoader al = new AddonLoader(new String[] { "test" });

AddonLoader al = new AddonLoader(new String[] { "test" }, "./addons/");

AddonLoader al = new AddonLoader(new String[] { "test" }, false);

// This constructor will be called by all the others
// with the indicated values for the missing parameters.
AddonLoader al = new AddonLoader(new String[] { "test" }, "./addons/", false);
```


## Arguments usage
### addonsIds - String[]
A String array that contains the addons' IDs.<br>
See the ??? page for more info on this field.

### addonsFolder - String
The addons folder's path.<br>
env-vars might be supported later.

### checkDependencies - boolean
**Not Implemented Yet**<br>
Enables/Disables the verification of dependencies <br>
Check for addons dependencies [switch].


## Examples
[ConstructorExample.java](../src/example/java/com/azias/module/addons/examples/ConstructorExample.java)


## Notes
The constructors with the boolean aren't implemented yet, use the (String[], String) one.