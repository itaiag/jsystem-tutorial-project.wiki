## JSystem Annotations

What if we will have another test method (building block) in the same class with different parameters? For 
For this purpose we have the JSystem annotations *@TestProperties*. With the annotation we can change the way the building block is presented in the JSystem UI and to attach only related parameters to it.

We can also use the *@TestProperties* annotation for setting a more friendly and informative name to the building block, we can use it for passing parameters from the building block to other building block or to add information to the building block that will allow us to search for it from the JSystem GUI.


We will start by adding a more friendly name for our building block. Open the previously created class and add the @TestProperties annotation to the building block. Add a name to the building block using the _name_ element.

```java
	@Test
	@TestProperties(name = "Local - Create temp file with prefix '${prefix}' and suffix '${suffix}'")
	public void createTempFile() throws IOException {
		report.step("About to create temporary file");
		tempFile = File.createTempFile(prefix, suffix).getAbsolutePath();
		report.report("Created file with name: " + tempFile);
	}
```

Now, let's add only the parameters that are related to this building block. For now we don't have any other parameters in the class, but we will add some later on. 
To do this, use the _paramsInclude_ element of the _@TestProperties_ annotation. 

```java
 paramsInclude = {"prefix", "suffix" }
```
Open the JSystem GUI and make sure that the correct parameters are exposed. 

If we want out building block to be more appealing to the users, we should add some documentation. JSystem knows how to read standard java doc and display it in the GUI. Just add above your method description that tells what the method doe's using the Javadoc format

```java
	/**
	 * Create temporary file with the specified prefix and suffix. Return the
	 * full path of the newly created file.
	 * 
	 */
```
Open the runner and see that the description appears in the _Test Info_ tab.

Now comes the tricky part, 
