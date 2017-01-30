You can instanciate the AddonLoader in 4 different ways:

```java
// These 3 constructors will call the AddonLoader(String[], String, boolean) one
// with those values for the missing parameters:
// * addonsFolder      => "./addons/"
// * checkDependencies => false
AddonLoader al = new AddonLoader(new String[] { "test" });

AddonLoader al = new AddonLoader(new String[] { "test" }, "./addons/");

AddonLoader al = new AddonLoader(new String[] { "test" }, true);

// This constructor will be called by all the others.
AddonLoader al = new AddonLoader(new String[] { "test" }, "./addons/", true);
```
The arguments for the constructor are [as follow] [in this order]:
* **addonsIds** - Array that contains all the [addons' IDs] - See the [Addon's info file]() section.
* **addonsFolder** - The addons folder's path.
* **checkDependencies** - Check for addons dependencies [switch].

**Example:** [ConstructorExample.java](src/example/java/com/azias/module/addons/examples/ConstructorExample.java)<br>
**Note:** The constructors with the boolean aren't implemented yet, use the (String[], String) one.