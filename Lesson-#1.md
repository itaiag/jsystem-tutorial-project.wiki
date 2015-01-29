## First building block with simple parameters
One of the most interesting features of JSystem is the ability to create building blocks that can be exposed to the scenario creator using the JSystem runner.


**Try it yourself**
* In the test project, open the _src/main/java_ folder. If there is no package in the project, create a new one
* Create a new class with name _LocalFileSystemOperations_ that inherits from _SystemTestCase4_
* Create a test method with name _createTempFile_. The method should have no parameters and it should return void. 
You also need to add the @Test annotation to the method in order for JSystem to recognize it as a building block
* Add two parameters to the test: _prefix_, _suffix_
* Add setter and getter methods
* Implement code that creates new temporary file
* Open the runner, switch to your test project and check your first building block. your code should look something like this:

```java
public class LocalFileSystemOperations extends SystemTestCase4 {
	
	private String prefix, suffix;
	
	@Test
	public void createTempFile() throws IOException {
		File.createTempFile(prefix, suffix).getAbsolutePath();
	}
	
	public String getPrefix() {
		return prefix;
	}

	public void setPrefix(String prefix) {
		this.prefix = prefix;
	}

	public String getSuffix() {
		return suffix;
	}

	public void setSuffix(String suffix) {
		this.suffix = suffix;
	}

}
```