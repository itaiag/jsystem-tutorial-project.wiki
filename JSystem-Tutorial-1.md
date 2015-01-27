# JSystem Tutorial 1
This tutorial is intended for people that wants to learn how to use the JSystem framework for creating function system tests.

Each branch in the repository is a solution for one of the above exercises:

## JSystem Test Layer

### Creating new project
Creating infrastructure and test projects using the JSystem Maven archetype catalog.

### First building block with simple parameters
**Description:** Learn how to create a simple JSystem building block with parameters
**Exercise:**
* Create a new class with name _LocalFileSystemOperations_ that inherits from _SystemTestCase4_
* Create a test method with name _createTempFile_
* Add two parameters to the test: _prefix_, _suffix_
* Add setter and getter methods
* Implement code that creates new temporary file
`File.createTempFile(prefix, suffix)`
* Test it!

### @TestProperties and @ParameterProperties annotations
**Description:** Learn how to use the _TestProperties _and _ParameterProperties _annotations and how to add description.
**Exercise:**
* Add @TestProperties annotation to your building block, specify _name_ and _paramsInclude_ fields to the annotation

### More parameters
**Description:** Learn how to use parameters from type boolean, File, Date, closed lists, open lists, parameter providers

### HandleUiEvent and Validate


### The HTML Reporter
**Description:** Learn how to use the different features of the JSystem HTML reporter. step, report status, levels and adding files to the report

## JSystem Infrastructure Layer
### How to create system object
**Description:** Create _LocalFileSystem_ system object in the infrastructure project, copy the existing _LocalFileSystemOperations_

* Create a class in the infrastructure project with name _LocalFileSystem_. The class should inherit from _SystemObjectImpl_ class in order for it to be a system object
* Copy all the building blocks from the _LocalFileSystemOperations_ class to the newly created system object.
* Change all the test methods (building blocks), to be a simple java methods.
For example, if You have a method that looks like that:
```java
	@Test
	@TestProperties(name = "Local - Copy file '${sourceFile}' to '${destinationFile}'", paramsInclude = { "sourceFile",
			"destinationFile", "copyOption" })
	public void copyFile() throws IOException {
		report.step("About to copy file");
		Files.copy(Paths.get(sourceFile.getAbsolutePath()), Paths.get(destinationFile.getAbsolutePath()), copyOption);
	}
```
In the system object you would change it to be:
```java
	public void copyFile(File sourceFile, File destinationFile, CopyOption copyOption) throws IOException {
		report.step("About to copy file");
		Files.copy(Paths.get(sourceFile.getAbsolutePath()), Paths.get(destinationFile.getAbsolutePath()), copyOption);
	}
```

* We want the repository folder to be configured from JSystem configuration file (SUT file). In the system object, create a field from type _String_ and name _repositoryFolder_. Add getter and setter methods to the field.

```java
	private String repositoryFolder;
	

	public String getRepositoryFolder() {
		return repositoryFolder;
	}

	public void setRepositoryFolder(String repositoryFolder) {
		this.repositoryFolder = repositoryFolder;
	}
```
 
* Copy the test class _LocalFileSystemOperations_ in the test project to a new test class in the same project. You can call the new file _LocalFileSystemOperationsAdvanced_
* Request to use the newly created system object from the your new test class

```java
	private LocalFileSystem fileSystem;

	@Before
	public void setUp() throws Exception {
		fileSystem = (LocalFileSystem) system.getSystemObject("fileSystem");
	}

```
* Build your projects and open JSystem. From JSystem, open the SUT editor and create a new sut file with name _localFileSystem_.
* 

