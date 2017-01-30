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
Array that contains all the [addons' IDs] - See the [Addon's info file]() section.

### addonsFolder - String
The addons folder's path.

### checkDependencies - boolean
Check for addons dependencies [switch].


## Examples
[ConstructorExample.java](../../src/example/java/com/azias/module/addons/examples/ConstructorExample.java)


## Notes
The constructors with the boolean aren't implemented yet, use the (String[], String) one.